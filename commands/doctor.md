---
description: "Check the mergeone setup in this repository end to end"
argument-hint: "[--offline] [--url <gateway url>]"
---

Check the setup with `mergeone doctor $ARGUMENTS`.

1. Before running it, tell the user that it makes one real call to the decision model on a fixed sample (a fraction of a cent, nothing from the repository is sent) and reads the repository's metadata from GitHub when a token is set. `--offline` skips every network check; use it if they prefer.
2. Run it. If `mergeone` is missing or there is no `.mergeone.yaml`, follow the `setup-mergeone` skill instead.
3. Report each `FAIL` and `warn` line as printed, with the hint under it, then say in one sentence whether the setup is ready. The output names keys and files, never their values; do not print a key, a token or the contents of `.mergeone/portal-token` yourself.

`mergeone doctor` needs v0.7 or later (`mergeone version`); on an older binary, say so and give the upgrade command (`brew upgrade haalp/tap/mergeone`).
