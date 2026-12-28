# Testing and Verification

## Tests and assertions

```blood
test "greets" { assert greet("blood") == "hello, blood" }
test "rt" (seed: u64) { provide { std.sys.MemFs } { assert round_trip()? == "hi" } }
```

- `test "name" { ... }` in `*_tests.blood` (batch `"tests"`); a root with `provide { ... }`
  and `?`. `(seed: u64)` seeds it (default 0..7); optional `mut t: std.Tape` takes the tape.
- `assert <bool>`: one check; `a == b` can show both. Tests and
  `needs { std.test.Asserts }` bodies use `RecordAsserts`; elsewhere it traps.
- Helpers (`needs { std.test.Asserts }`): `std.test.assert_eq(label, got, want)`, `fail_msg(label)`.
- `dbg(expr)` prints to stderr (not on WebAssembly) and returns the value. In a package others use,
  take `std.Log` instead (`dbg_in_external`).

## Test layers

- `std.r#test.TempDir` (linear disk): `new()`, `with_prefix(p)`, `new_in(base, p)` need
  `Fs` (first two also `Env`), fail `IoError`; `t.path()`, `t.join(rel)`,
  `close(move t)`, `keep(move t) -> str`.
- `provide { std.sys.MemFs }` keeps `std.sys.Fs` in memory; an owned
  `std.r#test.MemFs.new()` has `write`, `read_text`, `list`, `remove_tree`.
- Fresh state per `provide`: `std.sys.Clock.Test`, `Env.Test`, `Stdio.Capture`, steered through
  `Clock.TestControl`, `Env.TestControl`, `Stdio.CaptureControl`. Stateless: `Clock.Fixed`,
  `Stdio.{Null,BrokenPipe,Full}`, `Random.Fixed`, `Fs.Empty`.

## `blood test` flags

| Flag | Effect |
|---|---|
| `TARGET...` | Non-test file runs sibling `*_tests.blood` + 1-hop callers; `--all-reaching` widens. |
| `-k TEXT`, `--list` | Name filter; list only. |
| `--seeds START:COUNT`, `--seed S` | Sweep (`--seeds COUNT` = `0:COUNT`); refuses named plain tests; not with `--fuzz`/`--replay`. |
| `--fuzz N\|Ns` | VM candidate (N) or timed (Ns) search. |
| `--replay TOKEN` | Replays a `bt1_` token on an engine the test supports. |
| `--engine vm\|native` | Tape and fiber tests need `vm`. Add `--dev` (-O0, default), `--release` (-O3), or `--guard` (rejects `--fuzz`). |
| `--trace TEST\|TOKEN` | One VM case (seeded TEST: `--seed S`): verdict, frames, last 256 events. |
| `--show-output`, `--slowest N`, `--last`, `--failed`, `--update` | Output; N slowest; saved report; rerun failures; `--update` may alter sources. |

No matching test exits `2`. Replay a flaky test by its `bt1_` token.

## Native coverage and mutation testing

```sh
blood test --coverage
blood test src/example_tests.blood --mutate --mutation-limit 50 --coverage-dir results
```

Both commands run fresh native development tests. Test targets, name filters, tags and
`--timeout` apply. Keep VM-only tests, replay, explicit seed campaigns, sanitizers, release
builds and snapshot updates separate. The default destination is `coverage/`.

Open `index.html` for the source view. Use `coverage.json` or `lcov.info` in CI. The denominator
covers executable source lines and branch arms in workspace code linked into the selected
test binaries. It excludes test files, external packages and functions absent from those binaries.
Counters record entry into a source line within each lowered basic block. Branches include
conditional arms, switch cases and defaults, including decisions introduced by lowering.
A line can be hit while an arm on that line remains untested.

`--mutate` first collects coverage and requires a complete passing baseline. It then inverts
one conditional branch at a time in the native executable and reruns the tests that reached it.
Switches contribute coverage only. No source files change. Use isolated fixtures because
a mutated test can repeat or change external effects. Each replay uses the test timeout.
`--mutation-limit N` limits distinct covered mutants, with remaining candidates marked skipped.
Without a limit all covered conditional branches are eligible.

`mutations.html` and `mutations.json` distinguish killed, survived, uncovered, skipped, timeout,
crash and error results. The score is killed divided by killed plus survived plus uncovered.
Inspect incomplete outcomes and the limit before comparing scores. A survivor can also be
equivalent for the tested inputs. The baseline test verdict is preserved. A configured
minimum can also fail the run.

## Project thresholds

Place `blood.test.json` in the checkout root to measure and enforce minimum percentages
on a plain `blood test` or a full native development run. For example,

```json
{"min_lines":91,"min_branches":91,"min_mutation":91,"mutation_timeout_ms":2000}
```

An omitted or zero minimum disables that gate. Use at least one positive integer minimum
up to 100. A mutation minimum automatically requests the complete mutation sweep, including
when `--coverage` is explicit. The optional timeout caps each mutant replay in milliseconds
without extending the test timeout. Missing measurements, unreadable or malformed configuration,
and scores below the minimum fail the run. Crash and timeout counts remain visible separately.

Targets, filters, limited mutation runs, listing, replays, VM, release and sanitizer modes
do not apply thresholds by default. Use `--enforce-coverage` to check a targeted native run
against the project requirements, or `--no-coverage` to run the ordinary suite without gates.

## `pkg/verify`

```blood
test "zigzag" {
    verify.property(seed: 494, trials: 200) { mut t =>
        let bits = t.draw<u64>()
        zigzag_decode(zigzag_encode(bits)) == bits
    }
}
```

- `verify.property(seed:, trials:) { mut t => ... }` / `verify.check` run tape properties
  (shrinking, `replay:`, `regress:`); `verify.compare` shrinks differential failures.
  `t.draw<T>()`, `pick(n)`, `uint_span(lo, hi)`, `vec(max, elem)`.
- `Model<S, A>`: `init`, `actions`, `step` (`Option<S>`), `check`. Bind once:
  `let sp = verify.spec<M, S, A>(model)`; drivers `explore`/`try_explore`,
  `liveness`/`try_liveness`, `conform`/`try_conform` (`Sut<S, A>`),
  `linearizable`/`try_linearizable`. `verify.simulate`/`simulate_with` need no model.
- The model drivers assert `.Proved` (`linearizable` with `replay` also takes `.Sampled`); `property`,
  `compare` and `sp.campaign` take either. `try_*`, `simulate` and `verify.campaign` assert nothing:
  call `proof.assert_ok()` or `explored.verdict.assert_proved()`. No valid trial is `.Unknown`. Mutation:
  `verify.breaks(mutant, proof, op: .Some(...), kind: .Some(...)).assert_caught()`,
  `verify.assert_all_break(checks)`.
- `Proof<A>`: `.Proved`, `.Bounded`, `.Sampled`, `.Violated`, `.Unknown`. Replay via
  `replay:`/`regress:`, `LinearOptions.replay`, `verify.replay_simulate`; CLI `--replay`
  needs an exact test root taking `(seed: u64)`.

See also: `blood guide std`, `blood map --sig 'verify.*'`.
