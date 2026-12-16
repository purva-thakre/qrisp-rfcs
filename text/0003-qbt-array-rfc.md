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

A type checker like `mypy`, `pyright` or `ty` reads the code without running it. It expects each attribute to have one type that's true everywhere, and it uses that type to decide which operations are allowed. This is where things diverge, as the code doesn't reveal the mode at all. Whether the code works depends on the execution mode, not on the code itself. The same function, called with the same input type, can succeed in static mode and crash in dynamic mode or vice versa. The checker has no way to tell which mode applies.

Today's type annotations make this worse in two ways:

- **`.reg` is typed as `Any`**, so the checker doesn't check any operation on it. That's harmless in static mode, where `.reg` really is a list. In dynamic mode it lets bugs through: `qv.reg.pop(0)` passes the checker, then fails during tracing with `AttributeError: 'DynamicQubitArray' object has no attribute 'pop'`. Nothing in the error points to dynamic mode as the cause. It only names `DynamicQubitArray`, an internal class users rarely know about.
- **`.qs` is typed as a union of `QuantumSession` and `TracingQuantumSession`**, so the checker only allows methods that both classes have. This rejects valid code: `statevector()` exists only on `QuantumSession`, so it's only available in static mode. A static-mode call like `qv.qs.statevector()` works at runtime, but the checker still flags it because it can't rule out dynamic mode.

As a result, type checkers miss real bugs in dynamic mode and flag correct code in static mode. This proposal has four steps:

1. `ModeMixingError`: a clear error when a `QuantumVariable` created in static mode is used inside a traced function, or one created inside a traced function is used outside it. Inside traced code, every `QuantumVariable` is then guaranteed to have been created while tracing.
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

This section goes through the four steps listed in the [Summary](#summary) in more detail.

### Step 1: `ModeMixingError`

A `QuantumVariable` should only be used in the mode it was created in. This new error is raised when that's broken: a variable created in static mode is used inside a traced function, or one created inside a traced function is used outside of it, for example after leaking out through a global variable.

```python
class ModeMixingError(Exception):
    """A QuantumVariable was used in a mode it was not created in."""
```

Today, mixing modes ends in an error that says nothing about modes. In the example from [Checking the mode](#checking-the-mode), applying `h` to a variable created in static mode inside a traced function raises `TypeError: Argument 'qv_0.0' of type '<class 'qrisp.circuit.qubit.Qubit'>' is not a valid JAX type`. After Step 1, the same code raises a `ModeMixingError` that says the variable was created in static mode but used inside a traced function, and that it should be created inside the traced function instead.

**How the check works.** It combines the two checks from [Checking the mode](#checking-the-mode). `check_for_tracing_mode()` says which mode the code is running in. The type of `.reg` says which mode the variable was created in. If the two don't match, it raises:

```python
def _check_mode(qv: QuantumVariable) -> None:
    tracing = check_for_tracing_mode()
    created_while_tracing = isinstance(qv._reg, DynamicQubitArray)
    if tracing and not created_while_tracing:
        raise ModeMixingError(
            f"The QuantumVariable '{qv.name}' was created in static mode but "
            "used inside a traced function. Create the variable inside the "
            "traced function instead."
        )
    if created_while_tracing and not tracing:
        raise ModeMixingError(
            f"The QuantumVariable '{qv.name}' was created inside a traced "
            "function but used outside it. Return its measured value "
            "from the function instead of the variable itself."
        )
```

Each message says what went wrong and how to fix it. With this check in place, every `QuantumVariable` used inside a traced function was also created while tracing.

**Where the check runs.** `_check_mode` only helps if it runs before anything goes wrong, so it has to be called from somewhere every use of a `QuantumVariable` goes through.

**The `.reg` getter.** Nearly everything you do with a variable reads `qv.reg` first to get its qubits. Indexing does: `qv[0]` is just `qv.reg[0]`. So do gates like `h(qv)`, controlled blocks like `with control(qv[0]):`, arithmetic like `qv += 1`, and environments like `conjugate`. Today `.reg` is a plain attribute, so reading it can't run any code. Step 1 turns it into a property. A property looks like an attribute from the outside, but reading it calls a function, the getter. The getter calls `_check_mode` and then returns the qubits. Every read of `qv.reg` is checked this way, wherever it comes from, including code that reads `qv.reg[0]` directly.

**`find_qs`.** The getter misses one case: a variable created inside a traced function and then used outside it. `h(qv)`, `measure(qv)` and `reset(qv)` don't start by reading `qv.reg`. They first call `find_qs` to find the session the variable belongs to, and then work with that session. For this variable, the session is the `TracingQuantumSession` from the trace that already finished, and using it fails right away. `h(qv)` raises `AttributeError: 'NoneType' object has no attribute '_trace'`, and `measure(qv)` raises `TypeError: 'TracingQuantumSession' object is not callable`. Both happen before `qv.reg` is read, so the getter never runs. So `find_qs` calls `_check_mode` too, and these calls raise `ModeMixingError` instead.

### Step 2: Slicing instead of `pop`/`insert`

### Step 3: `QubitArray`, one type for `.reg`

### Step 4: Typed stubs on `TracingQuantumSession`

## Drawbacks
[drawbacks]: #drawbacks

## Future possibilities
[future-possibilities]: #future-possibilities

- **Full `py.typed` compliance.** Once `.reg` and `.qs` are typed, the rest of the public API can follow: gate functions, the `QuantumCircuit` subclasses, and the compilation pipeline. This RFC comes first.

- **Generic `QuantumVariable[Mode]`.** `QuantumVariable` could be parameterized by mode (`QuantumVariable[Static]` vs `QuantumVariable[Dynamic]`), so functions can declare which mode they support. It's a lot more complex, and probably only worth it if the mode-agnostic approach turns out too limiting.

- **Protocol instead of a base class.** `QubitArray` could be a `typing.Protocol` instead of an ABC. That avoids inheritance and uses structural typing, which is more Pythonic. The downside: protocols are harder to discover, while a base class shows up in `help()` and in IDE class trees.

- **Linting.** A mypy plugin or a lint rule could spot `isinstance(qv.reg, list)` and suggest the new pattern, or flag list-only operations without a mode check.

- **Other attributes with the same split.** `.reg` and `.qs` are the biggest blockers for type safety, but other attributes or functions may have the same two-type pattern. They should be found and handled the same way.

- **Typing single qubits.** `Qubit` has the same static/dynamic split. A `Qubit[Mode]` could extend the same idea to single qubits.

- **Variables shared between traced functions.** A variable created in one traced function and used in another passes the mode check, because both run while tracing, and nothing else catches it today. The check could also compare the variable's session with the current `TracingQuantumSession`.

## Public API impact
[public-api-impact]: #public-api-impact

### Additions

### Changes

### Breaking changes

### Backwards compatibility

### Migration

## Implementation plan
[implementation-plan]: #implementation-plan
