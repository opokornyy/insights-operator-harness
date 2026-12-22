---
name: add-release-branch
description: Cut a new release branch for the insights-operator test suite when master moves to a new OpenShift version (e.g. master becomes 5.2, so the old 5.1 gets its own branch and CI). Prepares the GitLab branch and .gitlab-ci.yml change, the ccx-infra-v2 build-factory version bump, and both openshift/release PRs (image mirroring, then the ci-operator tag flip). Use when asked to add a new release/version to the test suite, create CI for a previous version, or onboard a new OCP release into insights-operator-tests.
user_invocable: true
---

# Add a release branch to insights-operator-tests

When `master` of insights-operator starts targeting a new OCP version, the
**previous** version must be frozen onto its own branch of
`insights-operator-tests`, with its own image build and its own CI wiring.

> **The version you branch is the OLD one.** If master moves 5.1 → 5.2, you
> create branch **5.1**. Master keeps building the `latest` tag; the new branch
> starts building the `5.1` tag. Confirm this with the user before touching
> anything — getting it backwards produces four wrong MRs.

This skill **prepares local branches and commits only**. It never pushes and
never opens an MR/PR. At the end it prints exactly what to push and where to
open each one, in the order they must merge.

`references/release-layout.md` holds the verified file paths, the exact diffs,
and the ordering constraints. **Read it before editing anything.**

## Repositories involved

All work happens inside the harness `projects/` directory. **Never reach into
a clone outside the harness** — other clones may have different remotes, and a
branch made in one is invisible from the harness.

| # | Repo | Path (relative to harness root) | Host | What changes |
|---|------|--------------------------------|------|--------------|
| 1 | `ccx/insights-operator-tests` | `projects/insights-operator-tests` | GitLab (internal) | new branch + `.gitlab-ci.yml` |
| 2 | `ccx/ccx-infra-v2` | `projects/ccx-infra-v2` | GitLab (internal) | build-factory version list |
| 3 | `openshift/release` | `projects/release` | GitHub | mirroring, then ci-operator config |

### Preflight: all three must be present

Run this **first**, before step 0. If anything is missing, stop and tell the
user which repo and the clone command — do not clone it yourself, and do not
fall back to another path.

```bash
cd "$(git rev-parse --show-toplevel)"
for r in insights-operator-tests ccx-infra-v2 release; do
  # .git is a directory in a plain clone, a file in a submodule — test both
  if [ -e "projects/$r/.git" ] && git -C "projects/$r" rev-parse --git-dir >/dev/null 2>&1; then
    echo "OK   projects/$r"
  else
    echo "MISS projects/$r"
  fi
done
```

Clone commands for the internal GitLab repos (they are gitignored on purpose,
so the harness stays cloneable without Red Hat internal network access):

```bash
git clone git@gitlab.cee.redhat.com:ccx/insights-operator-tests.git projects/insights-operator-tests
git clone git@gitlab.cee.redhat.com:ccx/ccx-infra-v2.git projects/ccx-infra-v2
```

### Remotes: check before advising a push

In the harness clones, `origin` is usually the **ccx upstream itself**, not a
fork. Telling the user to "push to origin" there would push straight to the
shared repo. Inspect the remotes and adapt the closing report:

```bash
git -C projects/<repo> remote -v
```

If no fork remote is configured, say so explicitly and tell the user to add one
(`git remote add fork git@gitlab.cee.redhat.com:<user>/<repo>.git`) before
pushing. Branch from `origin/<default>` either way.

### Dirty working trees

These clones often carry uncommitted work. **Never stash, reset, checkout over,
or otherwise disturb it.** If `git status --porcelain` is non-empty, create the
branch with a worktree instead, which leaves the index untouched:

```bash
git -C projects/insights-operator-tests worktree add -b "$OLD" /tmp/iot-$OLD origin/master
# ... edit and commit inside /tmp/iot-$OLD ...
git -C projects/insights-operator-tests worktree remove /tmp/iot-$OLD
```

The branch persists in the clone after the worktree is removed.

## Ordering (this is a hard constraint)

```
A. tests branch + .gitlab-ci.yml  ─┐
B. ccx-infra-v2 version list      ─┴─> merge, then trigger image build in GitLab UI
                                        │  (this is what creates the quay.io tag)
C. openshift/release: mirroring    <────┘  needs the quay tag to exist
                                        │
D. openshift/release: tag flip     <────┘  needs C merged
```

**C must merge before D is opened.** D points the old branch's ci-operator
config at an image stream tag that C creates; opening them together breaks CI
for that release. Prepare D locally anyway (the user asked for both staged),
but leave it unpushed and say clearly that it waits on C.

## Steps

### 0. Establish the version

Ask, or infer and confirm:
- `OLD` — the version being branched (e.g. `5.1`)
- `NEW` — what master now targets (e.g. `5.2`)

Sanity-check against reality before proceeding:

```bash
cd projects/insights-operator-tests && git fetch origin --prune
git branch -r | grep -E 'origin/[0-9]+\.[0-9]+$' | sort -V | tail -3
```

If `origin/$OLD` already exists, stop — the branch was already cut. Report
what exists and ask whether the user wants only the remaining steps.

### A. Tests repo: branch + `.gitlab-ci.yml`

Branch from `origin/master`, not from a local master that may be stale.

```bash
cd projects/insights-operator-tests
git fetch origin --prune
git checkout -b "$OLD" origin/master   # or use a worktree if the tree is dirty
```

Then make exactly two edits to `.gitlab-ci.yml`:
1. In `image-building`: `$CI_COMMIT_BRANCH == "master"` → `== "$OLD"`, and
   `BUILD_CONFIG_NAME: "insights-operator-tests"` → `"insights-operator-tests-$OLD"`.
2. Delete the whole `update-quay.io-base-image` job — the base image is built
   from master only.

> **The branch must be protected in GitLab once it is pushed.** The README
> makes this part of step 1, not cleanup: unprotected, the `image-building`
> job on that branch fails. Protection can only be applied to a branch that
> already exists server-side, so the order is **push → protect → trigger the
> build**. Protecting it after triggering is too late. The skill cannot do
> this locally — carry it into the final report.

`references/release-layout.md` has the verified before/after. Diff against an
existing release branch to confirm the shape:

```bash
git diff origin/5.0:.gitlab-ci.yml .gitlab-ci.yml
```

The only differences should be the version string. Commit; do not push.

### B. ccx-infra-v2: build-factory version list

A single-line change — the template loops over a comma-separated list.

```bash
cd projects/ccx-infra-v2 && git fetch origin && git checkout -b "add-io-tests-$OLD" origin/master
```

In `charts/build-factory/templates/insights-operator-tests-releases.yaml`,
append `,$OLD` to the `$versions` string, keeping it version-sorted. Nothing
else in that file changes — the BuildConfig body is already parameterised over
`{{ $e }}`.

Verify the rendered BuildConfig name would be `insights-operator-tests-$OLD`
and the quay target `quay.io/redhatqe/insights-operator-tests:$OLD`. Commit; do
not push.

### C. openshift/release: image mirroring

```bash
cd projects/release && git fetch origin && git checkout -b "io-tests-$OLD" origin/master
```

Add two lines to `core-services/image-mirroring/_config.yaml` under
`supplementalCIImages`, in sorted position among the other
`ci/insights-operator-tests:*` entries (before the `latest` entry):

```yaml
  ci/insights-operator-tests:OLD:
    image: quay.io/redhatqe/insights-operator-tests:OLD
```

This file is not generated — no `make update` is needed for this change alone.
Commit; do not push.

Precedent to match: commit `b751d5a0d02`, "feat(insights-operator): add 5.0
tests version (#83523)".

### D. openshift/release: ci-operator tag flip (held back)

Prepare on a **separate** branch off master, so it can be pushed independently
once C merges:

```bash
cd projects/release && git checkout -b "io-tests-$OLD-tag" origin/master
```

Edit `ci-operator/config/openshift/insights-operator/openshift-insights-operator-release-$OLD.yaml`:

| Field | From | To |
|---|---|---|
| `base_images.insights-operator-tests.tag` | `latest` | `"$OLD"` |
| `promotion.to[0].disabled` | `true` | *(remove the line)* |

**Both edits are conditional — check before assuming.** As of the 5.1 run the
`disabled: true` line was already gone upstream (someone enabled promotion
separately), so only the tag flip was needed. Assert each substitution applied
and abort without writing if one does not match, rather than silently skipping.

Both quoted — the YAML needs `"5.1"`, not `5.1`. The README's "lines 96/148/274"
is stale line-number guidance; match on the fields above instead. Verify by
normalising against the previous already-converted release:

```bash
diff <(sed "s/$OLD/VER/g" ...-release-$OLD.yaml) \
     <(sed "s/$PREV/VER/g" ...-release-$PREV.yaml)
```

That diff should come back empty. Run it for the `__periodics.yaml` variant
too: it carries its own `base_images.insights-operator-tests` block and needed
the same tag flip in the 5.1 run. Commit both files together.

Then regenerate and validate — this config **is** a generator input:

```bash
make update && make checkconfig
```

Notes from the 5.1 run:

- `make update` generates **no** job changes for a tag-only edit (`base_images`
  does not affect job definitions). That is expected, not a failure.
- It may touch unrelated generated files as pre-existing drift — the 5.1 run
  saw a `build05`→`build06` rebalance in
  `ci-operator/jobs/openshift/multiarch/...`. Revert anything unrelated before
  committing.
- `make checkconfig` may fail for environment reasons unrelated to the change
  (e.g. `stat /release/core-services/prow/02_config: invalid argument`), on a
  clean tree too. Confirm that by stashing and re-running before blaming the
  change, then fall back to `make validate-step-registry`, which runs
  `ci-operator-checkconfig` over all configs and does pass.

Commit the config and any regenerated `ci-operator/jobs/` files together. Do
not push.

### E. Report

Print a checklist in merge order, with: repo, local branch name, what to push,
where to open the MR/PR, and the manual GitLab UI steps **in this order**:

1. **Push the `$OLD` branch** — protection cannot be applied to a branch that
   does not yet exist on the server.
2. **Protect it immediately**, before anything triggers a pipeline:
   insights-operator-tests → Settings → Repository → Protected branches → add
   `$OLD`. Match the settings of the previous release branch. Without this the
   GitLab CI jobs on that branch fail.
3. **Trigger `image-building`** manually on the `$OLD` branch pipeline, after A
   and B are merged *and* the branch is protected. This creates the quay.io tag
   that C depends on.

Steps 2 and 3 are ordered: protecting after triggering means the pipeline has
already failed and must be re-run.

Flag explicitly that **D must not be pushed until C is merged**.

## Conventions

- Commit messages: `feat(insights-operator): add $OLD tests version`, with a
  `Signed-off-by:` trailer for openshift/release (it requires DCO).
- Never hand-edit `ci-operator/jobs/` — regenerate with `make update`.
- In the harness clones `origin` is normally the ccx upstream itself. Verify
  the remotes before telling the user where to push (see **Remotes** above).
