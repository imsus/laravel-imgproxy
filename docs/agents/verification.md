# Verification

How the engineering skills verify this repo beyond example tests. The `verifying` skill reads this file; with **None** below, every skill stays on plain `tdd`.

Re-run `/setup-matt-pocock-skills` when the project's shape changes: a new queue, worker, state machine, or rule that money or permissions depend on.

## Decision

**None**. The package builds deterministic URL strings from a source and processing options: no queues, workers, concurrent writers or state machines. Signing and source encoding are pinned by golden-vector tests (`tests/Unit/UrlSignerTest.php`, `tests/Unit/BuilderTest.php`), and `tests/ArchTest.php` already holds the Pest architecture rules.
