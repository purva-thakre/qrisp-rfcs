# RFC 001: Introduce an in-place adder class

- Feature Name: `QuantumAdder` Class
- Start Date: 2026-11-05
- RFC PR: https://github.com/purva-thakre/qrisp-rfcs/pull/2
- Qrisp Issue: N/A

## Summary
[summary]: #summary

Qrisp has seven in-place adders. They all do the same thing (add a value stored from one input into another), but each one has a different signature, different optional parameters, and different input handling. There is no shared type, no shared validation, and no way to check at runtime whether a given function is actually a valid in-place adder. The tooling that exists (amending adders to handle mixed inputs, verifying correctness) is split across separate files, and a user who provides a custom adder has to discover each piece on their own.

This RFC walks through every in-place adder in Qrisp and the tooling around them, then proposes a thin wrapper `QuantumAdder` class that gives them a standard interface without changing how any of them works.

## Motivation
[motivation]: #motivation

In-place addition is the single primitive underlying all arithmetic in Qrisp. Subtraction is performed by negating before adding; multiplication reduces to repeated addition; comparisons are implemented as a subtraction followed by a sign check; and Montgomery reduction decomposes into a series of additions and shifts. Any out-of-place arithmetic operations store the result of the in-place adder in a new `QuantumVariable`. In short, the in-place adders are the foundation on which the entire arithmetic stack rests.

Today, if you want to use a specific adder for your computation, you have to know which function to import, what arguments it expects, and whether it works in your execution mode (static vs. dynamic). If you want to swap one adder for another, you have to check that the replacement accepts the same input types and handles carry/control qubits the same way. There is no common interface that lets you treat adders interchangeably.

This also makes it hard to introduce a custom adder. Qrisp has tooling for amending adders (so they handle mixed input types like integers and generic quantum variables) and for verifying the custom adder works as expected by running a standard correctness test suite. But this tooling is easy to miss. It lives in separate files, uses a different calling convention than the adders themselves, and is not referenced anywhere. A user who implements a new in-place adder in Qrisp has to read the source to find out that `ammend_inpl_adder` and `inpl_adder_test` exist, call them in the right order, and work around their respective quirks. Note that both functions require significant refactoring on their own, which this RFC also addresses.  While these functions are not named with a leading underscore (which would signal they're private), they should not be treated as part of the public API.

Wrapping each adder in a `QuantumAdder` class gives them a shared type, puts the tooling where users can find it, and lets any arithmetic function accept an adder as a parameter and pass it through to the operations underneath

## Background and current architecture
[background-and-current-architecture]: #background-and-current-architecture

> [!NOTE]
> Whenever a generic `QuantumVariable` is described as an input to an in-place adder, it refers only to the subtypes that allow a numerical value to be encoded in them. Thus, this document excludes `QuantumChar` and `QuantumString` from the discussion.

Every adder does the same fundamental thing: $b \mathrel{+}= a$ on generic `QuantumVariable` objects in static and/or dynamic mode. The first operand `a` can be either a classical integer, a `BigInteger` or a `QuantumVariable`. The second operand `b` is always a `QuantumVariable` and is where the result is stored such that the addition happens in place. Beyond the two operands, an adder may accept a carry-in qubit (an incoming carry from a previous addition), a carry-out qubit (to capture overflow), and a control qubit (so the addition only happens when the control `QuantumVariable` is in state `1`). The adders differ in how they compute and propagate carries through the qubit chain, and in which of these optional inputs they support.

But, as stated previously, they are all inconsistently defined in Qrisp. This section provides a description of how each in-place adder works and where it stands in terms of moving towards a unified interface. The Cuccaro and Gidney adders were refactored recently and now serve as the reference design that the other adders are being brought in line with (except the venting based Gidney adder). The Thapliyal adder ([PR #714](https://github.com/eclipse-qrisp/Qrisp/pull/714)), Remaud adder ([PR #1001](https://github.com/eclipse-qrisp/Qrisp/pull/1001)), and Fourier adder ([PR #960](https://github.com/eclipse-qrisp/Qrisp/pull/960)) all have open PRs that refactor them to match the Cuccaro/Gidney interface.


| Adder | How it adds | Depth | Ancillas | Carry-in | Carry-out | Control | Modes | Refactored? |
|-------|------------|-------|----------|:--------:|:---------:|:-------:|-------|-------------|
| `cuccaro_adder` | MAJ/UMA ripple carry | $O(n)$ | 1 | ✅ | ✅ | ✅ | Both | ✅ |
| `gidney_adder` | AND-based ripple carry | $O(n)$ | $O(n)$ | ✅ | ✅ | ✅ | Both | ✅ |
| `gidney_cq_venting` | Measured carry chain | $O(n)$ | 3 clean | ✅ | ✅ | ✅ | JASP only | ✅ |
| `fourier_adder` | QFT + phase rotations | $O(n)$ parallel or $O(n^2)$| 0 | ❌* | ❌* | ❌* | Both | 🚧 |
| `remaud_adder` | Log-depth ripple carry | $O(\log^2 n)$ | 0 | ❌* | ✅ | ❌* | Both | 🚧 |
| `qcla` | Brent-Kung carry tree | $O(\log n)$ T-depth | $O(n)$ | ❌ | ❌ | ✅ | Both | Removing |
| `thapliyal_adder` | TR-gate ripple carry | $O(n)$ | 1† | ❌* | ❌* | ❌* | Static only (old) | 🚧 |

**Legend:**

- Carry/Control columns
    - ✅ supported today
    - ❌ not supported
    - ❌* not supported yet, planned as part of the refactor
- Ancillas column
    - † The Qrisp implementation of the Thapliyal adder allocates one output qubit for the carry; the paper claims 0 ancilla inputs
- Refactored? column
    - ✅ done
    - 🚧 in progress
    - `Removing` no refactor

To summarize, they all do $b \mathrel{+}= a$, but there's no way to write code that says "give me any adder" without knowing which specific one you're dealing with.

### Cuccaro Adder

Cuccaro is a ripple-carry adder based on [arXiv:quant-ph/0410184](https://arxiv.org/abs/quant-ph/0410184).

The adder walks through the register one bit at a time, from least significant to most significant. At each position it applies a MAJ (majority) gate sequence, which computes whether the addition at that position produces a carry. The carry feeds into the next position. After all carries are computed, the adder walks back through the register applying UMA (unmajority-and-add) gate sequences, which compute the final sum bits and clean up the carry ancillas.

Cuccaro is the simplest adder in Qrisp: linear depth (proportional to the number of qubits), one ancilla qubit for the carry chain. Input `a` can be an integer, a binary string, a `BigInteger`, or a `QuantumVariable`. Input `b` must be a `QuantumVariable`. When `a` is classical, the Qrisp Cuccaro adder function encodes the value into a temporary quantum variable internally.

The paper reports a depth of $2n + O(1)$, using $2n + O(1)$ Toffoli gates, $5n + O(1)$ CNOT gates, and $2n + O(1)$ negations, all with a single carry ancilla. As discussed in the Gidney adder paper, implementing these Toffolis with the standard construction gives a T-count of $8n + O(1)$.

It has the `@custom_control` decorator, supports carry-in, carry-out, and control qubits, and works in both static and dynamic (JASP) modes. This is the reference implementation that other adders are being refactored to match.

### Gidney Adder

Gidney is an AND-based adder from [arXiv:1709.06648](https://arxiv.org/abs/1709.06648). Same signature and same input flexibility as Cuccaro.

Like Cuccaro, this is a ripple-carry adder that walks through the register bit by bit. The difference is in how it computes carries. Instead of MAJ/UMA gates, it uses AND gates (a type of Toffoli gate that can be uncomputed with a single measurement). The AND gate computes whether two bits are both 1. By chaining these together with CNOT gates, the adder builds up the carry chain.

A practical advantage appears when `a` is classical. The paper describes only quantum-quantum addition (plus controlled and out-of-place variants), but Qrisp specializes the same carry chain for classical `a`: it reads the bits of the classical value and uses them as controls, so `a` is never encoded into qubits. This avoids the temporary register that Cuccaro needs, saving qubits and gates. The classical-constant formulation of this idea is due to Häner, Roetteler, and Svore ([arXiv:1611.07995](https://arxiv.org/abs/1611.07995)).

The Gidney adder has the same $O(n)$ depth as the Cuccaro adder for quantum-quantum addition, but it uses $O(n)$ carry ancillae (the carry chain keeps one ancilla per bit) rather than Cuccaro's single ancilla. For classical-quantum addition it's more efficient because it avoids the temporary encoding. In detail, the paper's $n$-bit adder has a T-count of $4n + O(1)$, a measurement depth of $2n + O(1)$, and requires $n$ ancillae. Each temporary logical-AND costs 4 T gates and has measurement depth 2, and its uncomputation costs no T gates.

The Qrisp Gidney adder implementation has `@custom_control`, full carry support, and works in both modes.

### Fourier Adder

Fourier is a Draper-style adder that works in the Fourier basis, based on [arXiv:quant-ph/0008033](https://arxiv.org/abs/quant-ph/0008033).

Instead of computing carries like the other adders, this one transforms `b` into the Fourier basis using a Quantum Fourier Transform (QFT). In the Fourier basis, addition becomes a series of phase rotations. Each qubit of `a` adds a small phase to each qubit of `b`, and the phases add up to the correct sum. Then the inverse QFT transforms `b` back to the computational basis. No ancillas needed as the construction does not require temporary carry bits, but the number of phase gates is quadratic (every qubit of `a` interacts with every qubit of `b`).

The exact QFT-based addition uses $O(n^2)$ gates. The paper notes that the approximate QFT (AQFT) reduces this to $O(n \log n)$ operations, and that with enough parallelism ($n/2$ simultaneous two-qubit gates) the circuit runs in about $n + 1$ time slices, or $O(\log n)$ time slices with the AQFT.

The `perform_QFT` flag in the Qrisp implementation lets you skip the QFT/inverse-QFT when you're chaining multiple additions. You apply the QFT once at the start, do all your additions in the Fourier basis, and apply the inverse QFT once at the end.

Currently `a` can be an integer, a `QuantumVariable`, or a list of qubits. Same for `b`. The signature is different from Cuccaro/Gidney: no carry-in, carry-out, or control parameters, no `@custom_control` decorator.

> [!IMPORTANT]
> Work is in-progress to consolidate the separately defined static and dynamic versions of the Fourier adder into a single function compatible in both modes. This refactoring also works to bring the Fourier adder signature in-line with the Cuccaro adder. 

### Remaud Adder

Remaud is an ancilla-free adder with polylogarithmic depth, based on [arXiv:2501.16802](https://arxiv.org/abs/2501.16802).

The other adders process carries one after another (linear depth) or use extra qubits to compute them in parallel (QCLA). Remaud takes a different approach: starting from the Takahashi ripple-carry circuit, it replaces the CNOT and Toffoli ladders that cause the linear depth with logarithmic-depth equivalents. The addition circuit has seven slices: parallel CNOT layers, CNOT ladders, and Toffoli ladders. Each CNOT ladder is decomposed into a recursive $O(\log n)$-depth circuit (Lemma 2) and each Toffoli ladder into an $O(\log^2 n)$-depth circuit (Lemma 4), all without ancilla qubits. The result is $O(\log^2 n)$ depth with zero ancillas, at the cost of an $O(n \log n)$ (linearithmic) gate count.

With the current Qrisp implementation, `a` and `b` must be the same size. `z` is a single qubit for carry overflow. The signature is completely different from Cuccaro/Gidney: no decorator, no carry-in/carry-out/control parameters. Instead it takes an explicit carry qubit as a required third argument.

> [!IMPORTANT]
> Work is in progress to refactor this adder and bring it in-line with the Cuccaro adder.

### QCLA Adder

QCLA is a carry-lookahead adder based on [arXiv:2304.02921](https://arxiv.org/abs/2304.02921) that uses a Brent-Kung tree to compute all carries in parallel, achieving $O(\log n)$ T-depth and $O(n)$ T gates at the cost of $O(n)$ ancilla qubits. It supports classical-quantum and quantum-quantum inputs, has a `ctrl` parameter but no carry-in or carry-out, and does not use the `@custom_control` decorator.

> [!CAUTION]
> Deprecated in [#1028](https://github.com/eclipse-qrisp/Qrisp/pull/1028); removal is tracked in [#1029](https://github.com/eclipse-qrisp/Qrisp/issues/1029) for Qrisp v0.12.

### Thapliyal Adder

Similar to Cuccaro, this walks through the register bit by bit. But instead of MAJ/UMA gates, it uses TR gates, a distinct reversible gate built from one Controlled-V gate, one CNOT gate, and two Controlled-$V^\dagger$ gates (quantum cost 4), where V is the $\sqrt{X}$ gate and $V^\dagger$ is its inverse. The TR gate realizes the Boolean functions $A \cdot \bar{B} \oplus C$ and $A \oplus B$. The carry ripples forward through the chain, and on the way back the sum bits are completed. Linear depth, similar ancilla cost to Cuccaro.

The paper gives two ripple-carry designs, both using TR gates and both without ancilla input bits. The no-input-carry design (Section 4) has a quantum cost of $13n - 8$ and a propagation delay of $(11n - 4)\Delta$. The with-input-carry design (Section 5) has a quantum cost of $15n - 6$ and a delay of $(9n + 1)\Delta$. Qrisp uses the TR gate and allocates one output qubit for the carry; cost and depth remain linear in both cases.

Currently this exists as `thapliyal_procedure`, a low-level function that takes a `QuantumCircuit` object and raw qubit lists. It only works in static mode. `inpl_add` (the legacy dispatcher in `ripple_carry_adder.py`) calls it internally.

> [!IMPORTANT]
> Work is in progress to refactor this adder and bring it in-line with the Cuccaro adder.

### Gidney Venting Adder

Gidney Venting is a carry-venting classical-quantum adder that uses mid-circuit measurements to save qubits.

Like the regular Gidney adder, this builds a classical-quantum carry chain. The trick is that after computing each carry, the adder measures it in the X basis. This "vents" the qubit: the measurement collapses it, freeing it for reuse. The measurement outcome is tracked classically, and later corrections are applied based on the accumulated measurement results. This trades qubit count for measurement count: only 3 clean ancillae are needed regardless of register size.

The paper's constant-workspace construction uses 3 clean ancillae and $4n \pm O(1)$ Toffoli gates at linear ($O(n)$) depth. It also gives a lower-Toffoli variant with $3n \pm O(1)$ Toffolis, 2 clean ancillae, and $n - 2$ dirty ancillae. The Qrisp implementation uses the 3-clean-ancilla construction. It splits the target register in half: the bottom half is added using a clean carry-venting chain (Fig. 2 of the paper), and the top half is added using the paper’s dirty-ancilla construction (Fig. 4), which borrows the bottom-half target qubits as dirty workspace. The 3 clean ancillae provide the streaming carry window and mid-carry bridge throughout.

The catch: `a` must be a classical integer or `BigInteger`. This is a classical-quantum adder only, it can't add two quantum registers. And it only works in JASP mode, because static mode doesn't have mid-circuit measurements. For small registers (under 6 qubits), the overhead isn't worth it, so it falls back to the Gidney adder function.

Has `@custom_control` and full carry support.

### Adder Tooling

The low-level helpers that were duplicated across adder files have been moved into a shared `adder_utilities.py` module. This includes type rejection for non-numeric quantum types (`_reject_unsupported_quantum_types`), optional qubit unwrapping (`_normalize_optional_input_arg`), binary string parsing, bit extraction, and shared type aliases (`QuantumRegister`, `OptionalQubit`). Input validation itself moves to `QuantumAdder.__call__` (see [Input validation](#input-validation)), so individual adders no longer call a separate validation function. This was a necessary first step. But the higher-level tooling (amending, testing, dispatching) is still scattered, and none of the adders have a shared type.

- `ammend_inpl_adder(raw_inpl_adder, ammend_cl_int=True)` in `adder_tools.py` takes a raw adder function and wraps it so it can handle mixed input types: padding shorter registers, truncating longer ones, and encoding classical integers into temporary quantum variables. This only works in static mode; in dynamic mode the wrapper does nothing and passes the arguments through unchanged. The function also has a reversed argument order compared to the raw adders, dead code that is never reached, and no way to discover it exists unless you read the source.

> [!WARNING]
> The existing function is spelled `ammend_inpl_adder` (double m). This will be corrected to `amend` as part of this refactoring. All references to `ammend` in this document use the current spelling for clarity, but the final implementation will use `amend` everywhere.

- `inpl_adder_test(inpl_adder)` in `utility.py` runs a correctness test suite on an amended adder: quantum-quantum and classical-quantum addition, both uncontrolled and controlled, for register sizes 1-6. It also checks for spurious phase introduction. The problem is that it is nowhere near the adder code and is also not compatible in dynamic mode.

- `inpl_add(qf1, qf2, ..., adder="thapliyal")` in `ripple_carry_adder.py` is the `QuantumFloat`-level addition dispatcher. It handles exponent alignment, sign handling, and ancilla management, then calls an adder for the actual bit-level addition. Despite having an `adder` parameter, it only accepts `"thapliyal"`. The one place that handles `QuantumFloat` alignment is hardcoded to one adder and works only in static mode.



## Proposed design
[proposed-design]: #proposed-design

> [!IMPORTANT]
> One thing to keep in mind: this section relies on the [QubitArray RFC](https://github.com/purva-thakre/qrisp-rfcs/pull/5) being implemented first.

Ideally, an in-place adder in Qrisp

* Should be compatible in both static and dynamic modes unless the adder relies on mid-circuit measurements with classically controlled corrections (for example, Gidney's venting adder), which require dynamic mode.
    * Note that these adders only work with integers. They don't need to worry about issues like overflow, exponent alignment, signs, or non-integer inputs (like a `QuantumFloat` with a non-zero exponent). Those are handled at a higher level when quantum types are dispatched (at the level of infix arithmetic). The adder documentation will state this clearly. For example, for operators like +, each type handles these issues itself before using the adder: `QuantumFloat.__iadd__` aligns exponents first, while `QuantumInt.__iadd__` passes values straight to the adder etc.
* Should follow the general signature `(a: SomeClassicalNumberType | QubitArray, b: QubitArray, c_in: Qubit | None = None, c_out: Qubit | None = None, ctrl: Qubit | None = None)`. 
    * Here `a` and `b` are the two integer values to be added, `c_in` and `c_out` designate the optional carry in and carry out values, and `ctrl` is the optional control qubit. `SomeClassicalNumberType` stands for `int`, `np.integer`, `str` (binary string), `BigInteger`, or a traced JAX scalar in dynamic mode.
    * `QubitArray` is the umbrella register type shared by `StaticQubitArray` (static mode) and `DynamicQubitArray` (dynamic mode). It exposes `.size`, indexing, slicing, and `+` for concatenation. Python's `len()` and direct iteration are excluded because a dynamic register's size is a JAX tracer rather than a Python `int`; use `.size` for the size, and Qrisp's `jlen`/`jrange` helpers for mode-agnostic size and iteration (`jlen` returns `.size` for non-list registers).
    * The adder computes $b \leftarrow (a + b + c_{in}) \mod 2^{\text{size}(b)}$ and $c_{out} \leftarrow c_{out} \oplus \text{carry}$, so that `c_out` holds the bit that would otherwise be discarded on wraparound.
    * Adders that do not natively support carry operations declare this in their metadata; for these, `.amend()` emulates the carry logic. In this emulation, `c_out` is treated as an extra most significant bit of `b`, and `c_in` is incorporated by means of a controlled increment.
* `QuantumAdder.__call__` is where the input types are made strict. It accepts the user-facing types in the table below, validates them, and normalizes them to the general signature before invoking the raw adder. This way input handling is done at the level of the `QuantumAdder` class without worrying about messy checks in each adder. 

    A numeric quantum type is a `QuantumVariable` or one of its numeric subclasses, meaning it encodes an integer or float value: `QuantumFloat`, `QuantumInt` (see the [next RFC](https://github.com/purva-thakre/qrisp-rfcs/pull/4) where `QuantumFloat` is going to be split into `QuantumInt` and `QuantumFloat`), `QuantumModulus`, or `QuantumBool`. `QuantumChar` and `QuantumString` are not numeric and are rejected.

    | Parameter | Accepted types |
    |-----------|----------------|
    | `a` | A numeric quantum type, a `QubitArray`, or a classical number (`int`, `np.integer`, `str` binary string, `BigInteger`, or a traced JAX scalar). |
    | `b` | A numeric quantum type or a `QubitArray`. |
    | `c_in` | `Qubit`, a size-1 `QuantumVariable` (including `QuantumBool`), a size-1 `QubitArray`, or a classical value of 0 or 1. |
    | `c_out` | `Qubit`, a size-1 `QuantumVariable` (including `QuantumBool`), or a size-1 `QubitArray`. |
    | `ctrl` | `Qubit`, a size-1 `QuantumVariable` (including `QuantumBool`), or a size-1 `QubitArray`. |

    > [!NOTE]
    > `QuantumBool` is a special case as an input because its size is fixed at 1 qubit and cannot be set by the user, so it can only ever represent 0 or 1.

* Should have a custom controlled version (`@custom_control`) compatible in both modes.
* Should safely handle inputs of unequal sizes as the result always has to fit into the second input `b`.
    * If the sum is larger than `b` can hold, it wraps around (the result is the sum modulo $2^{\text{size}(b)}$).
    * When `a` is larger than `b`, `a` is truncated to match `b.size`.
    * When `a` is smaller, `a` is padded with ancilla qubits that are only used during the addition and safely removed afterward.
    * The second input's size is never adjusted because ancilla qubits written during the addition cannot be safely removed.
* Should leave the first input `a` unchanged. 
* Should cleanup any ancillas that were allocated internally in an adder to compute the in-place addition.
* Should not leave behind any spurious phases on the output. 

### Class definition

The `QuantumAdder` class is intentionally thin. It wraps an existing adder function, validates and normalizes the user-facing input types to the general adder signature, and then delegates the addition itself unchanged. The wrapper gives the function a type you can check against and puts the tooling (amending, verification) in a place where users can find it.

```python
import functools

class QuantumAdder:
    def __init__(self, func, capabilities=None):
        self._raw = func
        self.capabilities = capabilities or AdderCapabilities()
        functools.update_wrapper(self, func)

    def __call__(
        self,
        a: SomeClassicalNumberType | QuantumVariable | QubitArray,
        b: QuantumVariable | QubitArray,
        c_in: Qubit | QuantumVariable | QubitArray | int | None = None,
        c_out: Qubit | QuantumVariable | QubitArray | None = None,
        ctrl: Qubit | QuantumVariable | QubitArray | None = None,
    ):
        a, b, c_in, c_out, ctrl = _validate_and_normalize_inputs(
            a, b, c_in, c_out, ctrl
        )
        return self._raw(a, b, c_in, c_out, ctrl)

    def ammend(self, ammend_cl_int=True):
        """Return an amended QuantumAdder via ammend_inpl_adder."""
        return QuantumAdder(
            ammend_inpl_adder(self._raw, ammend_cl_int=ammend_cl_int),
            capabilities=self.capabilities.extended(
                carries=AdderCapabilities.CARRY_IN | AdderCapabilities.CARRY_OUT,
                control=True,
            ),
        )

    def verify(self):
        """Verify correctness via inpl_adder_test (ammends internally first)."""
        return inpl_adder_test(self.ammend())
```

When a dispatcher performs a capability check, three private helpers classify the arguments into terms the capability object understands. `_input_combination` figures out whether the call is classical-quantum or quantum-quantum. `_requested_carries` checks whether carry-in or carry-out qubits were passed. `_classical_type` identifies the type of a classical first operand (if there is one). All three are implementation details that will be written alongside the class.

Separately, `_validate_and_normalize_inputs` is the strict input gate used by `__call__`: it checks the accepted quantum and classical types, rejects `QuantumChar` and `QuantumString`, normalizes quantum operands to their `QubitArray` registers, unwraps size-1 quantum variables and size-1 `QubitArray` objects passed as `c_in`, `c_out`, or `ctrl` to `Qubit`, and converts a classical `c_in` of 0 or 1 to a qubit. Its return values match the general adder signature.

Each adder's capabilities live in a small, immutable `AdderCapabilities` dataclass. The shorthand constants sit on the class itself (`AdderCapabilities.CQ`, and so on) so they don't clutter the module namespace.

`AdderCapabilities` is how an adder says what it can and can't do. Can the first operand be quantum, or only classical? Which classical types? Does the adder work in static mode, dynamic mode, or both? Does it support carry-in and carry-out? A control qubit? How many ancillas does it need, roughly? How deep is the circuit? The object answers all of these, but it never does any addition itself. It is just a description that lets the dispatcher decide whether a call makes sense before it happens, and raise a clear error when it doesn't.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class AdderCapabilities:
    CQ = frozenset({"cq"})
    QQ = frozenset({"qq"})
    STATIC = frozenset({"static"})
    DYNAMIC = frozenset({"dynamic"})
    BOTH = STATIC | DYNAMIC
    CARRY_IN = frozenset({"in"})
    CARRY_OUT = frozenset({"out"})

    inputs: frozenset[str] = CQ                 # subset of {"cq", "qq"}
    modes: frozenset[str] = STATIC              # subset of {"static", "dynamic"}
    carries: frozenset[str] = frozenset()       # subset of {"in", "out"}
    control: bool = False
    classical_types: frozenset[str] = frozenset({"int", "BigInteger", "str"})
    # planning hints, not correctness guarantees
    ancillas: int | str | None = None
    depth: str | None = None
    min_size: int | None = None

    def __post_init__(self):
        assert "cq" in self.inputs, "every in-place adder supports cq"

    def extended(self, **overrides):
        """Return a copy with some capabilities widened."""
        return replace(self, **overrides)

    def supports(self, *, inputs=None, mode=None, carries=(), control=False,
                 classical_type=None):
        """Return True if this adder handles all the requested capabilities."""
        if inputs is not None and not inputs <= self.inputs:
            return False
        if mode is not None and mode not in self.modes:
            return False
        if not frozenset(carries) <= self.carries:
            return False
        if classical_type is not None and classical_type not in self.classical_types:
            return False
        if control and not self.control:
            return False
        return True
```

When you call a `QuantumAdder` instance, `__call__` validates and normalizes the inputs to the general signature, then invokes the underlying function. The addition itself is unchanged. For example, existing code that calls `cuccaro_adder(a, b)` keeps working because the user-facing input types are a superset of the general signature.

The `.ammend()` method wraps the raw adder through `ammend_inpl_adder` so it can handle mixed input types (different-sized registers, classical integers, etc.). It returns a new `QuantumAdder` whose capabilities are expanded to reflect what the amended wrapper can now handle, so capability checks remain accurate. The `.verify()` method ammends the adder first, then runs it through the standard `inpl_adder_test` correctness suite. This way a user who writes a custom adder doesn't have to know about either of those functions; they just call `.verify()` and get a pass/fail confirming whther their custom adder indeed works as expected.

Both `ammend_inpl_adder` and `inpl_adder_test` are being heavily refactored as part of this work. The current implementations are static-mode only, have reversed argument orders, and contain dead code. The refactored versions will work in both static and dynamic modes, follow the standard input argument order, and align with the `QuantumAdder` interface. The class definition above shows the intended API; the internals of `.ammend()` and `.verify()` will change significantly.

### Using as a decorator

For users writing a new custom adder from scratch, `QuantumAdder` works as a decorator:

```python
@QuantumAdder
def my_custom_adder(a, b, c_in=None, c_out=None, ctrl=None):
    ...
```

This is the intended way to define a new adder going forward. The decorator wraps the function at definition time, so `my_custom_adder` is immediately a `QuantumAdder` instance with `.ammend()` and `.verify()` available. You can still call it like a normal function. The bare decorator applies conservative default capabilities; to declare capabilities explicitly, wrap the function post-hoc:

```python
my_custom_adder = QuantumAdder(
    my_custom_adder,
    capabilities=AdderCapabilities(
        inputs=AdderCapabilities.CQ | AdderCapabilities.QQ,
        modes=AdderCapabilities.BOTH,
        carries=AdderCapabilities.CARRY_IN | AdderCapabilities.CARRY_OUT,
        control=True,
    ),
)
```

If the adder also needs `@custom_control` or another decorator, the stacking order matters: `@QuantumAdder` should be the outermost decorator so it wraps the fully decorated function. Alternatively, users can apply it post-hoc the same way the built-in adders do:

```python
@custom_control
def my_custom_adder(a, b, c_in=None, c_out=None, ctrl=None):
    ...

my_custom_adder = QuantumAdder(my_custom_adder)
```

### Wrapping existing adders

The built-in adders already have their own decorators (several use `@custom_control`). Stacking `@QuantumAdder` on top of `@custom_control` could cause decorator interaction issues, so wrapping is applied post-hoc at the bottom of each adder's module instead:

```python
CUCCARO_CAPABILITIES = AdderCapabilities(
    inputs=AdderCapabilities.CQ | AdderCapabilities.QQ,
    modes=AdderCapabilities.BOTH,
    carries=AdderCapabilities.CARRY_IN | AdderCapabilities.CARRY_OUT,
    control=True,
    ancillas=1,
    depth="O(n)",
)

cuccaro_adder = QuantumAdder(cuccaro_adder, capabilities=CUCCARO_CAPABILITIES)
```

This reassigns the module-level name to the wrapped version. Since `QuantumAdder` is callable, reassigning the module-level name means every existing import and call site keeps working without changes. Each built-in adder declares its own capability object at its module level. The same pattern is used to wrap all the other built-in adders.

### Classical-quantum-only adders

Most adders accept both quantum-quantum and classical-quantum input combinations. The Gidney Venting adder is the exception: it only works with classical-quantum inputs (the first argument must be an integer or `BigInteger`, never a quantum register). The `QuantumAdder` interface needs to handle this gracefully rather than letting the user hit a confusing error deep in the carry-venting logic.

The solution is to let each adder declare what it supports up front via metadata, so downstream code can check before calling and either pick a different adder or raise a clear error message.

#### Capability metadata

Each `QuantumAdder` instance carries an `AdderCapabilities` object (defined alongside the class above) that describes what the adder natively supports. Rather than a growing set of independent booleans, the capability object groups related options into sets. Cuccaro, for example, is fully capable: its `CUCCARO_CAPABILITIES` (shown above) declares `inputs=AdderCapabilities.CQ | AdderCapabilities.QQ`, `modes=AdderCapabilities.BOTH`, `carries=AdderCapabilities.CARRY_IN | AdderCapabilities.CARRY_OUT`, and `control=True`.

Gidney Venting, by contrast, is classical-quantum only and dynamic only:

```python
gidney_cq_venting_adder = QuantumAdder(
    gidney_cq_venting_adder,
    capabilities=AdderCapabilities(
        inputs=AdderCapabilities.CQ,
        modes=AdderCapabilities.DYNAMIC,
        carries=AdderCapabilities.CARRY_IN | AdderCapabilities.CARRY_OUT,
        control=True,
        classical_types=frozenset({"int", "BigInteger"}),
        ancillas=3,
        depth="O(n)",
        min_size=6,
    ),
)
```

The fields mean:

- `inputs`: which input combinations the adder accepts. Every in-place adder supports `"cq"` (classical-quantum), so it is always present; `"qq"` (quantum-quantum) is added only when supported. There is no separate `supports_cq` flag because it is an invariant.
- `modes`: which execution modes the adder works in, as a subset of `{"static", "dynamic"}`. `AdderCapabilities.BOTH` means the adder is mode agnostic.
- `carries`: which carry directions the adder natively supports, as a subset of `{"in", "out"}`. This distinguishes adders that support only carry-out (for example Remaud) from those that support both.
- `control`: whether the adder natively supports a control qubit. Control support is already live for the reference adders (Cuccaro and Gidney); other adders may gain it as they are refactored.
- `classical_types`: which classical types are accepted for the first operand. `supports()` checks this when a classical first operand is passed.
- `ancillas`, `depth`, `min_size`: optional planning hints used by adder selection. These are for display and coarse selection only, not numerical cost comparison; `ancillas` deliberately accepts either a concrete count (`1`) or a complexity expression (`"O(n)"`). `min_size` is consumed by the `inpl_add` dispatcher, not by users; an adder may still implement its own fallback internally, as Gidney Venting does for registers smaller than 6 qubits.

The metadata describes native support. `.ammend()` returns a new `QuantumAdder` with expanded capabilities for anything the amendment layer synthesizes (for example, carry-in/carry-out emulation), so later capability checks reflect the amended behavior.

For the built-in adders, the metadata is known upfront and set when the adder is wrapped. For a custom adder, capabilities are passed to `QuantumAdder`; if omitted, the conservative defaults apply (`inputs=AdderCapabilities.CQ`, `modes=AdderCapabilities.STATIC`, no carries, no control) rather than assuming the adder is fully capable. `.verify()` can then confirm the behavior before the user relies on it.

Any function that dispatches to an adder (like `inpl_add`) checks `adder.capabilities.supports(...)` before invoking it. If the adder doesn't support the current execution mode, input combination, classical type, or requested control/carry behavior, the dispatcher raises a clear error instead of letting the adder fail deep in its internals with an unhelpful traceback. Direct callers can use the same `supports(...)` method.

### Adder selection

Today, `inpl_add` is hardcoded to call `thapliyal_procedure`. With `QuantumAdder` and capability metadata, it can accept any adder and validate it against the current context. If no adder is passed, it picks a sensible default. If the passed adder doesn't support the current execution mode or the input combination (for example, passing Gidney Venting for a quantum-quantum addition), the dispatcher raises an error that explains what went wrong and which adders would work instead.

This also opens the door to smarter defaults in the future. For instance, if both inputs are classical-quantum and the execution mode is dynamic, the dispatcher could prefer Gidney Venting for its low qubit cost. The optional `ancillas`, `depth`, and `min_size` hints give the dispatcher enough information to make that choice without hardcoding adder-specific logic. But for now, the goal is just to accept any `QuantumAdder` and validate it, not to build a full auto-selection heuristic.

### Type pluggability

`inpl_add` becomes the single entry point for in-place addition, with an optional `adder` parameter typed as `QuantumAdder`. Instead of being hardcoded to one adder, it gives the user access to all of them:

```python
result = inpl_add(a, b, adder=gidney_adder)
```

When no adder is passed, `inpl_add` picks a default based on the capability metadata: what execution mode is active, whether the inputs are classical-quantum or quantum-quantum, and what each adder supports. The user can override this by passing a specific adder, and the dispatcher validates that it's compatible with the current context before calling it.

The same `adder` parameter propagates to higher-level operations like `multiply`, comparisons, and Montgomery reduction. Each of these ultimately calls `inpl_add` somewhere, and the adder choice flows down through the stack. A user who wants Gidney everywhere can pass it once at the top level of a quantum type, and every addition underneath uses it.

### Input validation

Input validation happens in two layers. `QuantumAdder.__call__` is the input validator: it accepts the user-facing types in the table above, rejects invalid inputs (including `QuantumChar` and `QuantumString`), and normalizes everything to the general signature before calling the raw adder. Raw adders therefore assume the general signature and no longer call a separate `_validate_adder_inputs` function.

Because both quantum operands are normalized to the `QubitArray` from the [QubitArray RFC](https://github.com/purva-thakre/qrisp-rfcs/pull/5), the rest of the adder stack only ever has to deal with that one interface instead of branching on the static and dynamic register classes. That means, for example, that `ammend_inpl_adder` can size its padding with `QubitArray.size` rather than checking for `StaticQubitArray` vs. `DynamicQubitArray`. It also means the shared typing aliases for adder inputs (`QuantumRegister`, `OptionalQubit`) are no longer needed and can be removed.

Everything above that is the responsibility of the quantum type, not the adder. Concerns like exponent alignment, sign handling, precision validation, and modular reduction are handled by each type’s own `__iadd__` before it dispatches to the adder. By the time the raw adder is called, `QuantumAdder.__call__` has already normalized the inputs to the general signature. The details of what each type needs to do before calling the adder are left to the RFCs that refactor the methods for those types.


## Unresolved questions
[unresolved-questions]: #unresolved-questions

1. **How should the Fourier adder's `perform_QFT` flag work within the `QuantumAdder` interface?** The flag lets users skip the QFT/inverse-QFT when chaining multiple additions in the Fourier basis. This is adder-specific state that doesn't fit the generic signature. Options: make it a parameter on the `QuantumAdder` instance, have the Fourier adder detect internally whether `b` is already in the Fourier basis, or handle it outside the adder entirely.

2. **What verification strategy works in both static and dynamic mode?** The current `inpl_adder_test` relies on statevector inspection, which is static-only. The refactored `.verify()` needs a single test path that works in both modes, consistent with the project's bias towards mode-agnostic code. Measurement-based checking is one option, but it trades exactness for statistical confidence.

3. **What should the default adder be?** When no adder is passed to `inpl_add`, it needs to pick one. The choice depends on what tradeoffs matter most by default (depth vs. ancilla count vs. gate count) and whether the default should vary by execution mode or input type.

### Additional adders

Two published adders are worth wrapping as `QuantumAdder` instances in a future release:

- **Takahashi adder** ([arXiv:0910.2530](https://arxiv.org/abs/0910.2530)). An ancilla-free ripple-carry adder with O(n) depth and O(n^2) gates. It occupies a similar niche to the Remaud adder (no workspace qubits needed) but makes a different depth-vs-gate-count tradeoff. Adding it would give users a second zero-ancilla option.

- **DKRS adder** (Draper-Kutin-Rains-Svore, [arXiv:quant-ph/0406142](https://arxiv.org/abs/quant-ph/0406142)). A logarithmic-depth adder using O(n) ancillas. Once QCLA is removed, Qrisp will have no log-depth adder; DKRS would fill that gap with a cleaner construction.

Neither adder is needed for the initial `QuantumAdder` class. They can be implemented later and wrapped with `@QuantumAdder` the same way the existing adders are. For this reason, these adders will be opened up for contributions from community members. 

## Public API impact
[public-api-impact]: #public-api-impact

### Additions

- `QuantumAdder` class: new public type for wrapping adder functions.
- `AdderCapabilities` class, including its `CQ`, `QQ`, `STATIC`, `DYNAMIC`, `BOTH`, `CARRY_IN`, and `CARRY_OUT` class attributes: declarative metadata for what an adder supports.
- `.capabilities` on every wrapped adder, with `supports(...)` for checking a call against them.
- `.ammend()` and `.verify()` methods on every wrapped adder with `ammend` renamed to `amend`.
- `isinstance(x, QuantumAdder)` for type checking.
- Downstream functions (`inpl_add`, `multiply`, etc.) gain an optional `adder` parameter.

### Changes

- Each built-in adder (`cuccaro_adder`, `gidney_adder`, etc.) becomes a `QuantumAdder` instance instead of a plain function. Since `QuantumAdder.__call__` validates and normalizes the user-facing inputs before delegating to the wrapped function, existing code that calls these adders does not need to change.
- `inpl_add` accepts any in-place `QuantumAdder` instead of only `"thapliyal"`.

### Removals

- `qcla` and all its helpers (`cq_qcla`, `qq_qcla`, the Brent-Kung tree implementations). Deprecated in [#1028](https://github.com/eclipse-qrisp/Qrisp/pull/1028); removal is tracked in [#1029](https://github.com/eclipse-qrisp/Qrisp/issues/1029) for Qrisp v0.12.

### Migration

- **Users calling adders directly**: no change needed. `cuccaro_adder(a, b)` still works.
- **Users passing adders to `inpl_add`**: replace `adder="thapliyal"` with `adder=thapliyal_adder` (the wrapped instance).
- **Users with custom adders**: wrap with `@QuantumAdder` or `QuantumAdder(my_func)` to get `.ammend()`, `.verify()`, and type compatibility. Pass an `AdderCapabilities` object to declare native support; the conservative defaults apply if omitted.

## Implementation plan
[implementation-plan]: #implementation-plan

Prerequisite: the [QubitArray RFC](https://github.com/purva-thakre/qrisp-rfcs/pull/5) must land first; the generalized signature and the amending/verification plumbing depend on `QubitArray`.

Each PR below is self-contained: it lands with its own tests, keeps existing tests green, and does not require a later PR to be useful. Where an open refactor already exists (Remaud, Thapliyal, Fourier), the row below is the remaining work to bring it onto `QuantumAdder`, not a duplicate.

| # | PR | Owner | Depends on |
|---|----|-------|------------|
| 1 | Add `QuantumAdder`, `AdderCapabilities`, `_validate_and_normalize_inputs`, and the capability-classification helpers. No built-in adder behavior changes yet; test with dummy adders. | Purva | QubitArray RFC |
| 2 | Refactor `ammend_inpl_adder` into `amend`: fix the spelling and argument order, remove dead code, make it mode-agnostic, and wire `QuantumAdder.amend()`. | Purva | 1 |
| 3 | Refactor `inpl_adder_test` into a mode-agnostic verification suite and wire `QuantumAdder.verify()`. | Purva | 1, 2 |
| 4 | Wrap `cuccaro_adder` as a `QuantumAdder`, declare its capabilities, and move input validation out of the raw adder. | Purva | 1 |
| 5 | Wrap `gidney_adder` as a `QuantumAdder`, declare its capabilities, preserve the classical path, and move input validation out of the raw adder. | Purva | 1 |
| 6 | Wrap `gidney_cq_venting_adder` as a `QuantumAdder` with CQ-only, dynamic-only, and `min_size` metadata, and move input validation out of the raw adder. | Purva | 1 |
| 7 | Refactor [`fourier_adder`](https://github.com/eclipse-qrisp/Qrisp/pull/960) to the general signature: consolidate the static and dynamic versions, make it mode-agnostic, and bring its inputs in line with Cuccaro/Gidney. | Purva | 1, 2 |
| 8 | Follow-up to [#960](https://github.com/eclipse-qrisp/Qrisp/pull/960): wrap Fourier as a `QuantumAdder`, declare its capabilities, move input validation out of the raw adder, and settle the `perform_QFT` handling ([unresolved question 1](#unresolved-questions)). | Purva | 1, 3, 7 |
| 9 | Refactor `inpl_add` to accept a `QuantumAdder`, validate calls via `capabilities.supports(...)`, and choose a default ([unresolved question 3](#unresolved-questions)). | Purva | 1, 3, 4, 5, 6, 8 |
| 10 | Propagate the `adder`/`inpl_adder` parameter through multiplication, Montgomery reduction, and Shor. | Purva | 9 |
| 11 | Propagate the `adder` parameter through comparisons and shared arithmetic utilities. | Purva | 9 |
| 12 | Remove the deprecated `qcla` adder and its helpers, then clean up the tests, public imports, and docs that still mention it. Deprecation was [#1028](https://github.com/eclipse-qrisp/Qrisp/pull/1028); removal is tracked in [#1029](https://github.com/eclipse-qrisp/Qrisp/issues/1029). | Purva | 9, 10, 11 |
| 13 | Refactor [`remaud_adder`](https://github.com/eclipse-qrisp/Qrisp/pull/1001) to the general signature: `c_in`/`c_out`/`ctrl`, `@custom_control`, mode-agnostic, and unequal register sizes. | Diego | 1, 2 |
| 14 | Refactor the [Thapliyal procedure](https://github.com/eclipse-qrisp/Qrisp/pull/714) into a public `thapliyal_adder` with the general signature, carry/control support, and both modes. | Bruno | 1, 2 |
| 15 | Follow-up to [#1001](https://github.com/eclipse-qrisp/Qrisp/pull/1001): wrap Remaud as a `QuantumAdder`, declare its capabilities, and add classical-quantum support (native or via `amend`) with tests. | Purva | 1, 3, 13 |
| 16 | Follow-up to [#714](https://github.com/eclipse-qrisp/Qrisp/pull/714): wrap Thapliyal as a `QuantumAdder`, declare its capabilities, and add the semi-classical classical-quantum path with tests. | Purva | 1, 3, 14 |
| 17 | Update docs, changelog, and migration guide for `QuantumAdder`, `amend`, `verify`, and the new `inpl_add` behavior. | Purva | all |

Notes:

- PRs 13 and 14 can run in parallel with 2–12 once the core interface (PR 1) exists.
- PRs 15 and 16 follow the corresponding refactor (13 and 14, respectively).
- PR 9 can land before the Remaud and Thapliyal wrappers by choosing its default from the adders already wrapped; PRs 15 and 16 then extend the available set.
- PRs 10 and 11 may be split further by subsystem if review becomes unwieldy; this does not change the public interface.
- The Takahashi and DKRS adders from [Additional adders](#additional-adders) are follow-up/community contributions, not part of this RFC's required PR set.