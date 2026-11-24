---
description: "Run the mergeone gate on a pull request and explain the verdict"
argument-hint: "<N> [owner/repo]"
---

Run the gate on pull request $1.

1. Repository: use `$2` if given; otherwise take `owner/repo` from `git remote get-url origin`.
2. Run `mergeone pr <owner/repo> $1 --policy .mergeone.yaml` (reads the PR from GitHub when `GITHUB_TOKEN` is set; otherwise it renders the local diff and says the context is partial). If `mergeone` is missing or there is no `.mergeone.yaml`, follow the `setup-mergeone` skill instead.
3. Explain the result in two sentences: the verdict (`pass`, `hold` or `block`) with its route, then the rule and reason behind it. Include the `head_sha` from the output.
4. On `hold` or `block`, run `mergeone explain <head_sha>` and add one sentence: the rule that matched and, if the output names one, the nearest rule that did not. It reads the stored decision and calls no model.

The gate never merges or closes the PR; say so if the user seems to expect it.
