# ResourceCloseReceipt

[配布ZIPをダウンロード](./ResourceCloseReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline receipt-driven compatibility planner for **synthetic Java 21 try-with-resources** refactors. If an explicit declaration changes from resource A to a nullable B, a normal result may stay the same while closing disappears. If an initializer fails, later declarations and the body are skipped, but prior resources still close. A failure in close may replace a return value, remain suppressed under a primary failure, or change the primary failure in the exceptional self-suppression case.

This tool records those differences and searches only the source choices you authorize. It is not a Java parser, general exception analyzer, resource leak detector, or guarantee about application correctness.

Japanese: README.ja.md（配布ZIP内: README.ja.md）. Tests and primary-source evidence: VALIDATION.md（配布ZIP内: VALIDATION.md）. MIT: [LICENSE](LICENSE).

## Run offline

Python 3.10+ standard library and OpenJDK **21.0.13.1** with source-file mode; the verified environment is Linux, Python 3.12.16. POSIX pipe selection is used; Windows and other JVM builds are not certified. No downloads, package installs, accounts, application-level concurrency, network, shell evaluation, external resource access, or application source are needed. A fresh JVM performs only synthetic in-memory AutoCloseable operations. Existing output directories/files are not overwritten.

    python3 resource_close.py plan examples/01-null-vs-close.json --out receipt.json --export result
    python3 resource_close.py check examples/01-null-vs-close.json receipt.json
    python3 result/replay.py result/recipe.json --out-dir result-again

The first example has old A (open) and candidate B (null). Both body invocations return 7, but B does not close. The hard observation preserves the exact close list, so the minimum authorized change restores A. The final evidence file is canonical ASCII JSON bytes, not application output. The exported Python runner and actual Java source are identical to the packaged ones, and independent of the planner. Output `Main.final` contains the final prefix's return value, thrown exception tree and ordered events; `Main.evidence.json` contains all final projections. `trace.json` retains all prefixes. See `walkthrough/` for a completed example, `examples/index.json` for the scenario list.

## Contract

    {
      "version": 1,
      "steps": [
        {"old":{"op":"resource","arg":"A"},
         "choices":[{"op":"resource","arg":"B"},{"op":"resource","arg":"A"}]}
      ],
      "fixtures": {
        "Main": {
          "resources":{"A":"open","B":"null","C":"close_fail","D":"init_fail"},
          "body":"seven","shared_suppression":true,
          "probes":["636c6f7365"]
        }
      },
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"closed","target":"old"}]
    }

- 1–4 declaration sites, each with fixed operation `resource` and a source A/B/C/D; each distinct choice list begins with the candidate. The old choice need not be permitted. Repeated source names initialize distinct resource objects and distinct ordinary exceptions per declaration. Same resource instance aliasing is **excluded**.
- 1–6 named fixtures. Each defines all four source modes. `open` acquires a normal AutoCloseable, `null` initializes null, `init_fail` / `init_quiet` / `init_shared` throws before acquisition, `close_fail` / `close_quiet` / `close_shared` acquires a resource that throws when closed. Quiet exceptions have suppression disabled; all shared modes throw the *same* synthetic Throwable object within one run, with suppression toggled by `shared_suppression`.
- Body: `zero` / `seven` return 0/7; `body_fail` / `body_quiet` / `body_shared` throw. A close failure can prevent a body result from reaching the caller. Separate ordinary exceptions originate at fixed declaration positions; the body label is `body:-1:body`. No resources are real files, services or processes.
- A stage is a **fresh complete execution of the declaration prefix**, not an intermediate paused state or a chronological snapshot. Stage 0 executes body with no declarations; stage N uses the first N declarations. A fresh shared Throwable is created per prefix.
- Views: 1–60, unique IDs, exact fixture and stage. `target:old` preserves an old projection; `candidate` preserves a candidate projection; `soft` may change. At least one hard view.
- Projections: `state` (full row), `outcome` (returned/thrown), `return_value`, `error`, `primary_class`, `primary_label`, `suppressed`, `suppressed_count` (top-level only), `events`, `attempted`, `acquired`, `closed`, `body_entered`, `body_returned`, `close_count`, `output_hex`, `size`, `counts`, `count`, `status`, `diagnostic`. `count` requires a `probe` listed in the fixture (1–8 lowercase hex bytes; 0–16 distinct probes). Occurrence count is non-overlapping on canonical evidence bytes.
- Error tree is `[class, synthetic label, cause-or-null, suppressed-list]`. Labels distinguish fresh ordinary failures (kind, site, source), shared failure ("shared") and actual IllegalArgumentException from self-suppression ("self"). Repeated shared branches can represent the same actual Throwable, and suppressed entries may repeat. No stack trace, arbitrary message, class hierarchy, cause graph cycles, or arbitrary Throwable implementation.
- Event tuple is `[kind, position, source, mode]`, with zero-based declaration positions and -1 for the body. Attempted/acquired/closed are ordered `[position, source]` pairs. Null attempt, failed init, skipped body and body return before failed close are preserved distinctly.

## Proof and limits

The production model is compared against real Java code using native try-with-resources syntax, not hand-written close calls. Every requested prefix is checked. The planner ranks candidates first by changed declaration count, then by count of changed declared observations relative to candidate (including soft), then lexicographically by choice indices. It evaluates the complete first feasible edit depth before claiming a minimum within the finite choices. Return codes: 0 = match/repair; 3 = HOLD (unsupported runtime, disagreement, cap or infeasibility); 2 = invalid input, receipt mismatch or I/O error. `check` recomputes the entire receipt. The cap counts candidate choice combinations (default 10000; actual maximum 256). No selected steps/export for HOLD. A certified synthetic throw is not a HOLD: it is an observed result. The program bounds JSON at 6 MB and does not accept arbitrary source code or resource names. If the native JVM fails or disagrees on any required prefix or candidate at the proof depth, HOLD even if another candidate appeared feasible.

This is a bounded synthetic contract tool. It does not infer which projections matter. It does not repair arbitrary Java files, compare compiler bytecode, simulate concurrency, manage external resources, emulate arbitrary catch/finally/control flow, analyze shared AutoCloseable instances, predict exceptions from user code, or promise equivalence outside the explicit finite contract. Use a trusted local JVM. The source can be reviewed and reproduced without a network.

## References

- [JLS SE21 §14.20.3, try-with-resources](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.3)
- [Java SE21 AutoCloseable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/AutoCloseable.html)
- [Java SE21 Throwable.addSuppressed / getSuppressed](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html)
- [Java SE21 source-file mode](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html#using-source-file-mode-to-launch-single-file-source-code-programs)

The JLS specifies declaration initialization and nested resource closure rules; Throwable documents suppression and self-suppression. ResourceCloseReceipt is an independent explicit-contract planner plus a reproducible native test, not a replacement for those APIs. ReleaseResourceReceipt handles versioned JAR data selection; FutureOutcomeReceipt handles already-completed CompletableFuture stage outcomes, not resource declaration lifetime.
