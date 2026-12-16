# RFC 003: Introduce a `QubitArray` base class

- Feature Name: `QubitArray` Class
- Start Date: 2026-11-11
- RFC PR: 
- Qrisp Issue: 

## Summary
[summary]: #summary

A `QuantumVariable` works in two ways: normal Python (static mode) and Jasp tracing (dynamic mode). Depending on which mode it's in, its `.reg` and `.qs` attributes hold different things:

- **Static mode:** `.reg` is a plain list, and `.qs` is a `QuantumSession`.
- **Dynamic mode:** `.reg` is a `DynamicQubitArray`, and `.qs` is a `TracingQuantumSession`.

A type checker like `mypy` or `pyright` reads the code without running it. It expects each attribute to have one type that's true everywhere, and it uses that type to decide which operations are allowed. This is where things diverge, as the code doesn't reveal the mode at all. Whether the code works depends on the execution mode, not on the code itself. The same function, called with the same input type, can succeed in static mode and crash in dynamic mode or vice versa. The checker has no way to tell which mode applies.

Today's type annotations make this worse in two ways:

- **`.reg` is typed as `Any`**, so the checker doesn't check any operation on it. That's harmless in static mode, where `.reg` really is a list. In dynamic mode it lets bugs through: `qv.reg.pop(0)` passes the checker, then fails during tracing with `AttributeError: 'DynamicQubitArray' object has no attribute 'pop'`. Nothing in the error points to dynamic mode as the cause. It only names `DynamicQubitArray`, an internal class users rarely know about.
- **`.qs` is typed as a union of `QuantumSession` and `TracingQuantumSession`**, so the checker only allows methods that both classes have. This rejects valid code: `statevector()` exists only on `QuantumSession`, so it's only available in static mode. A static-mode call like `qv.qs.statevector()` works at runtime, but the checker still flags it because it can't rule out dynamic mode.

As a result, type checkers miss real bugs in dynamic mode and flag correct code in static mode. This proposal has four steps:

1. `ModeMixingError`: a clear error when a static `QuantumVariable` is used inside a traced function, or a dynamic one outside it. Inside traced code, every `QuantumVariable` is then guaranteed to be dynamic.
2. Slicing and `+` instead of `pop`/`insert` on `.reg`, so algorithms that change `.reg` in place can be traced with Jasp.
3. A common `QubitArray` base class, so `.reg` has the same type in both modes. Static registers become a tuple-based `StaticQubitArray`, similar to `DynamicQubitArray`.
4. Add error stubs to `TracingQuantumSession` for static-only methods like `statevector()`, so it has every method of `QuantumSession`. Then `.qs` can be typed as `QuantumSession` in both modes, and the checker accepts valid static code like `qv.qs.statevector()`. If such a call runs in dynamic mode, the stub raises an error saying the method needs static mode.

## Motivation
[motivation]: #motivation

Take a function that moves the first qubit of a `QuantumVariable` to the end:

```python
from qrisp import QuantumVariable
from qrisp.jasp import make_jaspr

def rotate_left():
    qv = QuantumVariable(3)
    qv.reg.append(qv.reg.pop(0))

rotate_left()              # static mode: works
make_jaspr(rotate_left)()  # dynamic mode: AttributeError
```

The function works in static mode, where `.reg` is a `list[Qubit]`. In dynamic mode, `.reg` is a `DynamicQubitArray`, which has no `pop`, `insert` or `append`, so the call fails. `.reg` has no real type hint, so no type checker catches this before the code runs.

This affects two groups:

1. **Algorithm authors who want their code to run in both modes.** They have no way to tell, while writing code, which operations are safe in both modes. They only find out by running it in dynamic mode, and the error doesn't help them fix it.

2. **Anyone using a type checker.** The checker misses real bugs in dynamic mode and flags valid code in static mode, so users can't trust its output for `.reg` and `.qs`. Qrisp ships `py.typed` and aims to be type safe, and these two attributes are the biggest gap.

Future algorithms will mostly run in dynamic mode, and code that only works in static mode misses out on three things:

- **Scalable compilation:** Jasp traces a function once into an intermediate representation instead of unrolling every gate into a flat circuit. Compilation cost stays manageable for large-scale, fault-tolerant-sized programs.
- **Dynamic circuits:** Jasp supports mid-circuit measurement with classical feed-forward, so later operations can depend on measurement outcomes. Repeat-until-success schemes and quantum error correction depend on this.
- **Hardware integration:** a Jaspr can be lowered to standard intermediate representations used by hardware vendors and compiler toolchains.

> [!NOTE]
> The [`QuantumAdder` RFC](https://github.com/purva-thakre/qrisp-rfcs/pull/2) builds on the functionality bein introduced in this RFC. With both operands typed as `QubitArray`, the adder code becomes mode-agnostic and can drop its manually added typing aliases.

## Background and current architecture
[background-and-current-architecture]: #background-and-current-architecture

### Static and dynamic mode

In Qrisp, you work with qubits through a `QuantumVariable`, a group of qubits that holds one value. Subclasses decide what that value is: a `QuantumFloat` holds a fixed-point number, a `QuantumBool` holds a boolean, and they usually come with their own operations, like `+` on two `QuantumFloat`s. Under the hood, every `QuantumVariable` keeps its qubits in `.reg` and its `QuantumSession`, which holds the circuit, in `.qs`.

The same code can run in two ways:

- **Static mode:** Qrisp builds the circuit gate by gate as your code runs, and every value is known right away.
- **Dynamic mode:** your function is traced instead of run directly, for example with `@jaspify` or another Jasp decorator. Qrisp runs it once with placeholders called JAX tracers and records each step into a Jaspr. A tracer stands in for a value you'll only know later, such as a measurement result. That's what lets a program act on measurements while the circuit is still running.

From the outside, nothing changes between modes for a `QuantumVariable`. Inside, though, `.reg` and `.qs` are different objects that don't support the same operations:

| | Static mode | Dynamic mode |
|---|---|---|
| `.reg` | `list` of qubits | `DynamicQubitArray` |
| Indexing, slicing, `+` on `.reg` | ✅ | ✅ |
| `pop` / `insert` / `append` on `.reg` | ✅ | ❌ |
| `.qs` | `QuantumSession` | `TracingQuantumSession` |
| `qv.qs.statevector()` | ✅ | ❌ |

Most library code is meant to run in both modes, so it has to deal with these differences somehow. Today it does that in three ways, and each one has a gap.

### Checking the mode

When code needs to behave differently in each mode, it first asks which mode it's in. Qrisp has two ways to ask:

- **True in dynamic mode:** `check_for_tracing_mode()` ignores the variable and only asks JAX whether it's tracing right now.
- **True in static mode:** `isinstance(self.reg, list)` looks at the variable itself. It's rarely used, because most code detects static mode with `not check_for_tracing_mode()` instead.

This works fine until a variable crosses from one mode into the other. For example, the code below creates a `QuantumVariable` in static mode, then applies a gate to it inside a function traced with `make_jaspr`:

```python
from qrisp import QuantumVariable, h
from qrisp.jasp import make_jaspr, check_for_tracing_mode

qv = QuantumVariable(3)   # created in static mode

def main():
    print("Dynamic mode check =", check_for_tracing_mode())
    print("Static variable check =", isinstance(qv.reg, list))
    h(qv[0])              # used in dynamic mode

make_jaspr(main)()
# Dynamic mode check = True
# Static variable check = True
# TypeError: Argument 'qv_0.0' of type '<class 'qrisp.circuit.qubit.Qubit'>' is not a valid JAX type
```

Inside `main`, JAX is tracing, so `check_for_tracing_mode()` says dynamic. But `qv` was created outside, so its `.reg` is still a list, and `isinstance` says static. Nothing stops the code at this point. It only fails once `h` is applied. In dynamic mode, every gate is recorded as a JAX operation, and JAX only accepts its own value types. `qv[0]` is a plain static `Qubit`, so JAX rejects it, with an error that says nothing about mixed modes. The proposed `ModeMixingError` (Step 1) catches the problem right where it starts and explains what went wrong.

### Assuming `.reg` is a list

Other code doesn't check the mode at all. It assumes `.reg` is a list and edits it in place, for example to rotate qubits or move one qubit between registers:

```python
# Rotate right: move the last qubit to the front
qv.reg.insert(0, qv.reg.pop(-1))
```

That assumption only holds in static mode. Like the `rotate_left` example in the [Motivation](#motivation) section, this code fails in dynamic mode. But nothing about the rotation actually needs static mode. It just needs the same qubits in a different order, and slicing and `+` can build that in both modes. `QuantumVariable.extend` already does this in its dynamic branch, with `self.reg + insertion_qubits`.

Step 2 removes the in-place `pop`, `insert` and `append` calls on `.reg`, which only work in static mode. Instead, it builds a new register with slicing and `+` and assigns it back to `.reg`. For the rotation example above, that will look like `qv.reg = qv.reg[n - 1:] + qv.reg[:n - 1]`, where `n` is the register size.

### Relying on type hints

Both problems so far, mixed modes and in-place edits on `.reg`, only show up when the code runs. A type checker could catch some of this earlier. But a type hint should cover both modes at once, so it has to describe what works in both, and the current hints in `src/qrisp/core/quantum_variable.py` don't:

```python
reg: Any
qs: QuantumSession | TracingQuantumSession
```

`Any` on `.reg` is too loose: the type checker accepts every operation, including the `pop` call from the previous section that fails in dynamic mode.

The union on `.qs` is too strict. The type checker doesn't know the mode, so it only allows what both session types support. Many of `QuantumSession`'s methods, most of them inherited from `QuantumCircuit`, are missing from `TracingQuantumSession`, and all of these get flagged, even in code that only runs in static mode. Like `statevector()` from the table above, methods for circuit metrics, simulation, compilation and export are all affected.

Typing `.reg` as a union, `list[Qubit] | DynamicQubitArray`, would make the same mistake as `.qs`. For example, checking the code below with [`ty`](https://docs.astral.sh/ty/):

```python
from qrisp.circuit.qubit import Qubit
from qrisp.jasp.tracing_logic.dynamic_qubit_array import DynamicQubitArray

def rotate_left(reg: list[Qubit] | DynamicQubitArray) -> None:
    reg.append(reg.pop(0))
    # ty: error[missing-union-attribute]: Attribute `append` is not defined
    #     on `DynamicQubitArray` in union `list[Qubit] | DynamicQubitArray`
    # ty: error[missing-union-attribute]: Attribute `pop` is not defined
    #     on `DynamicQubitArray` in union `list[Qubit] | DynamicQubitArray`

def rotate_left_checked(reg: list[Qubit] | DynamicQubitArray) -> None:
    if isinstance(reg, list):
        reg.append(reg.pop(0))
    # ty: no error
```

So `ty` complains about `rotate_left`, even though it works fine in static mode. It's right to worry about dynamic mode, where the code would crash because `DynamicQubitArray` has no `append`. Adding an `isinstance` check, like in `rotate_left_checked`, makes `ty` happy. But in dynamic mode, `reg` isn't a list, so the check is false and the rotation just gets skipped. Nothing warns you, neither `ty` nor an error at runtime. Either way, you lose: you get a type error, or code that quietly does nothing.

The fix is to give each attribute a single type that's correct in both modes:

- **`.reg`:** Step 3 types it as a new `QubitArray` base class. `QubitArray` only offers what works in both modes, such as slicing and `+`. Use something else, like `pop`, and the type checker flags it right away.
- **`.qs`:** Step 4 types it as `QuantumSession`. For that to be correct, `TracingQuantumSession` gets every static-only method, like `depth()`, as a stub that raises a clear error. The type checker then stops flagging valid static code, and calling one of these methods in dynamic mode explains what went wrong.

## Proposed design
[proposed-design]: #proposed-design

There are four steps. Steps 1, 2 and 4 are useful by themselves and can land in any order. Step 3 is the core typing change, and it needs Step 2 first. Until the `pop`/`insert` code is gone, switching static registers to tuples would break it.

### Step 1: `ModeMixingError`

`ModeMixingError` is raised when a static `QuantumVariable` is used inside a traced function, or a dynamic one is used outside it (for example, after it leaked out through a global).

```python
class ModeMixingError(Exception):
    """A QuantumVariable was used in a mode it does not belong to."""
```

Today, mixing modes either silently does the wrong thing or gives a cryptic error. With this check, the mode belongs to the *code region*, not the object: inside `make_jaspr`, every `QuantumVariable` is guaranteed to be dynamic.

**Example:**

```python
from qrisp import QuantumVariable, h, make_jaspr

qv = QuantumVariable(3)  # static, created outside make_jaspr

def main():
    h(qv)  # qv is static, but the code is being traced

make_jaspr(main)()

# Today: confusing behavior or an opaque JAX error
# After Step 1: ModeMixingError with a message like
#   "A static QuantumVariable was used inside a traced function.
#    Create the variable inside the function passed to make_jaspr."
```

**How the check works.** It compares the two existing patterns: the kind of register the variable has, and whether JAX is tracing right now. If they disagree, the modes are mixed.

```python
def _check_mode(qv: QuantumVariable) -> None:
    tracing = check_for_tracing_mode()
    dynamic = isinstance(qv.reg, DynamicQubitArray)
    if tracing and not dynamic:
        raise ModeMixingError(
            f"The static QuantumVariable '{qv.name}' was used inside a traced "
            "function. Create the variable inside the function passed to "
            "make_jaspr."
        )
    if dynamic and not tracing:
        raise ModeMixingError(
            f"The dynamic QuantumVariable '{qv.name}' was used outside the "
            "traced function it was created in. Return its measured value "
            "from the function instead of the variable itself."
        )
```

Both messages say what happened and how to fix it.

**What it doesn't catch.** A dynamic variable that leaks from one `make_jaspr` call into another one passes the check, because JAX is tracing in both. JAX already raises `UnexpectedTracerError` in that case, so this RFC doesn't add a second check for it.

Where the check runs is still open (see Unresolved questions).

### Step 2: Slicing instead of `pop`/`insert`

This step replaces in-place changes (`pop`, `insert`, `append`) with slicing and `+`. `DynamicQubitArray` already supports slicing and `+` with a list on either side, so the same code works in both modes. This makes the algorithms above traceable with Jasp.

**Before and after:**

```python
# ROTATE RIGHT
# Before (static only):
self.h.reg.insert(0, self.h.reg.pop(-1))
# After (both modes):
reg, n = self.h.reg, self.h.size
self.h.reg = reg[n - 1:] + reg[:n - 1]

# ROTATE LEFT
# Before (static only):
self.h.reg.append(self.h.reg.pop(0))
# After (both modes):
reg = self.h.reg
self.h.reg = reg[1:] + reg[:1]

# TRANSFER LSB (modular multiplication, ripple division)
# Before (static only):
lsb = from_qv.reg.pop(0)
...
to_qv.reg.insert(len(to_qv), lsb)
# After (both modes):
lsb = from_qv.reg[0]
from_qv.reg = from_qv.reg[1:]
to_qv.reg = to_qv.reg + [lsb]

# EXTRACT CARRY (adders)
# Before (static only):
cout = c.reg.pop(-1)
# After (both modes):
n = c.size
cout = c.reg[n - 1]
c.reg = c.reg[:n - 1]

# REMOVE QUBIT j (QuantumVariable.reduce)
# Before (static only):
self.reg.pop(j)
# After (both modes):
self.reg = self.reg[:j] + self.reg[j + 1:]
```

The static branch of `QuantumVariable.extend` can use the same code as its dynamic branch (`self.reg + insertion_qubits`), so the two branches can merge into one.

**Note:** this turns an in-place change into a reassignment. Code that holds on to the old list won't see the update. Internally that's fine: the affected algorithms all go through `self`. External code like `my_list = qv.reg; qv.reg = ...` has to read `.reg` again. But the old pattern (`my_list = qv.reg; qv.reg.pop(...)`) was already fragile in the same way.

**Tests.** Each rewritten algorithm gets a test that runs it in static mode and inside `make_jaspr` and checks that both give the same result. Before this step, the second half of that test fails.

### Step 3: `QubitArray`, one type for `.reg`

This step adds an abstract base class `QubitArray` with what both register types support: `.size`, indexing, slicing, and `+`. Static registers become `StaticQubitArray` (based on `tuple`, so it can't be changed in place). Dynamic registers stay `DynamicQubitArray`, which now subclasses `QubitArray`. Then `.reg` is annotated as `QubitArray`.

```mermaid
graph TD
    QV["QuantumVariable.reg"]
    QA["QubitArray"]
    SQA["StaticQubitArray (tuple-based)"]
    DQA["DynamicQubitArray (wraps a JAX tracer)"]
    QV -->|declared as| QA
    QA --> SQA
    QA --> DQA
```

This is the key step. With `.reg: QubitArray`, the type checker knows which operations work in mode-agnostic code. If it's on `QubitArray`, it works in both modes, so no `isinstance` checks are needed. And `qv.reg.pop(0)` becomes a type error, which is right, because it fails in dynamic mode.

```python
qv.reg.size        # ok in both modes: int (or tracer)
qv.reg[1:]         # ok in both modes: slicing
qv.reg + [q]       # ok in both modes
qv.reg.pop(0)      # type error: not on QubitArray
len(qv.reg)        # type error: dynamic size is a tracer, not an int
```

#### `QubitArray`

```python
from abc import ABC, abstractmethod
from typing import overload

class QubitArray(ABC):
    """A register of qubits. Works the same in static and dynamic mode."""

    @property
    @abstractmethod
    def size(self) -> int | jax.Array:
        """Number of qubits. An int in static mode, a tracer in dynamic mode."""

    @overload
    def __getitem__(self, key: int | jax.Array) -> Qubit: ...
    @overload
    def __getitem__(self, key: slice) -> "QubitArray": ...
    @abstractmethod
    def __getitem__(self, key): ...

    @abstractmethod
    def __add__(self, other: "QubitArray | list[Qubit]") -> "QubitArray": ...

    @abstractmethod
    def __radd__(self, other: list[Qubit]) -> "QubitArray": ...
```

With the overloads, `qv.reg[0]` is typed as a `Qubit` and `qv.reg[1:]` as a `QubitArray`.

#### `StaticQubitArray`

```python
class StaticQubitArray(tuple, QubitArray):
    """A static register: an immutable tuple of qubits."""

    @property
    def size(self) -> int:
        return tuple.__len__(self)

    def __getitem__(self, key):
        result = tuple.__getitem__(self, key)
        if isinstance(key, slice):
            return StaticQubitArray(result)  # keep the type on slicing
        return result

    def __add__(self, other):
        return StaticQubitArray(tuple(self) + tuple(other))

    def __radd__(self, other):
        return StaticQubitArray(tuple(other) + tuple(self))
```

Some details:

- **Why a tuple:** Step 2 stops in-place changes to `.reg`. A tuple enforces that: `StaticQubitArray` can't be changed, just like `DynamicQubitArray`. The register is replaced as a whole.
- **Slicing keeps the type:** a plain tuple slice returns a plain `tuple`. `__getitem__` wraps it again, so `qv.reg[1:]` is still a `StaticQubitArray`.
- **`+` accepts lists:** a plain `tuple + list` raises `TypeError` in Python. `__add__` and `__radd__` accept lists on either side, so code like `to_qv.reg + [lsb]` and `[lsb] + qv.reg` keeps working.
- **`__radd__` changes `+=` on lists:** because `StaticQubitArray` defines `__radd__`, Python calls it for `some_list += qv.reg` before falling back to `list.extend`. So `some_list` gets rebound to a new `StaticQubitArray` instead of being extended in place. NumPy arrays behave the same way. This is listed under breaking changes.
- **It's still a tuple at runtime:** `len()`, iteration, `in`, and `isinstance(qv.reg, tuple)` all still work in static mode. They're just not part of `QubitArray`, so the type checker flags them in mode-agnostic code.

#### The `.reg` property

`.reg` becomes a property with a setter. The setter accepts a plain list too and converts it, so code that assigns a list keeps working:

```python
class QuantumVariable:
    @property
    def reg(self) -> QubitArray:
        return self._reg

    @reg.setter
    def reg(self, value: QubitArray | list[Qubit]) -> None:
        if isinstance(value, list):
            value = StaticQubitArray(value)
        self._reg = value
```

#### What works where

| Operation | `StaticQubitArray` | `DynamicQubitArray` | On `QubitArray`? |
|-----------|:------------------:|:-------------------:|:----------------:|
| `reg.size` | ✅ `int` | ✅ tracer | ✅ |
| `reg[i]` | ✅ | ✅ | ✅ |
| `reg[a:b]` | ✅ | ✅ | ✅ |
| `reg + [q]`, `[q] + reg` | ✅ | ✅ | ✅ |
| `len(reg)` | ✅ | ❌ | ❌ use `.size` or `jlen` |
| `for q in reg` | ✅ | ❌ | ❌ use `jrange` |
| `bool(reg)` / `if reg:` | ✅ | ❌ raises | ❌ use `reg.size > 0` |
| `pop` / `insert` / `append` | ❌ | ❌ | ❌ use Step 2 |

**No `len()` or iteration:** `DynamicQubitArray.size` is a tracer, and `__len__` must return an `int`, so `len()` can't be in the shared interface. Looping over a register whose size isn't known yet doesn't make sense either. For mode-agnostic code, Qrisp already has `jlen` (size) and `jrange` (iteration). `jlen` needs a small update so it treats `StaticQubitArray` like it treats `list` today.

**Truthiness:** `DynamicQubitArray` gets a `__bool__` that raises a `TypeError` explaining that `if qv.reg:` is static-only. Without it, Python would fall back to the default truthiness and always return `True`, which hides bugs.

**What this costs static-only code:** in code that is known to be static, `len(qv.reg)` or a `for` loop over `qv.reg` will also be flagged. It can be narrowed with `isinstance(qv.reg, StaticQubitArray)`, or `qv.size` can be used instead. That's the same friction as the union approach, but here it's on purpose: the default is "works in both modes", and static-only code has to say so.

#### Replacing the `isinstance(self.reg, list)` checks

Every `isinstance(self.reg, list)` in the codebase is replaced. Which replacement depends on what the code is asking:

```python
# "Is this variable static?"
if isinstance(self.reg, StaticQubitArray): ...

# "What's the size?" (both modes)
n = self.reg.size

# "Am I tracing right now?" (unchanged)
if check_for_tracing_mode(): ...
```

### Step 4: Typed stubs on `TracingQuantumSession`

Some session methods only make sense in static mode, like `statevector()`, `compile()`, and `depth()`. This step adds stubs for them on `TracingQuantumSession` that raise a clear error.

```python
def main():
    qv = QuantumFloat(3)
    return qv.qs.statevector()

make_jaspr(main)()

# Today:
#   AttributeError: 'TracingQuantumSession' object has no attribute 'statevector'
# After Step 4:
#   StaticModeOnlyError: "statevector() is only available in static mode.
#   This code is running inside make_jaspr()."
```

`AttributeError` doesn't explain why the method is missing. With a stub, (a) mypy knows the method exists and can check how it's called, and (b) the error explains what's going on. Since tracing runs the Python code, the error shows up during `make_jaspr`, not later.

#### The error class

```python
class StaticModeOnlyError(ModeMixingError):
    """A static-only method was called while tracing."""
```

It subclasses `ModeMixingError`, so `except ModeMixingError` catches both.

#### The stubs

Once `TracingQuantumSession` has every method of `QuantumSession`, it can become a subclass of `QuantumSession` (or both can share a base class). Then `.qs` can be typed as `QuantumSession`. `qv.qs.statevector()` type-checks in both modes, and it only raises at runtime in the wrong one.

With the subclass, the stubs can be generated in a loop. mypy reads the signatures from `QuantumSession`, so the stubs don't need their own:

```python
_STATIC_ONLY_METHODS = ("statevector", "compile", "depth", "cnot_count", "to_qiskit", ...)

def _static_only(name: str):
    def stub(self, *args, **kwargs):
        raise StaticModeOnlyError(
            f"{name}() is only available in static mode. "
            "This code is running inside make_jaspr()."
        )
    stub.__name__ = name
    return stub

for _name in _STATIC_ONLY_METHODS:
    setattr(TracingQuantumSession, _name, _static_only(_name))
```

Without the subclass, each stub has to be written out by hand with its full signature, so mypy can check the call.

> [!NOTE]
> The list above is an example. The full list of static-only methods is taken from `QuantumSession` (and the `QuantumCircuit` methods it inherits) when this step is implemented. A test checks that every public method of `QuantumSession` either works in `TracingQuantumSession` or is in the list, so the list can't fall out of date.

## Drawbacks
[drawbacks]: #drawbacks

- Step 3 changes the type of `.reg`, which is a breaking change for code that treats it as a `list`.
- Static-only code that uses `len()` or loops over `qv.reg` needs a narrowing check or has to use `qv.size` instead.
- `some_list += qv.reg` changes behavior quietly: it rebinds instead of extending (see Breaking changes). This one is easy to miss, so it's called out in the migration guide.
- Step 1 adds a check on every gate (or every qubit access). `check_for_tracing_mode()` is cheap, but the overhead should be measured on large static circuits before the check is turned on everywhere.
- Step 4 makes `hasattr(qs, "statevector")` return `True` in tracing mode. Code that used `hasattr` to detect the mode will need to change.
- Making `TracingQuantumSession` a subclass of `QuantumSession` may pull in `QuantumSession` state it doesn't need, since `QuantumSession` is itself a `QuantumCircuit` subclass. A shared base class avoids that but takes more work.

## Unresolved questions
[unresolved-questions]: #unresolved-questions

1. **Where should the mode check (Step 1) run?** At gate application, at qubit indexing, or when a `QuantumVariable` is created? Gate application catches the most cases, and qubit indexing catches them earlier. Both can coexist.

2. **Is reassigning `.reg` safe for session bookkeeping?** Step 2 relies on `qv.reg = ...`. The session should still track qubit ownership correctly when a qubit moves from one variable to another, for example in the LSB transfer.

3. **Does `DynamicQubitArray` support negative indices and slices?** The examples above use `n` to be safe. If negative indices work, rotate right could just be `reg[-1:] + reg[:-1]`.

4. **Should `.reg` stay public?** Qubits are also reachable through `qv[i]` and `qv[a:b]`. If `.reg` became `._reg`, the public interface would go through `__getitem__` / `__setitem__`, and typing would get simpler. But a lot of internal and user code uses `.reg`.

5. **How should `TracingQuantumSession` relate to `QuantumSession`?** Subclass, shared base class, or `Protocol`? This decides how `.qs` gets typed after Step 4, and whether the stubs can be generated in a loop.

6. **Should `StaticModeOnlyError` subclass `ModeMixingError`?** This RFC says yes, so one `except` catches both. The alternative is two separate errors with a shared base like `QrispModeError`.

7. **Are there other structural blockers for type safety?** `.reg` / `.qs` is the biggest one, but other attributes or functions may have the same two-type pattern and should be handled in the same sweep.

8. **What about `isinstance(qv.reg, list)` in user code?** After Step 3 it's `False` in both modes. Options: `isinstance(qv.reg, StaticQubitArray)`, or a helper like `qv.is_static`.

## Future possibilities
[future-possibilities]: #future-possibilities

- **Full `py.typed` compliance.** Once `.reg` and `.qs` are typed, the rest of the public API can follow: gate functions, the `QuantumCircuit` subclasses, and the compilation pipeline. This RFC comes first.

- **Generic `QuantumVariable[Mode]`.** `QuantumVariable` could be parameterized by mode (`QuantumVariable[Static]` vs `QuantumVariable[Dynamic]`), so functions can declare which mode they support. It's a lot more complex, and probably only worth it if the mode-agnostic approach turns out too limiting.

- **Protocol instead of a base class.** `QubitArray` could be a `typing.Protocol` instead of an ABC. That avoids inheritance and uses structural typing, which is more Pythonic. The downside: protocols are harder to discover, while a base class shows up in `help()` and in IDE class trees.

- **Linting.** A mypy/pyright plugin could spot `isinstance(qv.reg, list)` and suggest the new pattern, or flag list-only operations without a mode check.

- **Typing single qubits.** `Qubit` has the same static/dynamic split. A `Qubit[Mode]` could extend the same idea to single qubits.

## Public API impact
[public-api-impact]: #public-api-impact

### Additions

- `ModeMixingError`: raised when a `QuantumVariable` is used in the wrong mode.
- `StaticModeOnlyError`: subclass of `ModeMixingError`, raised when a static-only session method is called while tracing.
- `QubitArray`: abstract base class for registers, with `.size`, `__getitem__`, `__add__`, and `__radd__`.
- `StaticQubitArray`: the static register, based on `tuple`. Replaces `list[Qubit]`.
- Error stubs on `TracingQuantumSession` for static-only methods (`statevector`, `compile`, `depth`, etc.).

### Changes

- `QuantumVariable.reg` becomes a property typed as `QubitArray`. Its setter also accepts a `list[Qubit]` and converts it.
- `QuantumVariable.qs` is typed as `QuantumSession`.
- `DynamicQubitArray` subclasses `QubitArray` and raises on `bool()`.
- `jlen` and `jrange` treat `StaticQubitArray` like they treat `list` today.
- Algorithms that used `pop`/`insert` on `.reg` (quantum backtracking, modular multiplication, ripple division, adder carry extraction, `QuantumVariable.reduce`) now work in Jasp.

### Breaking changes

- **`qv.reg` is no longer a `list`.** In static mode it's a `StaticQubitArray`. Calling `.pop()`, `.insert()`, or `.append()` on it breaks. **Migration:** use slicing and `+` as in Step 2.
- **`isinstance(qv.reg, list)` returns `False`.** Switch to `isinstance(qv.reg, StaticQubitArray)` or `check_for_tracing_mode()`.
- **`if qv.reg:` is static-only.** It raises on a dynamic register instead of returning `True`. Use `qv.reg.size > 0`, or branch on `check_for_tracing_mode()`.
- **`some_list += qv.reg` no longer extends the list.** `StaticQubitArray.__radd__` runs first, so `some_list` is rebound to a new `StaticQubitArray`. Other references to the original list don't see the change. Use `some_list.extend(qv.reg)` in static-only code.
- **Mixing modes raises.** Code that used a static variable inside `make_jaspr` (or the other way around) and happened to work now raises `ModeMixingError`.
- **`hasattr(qs, "statevector")` is `True` in tracing mode.** Use `check_for_tracing_mode()` to detect the mode instead.

### Backwards compatibility

Steps 1, 2 and 4 don't break correct code. Step 1 does turn some silent mode mixing into an error, which is the point. Step 4 changes an `AttributeError` into a `StaticModeOnlyError` and changes what `hasattr` returns.

Step 3 is the only step that changes the type of `.reg`. It can be rolled out with a deprecation period:

1. Add `QubitArray` and `StaticQubitArray`, but keep `.reg` as a `list`.
2. Store static registers in a small `list` subclass that warns on `.pop()`, `.insert()`, and `.append()`:

    ```python
    class _DeprecatedRegList(list):
        def pop(self, *args):
            warnings.warn(
                "Changing qv.reg in place is deprecated. Use slicing and + "
                "instead, e.g. qv.reg = qv.reg[1:].",
                DeprecationWarning,
                stacklevel=2,
            )
            return super().pop(*args)
        # same for insert and append
    ```

3. In the next minor release, switch `.reg` to `StaticQubitArray`.

Alternatively, since changing `.reg` in place was never documented, the change could be made directly with a changelog entry.

### Migration

| Before | After | Works in |
|--------|-------|----------|
| `qv.reg.pop(0)` | `q = qv.reg[0]; qv.reg = qv.reg[1:]` | Both modes |
| `qv.reg.pop(-1)` | `n = qv.size; q = qv.reg[n - 1]; qv.reg = qv.reg[:n - 1]` | Both modes |
| `qv.reg.append(q)` | `qv.reg = qv.reg + [q]` | Both modes |
| `qv.reg.insert(0, q)` | `qv.reg = [q] + qv.reg` | Both modes |
| `len(qv.reg)` | `qv.size` or `jlen(qv.reg)` | Both modes |
| `for q in qv.reg:` | `for i in jrange(qv.size): q = qv.reg[i]` | Both modes |
| `if qv.reg:` | `if qv.reg.size > 0:` | Both modes |
| `isinstance(qv.reg, list)` | `isinstance(qv.reg, StaticQubitArray)` | Both modes |
| `some_list += qv.reg` | `some_list.extend(qv.reg)` | Static only |
| `hasattr(qv.qs, "statevector")` | `check_for_tracing_mode()` | Both modes |

## Implementation plan
[implementation-plan]: #implementation-plan

Each PR below is self-contained: it lands with its own tests, keeps existing tests green, and doesn't need a later PR to be useful.

| # | PR | Owner | Depends on |
|---|----|-------|------------|
| 1 | Add `ModeMixingError` and the mode check at gate application. Measure the overhead on a large static circuit. | TBD | – |
| 2 | Rewrite the quantum backtracking rotations with slicing. Add static vs. Jasp tests. | TBD | – |
| 3 | Rewrite the LSB transfer in modular multiplication and ripple division. Add static vs. Jasp tests. | TBD | – |
| 4 | Rewrite carry extraction in the adders. Add static vs. Jasp tests. | TBD | – |
| 5 | Rewrite `QuantumVariable.reduce` with slicing, and merge the static and dynamic branches of `extend`. | TBD | – |
| 6 | Add `QubitArray` and `StaticQubitArray`, and make `DynamicQubitArray` subclass `QubitArray` (with `__bool__` raising). `.reg` stays a `list`. | TBD | – |
| 7 | Turn `.reg` into a property with a setter, and add `_DeprecatedRegList` with deprecation warnings. | TBD | 6 |
| 8 | Replace every `isinstance(self.reg, list)` check, and update `jlen` / `jrange`. | TBD | 6 |
| 9 | Switch static registers to `StaticQubitArray` and annotate `.reg` as `QubitArray`. Run mypy/pyright on the codebase and fix what it finds. | TBD | 2, 3, 4, 5, 7, 8 + one minor release |
| 10 | Add `StaticModeOnlyError` and the stubs on `TracingQuantumSession`, with the test that keeps the static-only list complete. | TBD | 1 |
| 11 | Make `TracingQuantumSession` a subclass of `QuantumSession` (or add a shared base) and annotate `.qs` as `QuantumSession`. | TBD | 10 |
| 12 | Update docs, changelog, and migration guide. | TBD | all |
