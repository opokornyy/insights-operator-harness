# Release-branch layout: verified paths and diffs

Verified 2026-12-21 against `upstream/5.0` (the most recent fully converted
release branch), ccx-infra-v2 master, and openshift/release at `54f4a05b099`.

Throughout: `OLD` = the version being branched (master's *previous* version).

---

## A. `ccx/insights-operator-tests` — `.gitlab-ci.yml`

Path: repo root. Not generated.

### master (source)

```yaml
image-building:
  # extend ccx/ccx-gitlab-includes
  extends: .mpplus-build
  stage: deploy
  rules:
    - if: '$CI_COMMIT_BRANCH == "master"'
      when: manual
  variables:
    BUILD_CONFIG_NAME: "insights-operator-tests"

update-quay.io-base-image:
  # extend ccx/ccx-gitlab-includes
  # https://gitlab.cee.redhat.com/ccx/ccx-gitlab-includes
  stage: deploy
  extends: .mpplus-build
  rules:
    - if: '$CI_COMMIT_BRANCH == "master"'
      when: manual
  variables:
    BUILD_CONFIG_NAME: "io-test-base"
```

### release branch (target, shown for 5.0)

```yaml
image-building:
  # extend ccx/ccx-gitlab-includes
  extends: .mpplus-build
  stage: deploy
  rules:
    - if: '$CI_COMMIT_BRANCH == "5.0"'
      when: manual
  variables:
    BUILD_CONFIG_NAME: "insights-operator-tests-5.0"
```

The `update-quay.io-base-image` job is **removed entirely** — the `io-test-base`
image is built from master only. The `include:`, `stages:` and `linting:`
sections are untouched.

Verified diff `master → 5.0`: 1 hunk, `-14 / +3` lines.

### Existing release branches

`4.7` … `4.22`, `5.0`. Also `stage`, and some non-release branches
(`fix-httpMock-4.15`, `update-gitlab-ci-4.16`) created outside the normal
procedure — ignore those as templates.

**Caveat:** a local clone may carry stale local branches (e.g. a local `5.1`
that still has master's content and was never pushed). Always compare against
`upstream/<ver>`, never a bare local branch name.

---

## B. `ccx/ccx-infra-v2` — build-factory template

Path: `charts/build-factory/templates/insights-operator-tests-releases.yaml`

The file is a Helm template looping over one list. **Only line 2 changes:**

```gotemplate
{{- $versions := "4.16,4.17,4.18,4.19,4.20,4.21,4.22,5.0" -}}
```

Append the new version, comma-separated, version-sorted. The BuildConfig body
below is fully parameterised over `{{ $e }}`:

- `metadata.name` → `insights-operator-tests-{{ $e }}`
- `spec.output.to.name` → `quay.io/redhatqe/insights-operator-tests:{{ $e }}`
- `spec.source.git.ref` → `"{{ $e }}"`

So no per-version block needs to be written. (The README links an old example
MR that predates this templating and shows a whole new file being added — that
is out of date; the list bump is the current form. The template was
consolidated in ccx-infra-v2 commit `72bec3f`, "feat(insights-operator): rename
helm template".)

Sibling templates in the same directory, for orientation:
`insights-operator-tests.yaml` (master/latest), `insights-operator-tests-stage.yaml`,
`deployment-validation-operator-tests.yaml`.

---

## C. `openshift/release` — image mirroring

Path: `core-services/image-mirroring/_config.yaml`

Top-level key `supplementalCIImages`, a flat sorted map. The
`insights-operator-tests` block sits around line 418:

```yaml
  ci/insights-operator-tests:4.21:
    image: quay.io/redhatqe/insights-operator-tests:4.21
  ci/insights-operator-tests:4.22:
    image: quay.io/redhatqe/insights-operator-tests:4.22
  ci/insights-operator-tests:5.0:
    image: quay.io/redhatqe/insights-operator-tests:5.0
  ci/insights-operator-tests:latest:
    image: quay.io/redhatqe/insights-operator-tests:latest
  ci/insights-operator-tests:stage:
    image: quay.io/redhatqe/insights-operator-tests:stage
```

Insert the new version in numeric order, i.e. **after the highest numbered
entry and before `latest`** (`latest`/`stage` sort after digits).

Not a generated file; no `make update` required for this change alone.

Precedent commit: `b751d5a0d02` — `feat(insights-operator): add 5.0 tests
version (#83523)`, 2 insertions, that file only.

---

## D. `openshift/release` — ci-operator config tag flip

Path: `ci-operator/config/openshift/insights-operator/openshift-insights-operator-release-<OLD>.yaml`

Two changes. Verified by normalising 5.1 (unconverted) against 5.0 (converted) —
those two fields are the *only* differences.

### 1. `base_images.insights-operator-tests.tag`

```yaml
  insights-operator-tests:
    name: insights-operator-tests
    namespace: ci
    tag: latest        # → tag: "5.1"
```

Quote it. YAML would otherwise read `5.1` as a float, and `5.0` as `5`.

### 2. `promotion.to[0].disabled`

```yaml
promotion:
  to:
  - disabled: true     # → remove this line entirely
    name: "5.1"
    namespace: ocp
```

Converted form:

```yaml
promotion:
  to:
  - name: "5.0"
    namespace: ocp
```

### Do not touch

`tls-scanner-tool.name`, `releases.initial`/`releases.latest`, and the `from:
insights-operator-tests` references inside the `tests:` entries already carry
the right version or resolve via `base_images`.

### Line numbers

The test-suite README says "modify the specified lines (96/148/274)". Those
numbers have drifted and should not be trusted — match on the two fields above.

### Verification

```bash
cd <harness>/projects/release
diff <(sed 's/5\.1/VER/g' ci-operator/config/openshift/insights-operator/openshift-insights-operator-release-5.1.yaml) \
     <(sed 's/5\.0/VER/g' ci-operator/config/openshift/insights-operator/openshift-insights-operator-release-5.0.yaml)
```

Empty output = correctly converted.

### Periodics variant

Most releases also have `openshift-insights-operator-release-<OLD>__periodics.yaml`.
Check whether it carries its own `base_images.insights-operator-tests` block;
if so it needs the same tag change.

### Regeneration

This config is a generator input:

```bash
make update      # regenerates ci-operator/jobs/ + zz_generated_metadata
make checkconfig # validates Prow config
```

Commit config and regenerated jobs together. Never hand-edit `ci-operator/jobs/`.

openshift/release requires DCO — include `Signed-off-by:`.

---

## Manual steps that cannot be automated

1. **Protect the new branch.** GitLab → insights-operator-tests → Settings →
   Repository → Protected branches. The README calls this out explicitly:
   without it, GitLab CI jobs on the branch fail.
2. **Trigger `image-building`.** GitLab → CI/CD → Pipelines → the new branch's
   pipeline → run the manual `image-building` job. This creates the
   `quay.io/redhatqe/insights-operator-tests:<OLD>` tag. Step C mirrors a tag
   that must already exist, so this has to happen first.

---

## Source of truth

`README.md` in insights-operator-tests, section **"Release of a new version"**
(~line 259). Its ccx-infra-v2 example link is outdated (see B above); the rest
matches what is verified here.

Related section **"Create automation for another branch"** covers branches made
outside the normal release flow — same steps minus D, plus creating the config
file from scratch, `make jobs`, registering the new files in the config-updater
at `core-services/prow/02_config/_plugins.yaml`, and `make prow-config`.
