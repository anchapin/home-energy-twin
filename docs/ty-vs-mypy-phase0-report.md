# Phase 0 report — ty side-by-side vs mypy `----strict` (issue #32)

**Scope of this document:** report only. No tooling change, no CI change, no pyproject change, no
code fix is proposed or made here. `mypy --strict` remains the type gate.

**Compared file scope:** the exact set mypy checks today — `[tool.mypy] files = ["home_energy_twin"]`
(`pyproject.toml`), i.e. the 22 modules under `home_energy_twin/`:

```
$ find home_energy_twin -name '*.py' | wc -l
22
```

---

## 0. Environment and versions (item 1 prerequisite)

Environment used (exactly the one named in the brief; `uv`/`uvx` are absent on this VM, PyPI is
reachable through the egress proxy configured in `/etc/environment`):

```
$ python3 -m venv /tmp/ty32-venv && /tmp/ty32-venv/bin/pip install -q ty mypy pydantic
$ cd /home/hatch/workspace/fixtrees/home-energy-twin-worker-32 \
    && /tmp/ty32-venv/bin/pip install -q -e .          # editable; touches no committed file
$ git status --porcelain                                # after the editable install
?? docs/ty-vs-mypy-phase0-report.md
```

(the only entry is the report file itself — the editable install produced no tracked change; the
generated `home_energy_twin.egg-info/` is matched by `.gitignore`'s `*.egg-info/`.)

Versions:

```
$ /tmp/ty32-venv/bin/ty --version
ty 1.4.0

$ /tmp/ty32-venv/bin/python -m mypy --version
mypy 2.4.1 (compiled: yes)

$ /tmp/ty32-venv/bin/python -c "import pydantic; print(pydantic.VERSION)"
2.14.4
```

Note: the brief mentions “ty 1.0”; the PyPI wheel that installs today is **ty 1.4.0**, and the
installable mypy is **2.4.1** (the repo only pins `mypy>=1.10` in `[project.optional-dependencies]`).
Both are reported as measured — no attempt was made to pin older versions.

---

## 1. The three diagnostic buckets (item 3)

### 1.1 The two runs

mypy (reads `pyproject.toml`'s `[tool.mypy]`: `strict = true`, `plugins = ["pydantic.mypy"]`,
`files = ["home_energy_twin"]`, plus `[tool.pydantic-mypy] init_typed = true`,
`warn_required_dynamic_aliases = true`):

```
$ cd /home/hatch/workspace/fixtrees/home-energy-twin-worker-32
$ /tmp/ty32-venv/bin/python -m mypy
Success: no issues found in 22 source files
```

ty (same file scope, same Python environment so `pydantic` resolves):

```
$ /tmp/ty32-venv/bin/ty check home_energy_twin --output-format concise --python /tmp/ty32-venv/bin/python
home_energy_twin/golden/forward.py:143:23: error[invalid-argument-type] Argument is incorrect: Expected `Literal["electricity", "natural_gas", "oil", "propane", "district"]`, found `str`
home_energy_twin/golden/forward.py:190:17: error[invalid-argument-type] Argument is incorrect: Expected `Literal["electricity", "natural_gas", "oil", "propane", "district"]`, found `str`
Found 2 diagnostics
```

(The `--python` flag is required because the project has no `.venv/`; without it ty reports 7
`error[import-not-found] Cannot resolve imported module 'pydantic'` — an environment artefact, not a
type error.)

### 1.2 Bucket counts

| Bucket | Count | Items |
|---|---|---|
| Found by **both** checkers | **0** | — |
| **mypy only** | **0** | — |
| **ty only** | **2** | `golden/forward.py:143`, `golden/forward.py:190` (both `error[invalid-argument-type]`) |

Bucket derivation (one diagnostic per line from each checker, reduced with `sort`/`uniq`):

```
$ /tmp/ty32-venv/bin/python -m mypy --no-pretty --no-color-output 2>&1 | grep -c ' error: '
0
$ /tmp/ty32-venv/bin/ty check home_energy_twin --output-format concise --python /tmp/ty32-venv/bin/python 2>&1 | grep -c ' error\['
2
```

**mypy-only bucket is empty — there is nothing for mypy to find that ty misses on this scope.**

### 1.3 ty-only diagnostics at maximum strictness

The two diagnostics above are ty's *default* rule levels. Promoting every rule to error
(`--error all`) adds two more ty-only findings that mypy `--strict` does not have a rule for:

```
$ /tmp/ty32-venv/bin/ty check home_energy_twin --output-format concise --python /tmp/ty32-venv/bin/python --error all
home_energy_twin/golden/forward.py:143:23: error[invalid-argument-type] Argument is incorrect: Expected `Literal["electricity", "natural_gas", "oil", "propane", "district"]`, found `str`
home_energy_twin/golden/forward.py:190:17: error[invalid-argument-type] Argument is incorrect: Expected `Literal["electricity", "natural_gas", "oil", "propane", "district"]`, found `str`
home_energy_twin/ingest.py:528:12: error[truthiness-test-of-none-union] Boolean test on `str | None` does not distinguish `None` from other falsy values: `None` and the empty string are both falsy
home_energy_twin/intervals.py:55:9: error[missing-override-decorator] Method `__repr__` overrides `object.__repr__` but is not decorated with `@override`
Found 4 diagnostics
```

These two extra rules are *warn*-level by default in ty and have **no mypy `--strict` counterpart**
(mypy has no “truthiness of `None`-union” or “missing `@override`” error). They are therefore
**not** mypy-only items; they are ty-only extras, listed here for completeness.

---

## 2. Classification of every mypy-only diagnostic (item 3)

**The mypy-only bucket contains 0 items, so there is nothing to classify.** The classification
table required by the issue is therefore empty by construction:

| # | mypy-only diagnostic | Classification | Reason |
|---|---|---|---|
| — | *(none)* | — | mypy `--strict` reports `Success: no issues found in 22 source files` |

For completeness, the two **ty-only** diagnostics are classified here as well, because they are the
only substantive difference between the two runs on this scope:

| # | ty-only diagnostic | Classification | Reason |
|---|---|---|---|
| 1 | `home_energy_twin/golden/forward.py:143:23 error[invalid-argument-type] Expected Literal["electricity", ...], found str` | **Benign for the comparison — mypy-specific suppression syntax.** The source line already carries `# type: ignore[arg-type]`, which mypy honours and **ty does not**. The *underlying* type error is real and is seen by mypy too (it is suppressed there); it is not a defect ty discovered. |
| 2 | `home_energy_twin/golden/forward.py:190:17 error[invalid-argument-type] Expected Literal["electricity", ...], found str` | **Benign for the comparison — same mypy-specific suppression syntax** (`fuel=fuel,  # type: ignore[arg-type]`). Same reasoning. |

Proof that this is a suppression-syntax mismatch and not a typing gap — ty honours the *bare*
`# type: ignore` and its own `# ty: ignore[rule]`, but not mypy’s bracketed error codes:

```
$ cat /tmp/ty32-probe/probe_ignore.py     # 4 calls, one suppression form each
    takes(s)  # type: ignore[arg-type]          # line 8
    takes(s)  # type: ignore                    # line 9
    takes(s)  # ty: ignore[invalid-argument-type]  # line 12
    takes(s)  # type: ignore[assignment]        # line 13

$ /tmp/ty32-venv/bin/ty check probe_ignore.py --output-format concise --python /tmp/ty32-venv/bin/python
probe_ignore.py:10:7: error[invalid-argument-type] Argument to function `takes` is incorrect: Expected `Literal["a"]`, found `Literal["b"]`
probe_ignore.py:13:7: error[invalid-argument-type] Argument to function `takes` is incorrect: Expected `Literal["a"]`, found `Literal["b"]`
Found 2 diagnostics
```

(line 8 — mypy-style code — and line 13 are reported; line 9 and line 12 are suppressed.)

The repo contains three `# type: ignore[arg-type]` comments
(`golden/forward.py:143`, `golden/forward.py:190`, `hpxml_calibration_adapter.py:457`); ty flags the
first two only. Under a ty gate those lines would have to be rewritten to `# ty: ignore[...]` or
`# type: ignore` — a code change that is **out of scope for Phase 0** and is not made here.

### 2.1 Strict guarantees mypy `--strict` provides that ty 1.4.0 does not

This is the part of the gate that decides the verdict, so it was measured rather than asserted.
`mypy --strict` flags seven classes of thing on a synthetic probe; ty flags **none** of them:

```
$ cat /tmp/ty32-probe/probe_strict.py
from typing import Any
def untyped_def(x): ...            # no annotations at all
def missing_return_annotation(x: int): ...
def returns_any(x: int) -> Any: ...
def bare_generic(x: list): ...
def calls_untyped(y: int) -> int: return untyped_def(y) + 1
def returns_any_propagated() -> int: return returns_any(1)

$ /tmp/ty32-venv/bin/python -m mypy --config-file /tmp/ty32-probe/mypy.ini probe_strict.py
probe_strict.py:4: error: Function is missing a type annotation  [no-untyped-def]
probe_strict.py:8: error: Function is missing a return type annotation  [no-untyped-def]
probe_strict.py:16: error: Function is missing a return type annotation  [no-untyped-def]
probe_strict.py:16: error: Missing type arguments for generic type "list"  [type-arg]
probe_strict.py:21: error: Returning Any from function declared to return "int"  [no-any-return]
probe_strict.py:21: error: Call to untyped function "untyped_def" in typed context  [no-untyped-call]
probe_strict.py:25: error: Returning Any from function declared to return "int"  [no-any-return]

$ /tmp/ty32-venv/bin/ty check probe_strict.py --output-format concise --python /tmp/ty32-venv/bin/python
All checks passed!
```

ty 1.4.0 ships 163 rules; **none of them covers “missing annotation”, “untyped call”, “returning
Any”, or “implicit Optional”** (the closest is `missing-type-argument`, which did not fire on the
bare `list` annotation in the probe, and `call-to-function-with-unknown-signature`, which is not
raised for a plain untyped function). There is no `ty --strict` equivalent: the strictness of
mypy `--strict` is a *configuration* (`disallow_untyped_defs`, `disallow_any_generics`,
`warn_return_any`, `no_implicit_optional`, …), while ty’s rule set has no counterpart for the
annotation-completeness family.

Consequence for this repo: today every function under `home_energy_twin/` is annotated, so those
guarantees are *vacuously* satisfied — but they are exactly the guarantees that keep the tree
annotated as it grows. Replacing mypy with ty would drop them silently.

---

## 3. Timings and peak memory (item 4)

Measured with a `subprocess` + `resource.getrusage(RUSAGE_CHILDREN)` wrapper
(`/tmp/ty32-probe/measure.py`), `cwd` = the worktree, so wall time and peak RSS come from the same
run. Cold = the checker's cache removed beforehand (`.mypy_cache/` deleted for mypy); warm = second
consecutive run with the cache populated.

| Checker | Run | Command | Wall clock | Peak RSS (maxrss) | Result |
|---|---|---|---|---|---|
| mypy 2.4.1 | **cold** (no cache) | `/tmp/ty32-venv/bin/python -m mypy` | **3.310 s** | **147.0 MiB** | `Success: no issues found in 22 source files` |
| mypy 2.4.1 | **warm** | `/tmp/ty32-venv/bin/python -m mypy` | **0.251 s** | **55.5 MiB** | `Success: no issues found in 22 source files` |
| ty 1.4.0 | **cold** | `/tmp/ty32-venv/bin/ty check home_energy_twin --output-format concise --python /tmp/ty32-venv/bin/python` | **0.285 s** | **63.7 MiB** | `Found 2 diagnostics` |
| ty 1.4.0 | **warm** | same command | **0.252 s** | **63.7 MiB** | `Found 2 diagnostics` |

Raw measurement transcript:

```
[mypy COLD] wall=3.310s exit=0 maxrss=147.0 MiB
   last: Success: no issues found in 22 source files
[mypy WARM] wall=0.251s exit=0 maxrss=55.5 MiB
   last: Success: no issues found in 22 source files
[ty COLD] wall=0.285s exit=1 maxrss=63.7 MiB
   last: Found 2 diagnostics
[ty WARM] wall=0.252s exit=1 maxrss=63.7 MiB
   last: Found 2 diagnostics
```

Notes:

* ty 1.4.0 created **no** cache directory in the worktree (no `.ty_cache/`), so its cold and warm
  numbers are essentially identical — the ~13× cold/warm gap mypy shows is entirely mypy’s
  incremental cache.
* Peak memory was cheap to measure (`/usr/bin/time` is not installed on this VM, so
  `resource.getrusage(RUSAGE_CHILDREN).ru_maxrss` was used instead); it is reported for the
  checker processes.
* Single run per configuration; no averaging. The numbers are indicative, not a benchmark.

---

## 4. Pydantic-specific behaviour (item 5)

### 4.1 What the repo actually relies on today

```
$ grep -rn "alias" home_energy_twin/ | grep -v "Primitive aliases"
(no output)
```

* **No field aliases anywhere** in `home_energy_twin/` — no `alias=`, `validation_alias=`,
  `serialization_alias=`, no `alias_generator`, no `model_config` block.
* **No `model_config`** at all, so `validate_by_name` / `populate_by_name` / `extra` /
  `validate_assignment` are all at pydantic defaults.
* Therefore the two plugin options this repo enables are, **on the current tree, vacuous**:
  * `init_typed = true` — affects only aliased fields; no aliases ⇒ no effect.
  * `warn_required_dynamic_aliases = true` — fires only for *computed* (non-literal) aliases; no
    aliases ⇒ no effect.
* Pydantic models are used in 6 modules: `types.py`, `ingest.py`, `onboarding.py`,
  `changepoint/metrics.py`, `changepoint/report.py`, `golden/types.py`.

### 4.2 Model field inference

Both checkers infer field types from pydantic v2 model definitions, and both catch a wrong
default type (probe in `/tmp/ty32-probe/probe_constraints.py`):

```
$ cat /tmp/ty32-probe/probe_constraints.py
class Bad(BaseModel):
    name: str = Field(gt=0)
    count: int = Field(default="not-an-int")
    ratio: float = Field(default=0.0, ge=0.0, le=1.0)

$ /tmp/ty32-venv/bin/python -m mypy --config-file /tmp/ty32-probe/mypy.ini probe_constraints.py
probe_constraints.py:6: error: Incompatible types in assignment (expression has type "str", variable has type "int")  [assignment]

$ /tmp/ty32-venv/bin/ty check probe_constraints.py --output-format concise --python /tmp/ty32-venv/bin/python
probe_constraints.py:6:18: error[invalid-assignment] Object of type `dataclasses.Field[Literal["not-an-int"]]` is not assignable to `int`
```

Both also catch a wrong *read* of a model attribute (`float` assigned to `int`):

```
$ /tmp/ty32-venv/bin/python -m mypy --config-file /tmp/ty32-probe/mypy.ini probe_pydantic.py
probe_pydantic.py:25: error: Incompatible types in assignment (expression has type "float", variable has type "int")  [assignment]

$ /tmp/ty32-venv/bin/ty check probe_pydantic.py --output-format concise --python /tmp/ty32-venv/bin/python
probe_pydantic.py:25:16: error[invalid-assignment] Object of type `float` is not assignable to `int`
```

Neither checker validates *constraint* applicability (`Field(gt=0)` on a `str` field is not
reported by mypy’s plugin, and ty does not report it either) — so **no loss** there.

### 4.3 `init_typed` and alias-aware constructor signatures

ty has built-in pydantic support and, like the plugin with `init_typed = true`, treats a field
alias as the constructor keyword:

```
$ cat /tmp/ty32-probe/probe_pydantic.py   # class Reading(BaseModel): name: str = Field(alias="Name")
$ /tmp/ty32-venv/bin/python -m mypy --config-file /tmp/ty32-probe/mypy.ini probe_pydantic.py
probe_pydantic.py:17: error: Missing named argument "Name" for "Reading"  [call-arg]
probe_pydantic.py:21: error: Missing named argument "Name" for "Reading"  [call-arg]

$ /tmp/ty32-venv/bin/ty check probe_pydantic.py --output-format concise --python /tmp/ty32-venv/bin/python
probe_pydantic.py:17:12: error[missing-argument] No argument provided for required parameter `Name`
probe_pydantic.py:21:12: error[missing-argument] No argument provided for required parameter `Name`
```

⇒ **ty’s built-in pydantic support matches the plugin’s `init_typed = true` alias semantics** on
this probe. (ty is stricter in one respect: it *also* rejects the field name `name=` where the
alias `Name` is expected; mypy reports the missing `Name` but tolerates the extra `name=`.)

### 4.4 `warn_required_dynamic_aliases` — no ty equivalent

This plugin check fires for *computed* aliases (an alias that is not a string literal) and has no
counterpart in ty, which has no plugin mechanism:

```
$ cat /tmp/ty32-probe/probe_dynamic_alias.py
ALIAS = "Name"
class Reading(BaseModel):
    name: str = Field(alias=ALIAS)

$ /tmp/ty32-venv/bin/python -m mypy --config-file /tmp/ty32-probe/mypy.ini probe_dynamic_alias.py
probe_dynamic_alias.py:7: error: Required dynamic aliases disallowed  [pydantic-alias]

$ /tmp/ty32-venv/bin/ty check probe_dynamic_alias.py --output-format concise --python /tmp/ty32-venv/bin/python
All checks passed!
```

⇒ **The pydantic mypy plugin’s `warn_required_dynamic_aliases` guarantee has no ty equivalent.**
It is inert on the current tree (no aliases), so nothing is lost *today*, but it is a capability
ty simply does not have — and a future aliased model would be checked differently under each tool.

### 4.5 Summary of pydantic coverage

| Plugin / pydantic capability | mypy (plugin) | ty (built-in) | Gap |
|---|---|---|---|
| Field type inference from model definition | yes | yes | none observed |
| Constructor (`__init__`) signature, field-name based | yes (`init_typed=true`) | yes | none observed |
| Constructor signature, **alias** based | yes (`init_typed=true`) | yes (alias is the required keyword) | none observed |
| Wrong default type for a field | yes | yes | none observed |
| `Field(...)` constraint applicability (`gt` on `str`) | no | no | none (neither checks) |
| **Computed/dynamic alias rejection** (`warn_required_dynamic_aliases`) | **yes** (`pydantic-alias` error) | **no** | **ty drops it** |
| `model_config` validation (`extra`, `validate_assignment`, `populate_by_name`) | yes (plugin) | not verified equivalent — no `model_config` in this repo | untested gap (no `model_config` in tree) |

---

## 5. Verdict — Go / No-go against the issue #32 gate

Gate as stated in the brief:

> Go only if mypy-only diagnostics are zero or every one is classified benign with a reason;
> No-go if ty drops any strict guarantee this repo relies on or pydantic plugin coverage has no
> ty equivalent; mypy stays the gate either way until a separate approved change.

**Verdict: No-go** for adopting ty as the type-checker gate (as a *replacement* for mypy `--strict`).

Rationale, mapped to the gate:

1. *mypy-only diagnostics* → **0**, so the "Go" precondition on diagnostics is met (this alone
   would read as “Go”).
2. *“ty drops any strict guarantee this repo relies on”* → **fires**. `AGENTS.md` requires
   `mypy --strict` to pass; the strict guarantees at risk are the annotation-completeness family
   (`no-untyped-def`, `no-untyped-call`, `no-any-return`, `disallow_any_generics`,
   `no_implicit_optional`). Measured in §2.1: mypy flags 7 such issues on a probe where ty 1.4.0
   reports **“All checks passed!”**, and ty’s 163-rule set contains no equivalent rule and there is
   no `ty --strict` mode. Today the tree is fully annotated, so the *current* code is unaffected —
   but the guarantee that keeps it that way would be gone.
3. *“pydantic plugin coverage has no ty equivalent”* → **fires** for
   `warn_required_dynamic_aliases` (§4.4: mypy emits `pydantic-alias` “Required dynamic aliases
   disallowed”, ty reports “All checks passed!”).

Consequences / recommendation:

* **mypy `--strict` stays the gate.** No pyproject, CI or workflow change is proposed by this
  report, and none has been made (see `git status` below).
* ty 1.4.0 is *not* a drop-in for mypy `--strict` in this repo today, for three concrete reasons
  beyond the verdict itself: (a) it loses the strictness family; (b) it cannot express the pydantic
  plugin’s dynamic-alias check; (c) it does not honour mypy’s `# type: ignore[<code>]` comments, so
  the three existing `type: ignore[arg-type]` suppressions in `golden/forward.py` (×2) and
  `hpxml_calibration_adapter.py` would need rewriting in a separate, explicitly approved change.
* If the owner wants more signal later, the *non-blocking* option (not taken here, and not part of
  the issue’s Phase 0 scope) is to run ty alongside mypy as an advisory check with the two known
  suppression artefacts baselined — mypy remains the blocking gate.

### Evidence summary (proof items)

| Proof item | Value |
|---|---|
| Report file path | `docs/ty-vs-mypy-phase0-report.md` (new, this file) |
| ty version | `ty 1.4.0` |
| mypy version | `mypy 2.4.1 (compiled: yes)` |
| Bucket counts | both = **0**, mypy-only = **0**, ty-only = **2** (+2 more at `--error all`) |
| Timings table | §3 — mypy cold 3.310 s / warm 0.251 s; ty cold 0.285 s / warm 0.252 s; peak RSS 147.0 / 55.5 / 63.7 / 63.7 MiB |
| Verdict | **No-go** (mypy `--strict` remains the gate) |
| Test suite | `277 passed, 1 skipped in 30.03s` (see below) |

Repo test suite (run with the scratch venv's interpreter, which has pytest + hypothesis + pydantic
installed; system `python3` also has pytest but not the project deps):

```
$ /tmp/ty32-venv/bin/python -m pytest tests/ -q
........................................................................ [ 25%]
........................................................................ [ 51%]
........................................................................ [ 77%]
............s.................................................           [100%]
277 passed, 1 skipped in 30.03s
```

(The summary line above is reproduced from the same run with `-o addopts=""`, because `pyproject.toml`
already sets `addopts = "-q"` and the extra `-q` suppresses the summary. Exit status 0; this
change is documentation-only, so no test can regress because of it.)

Final tree state — exactly one new file, no other change:

```
$ git status --porcelain
?? docs/ty-vs-mypy-phase0-report.md
```
