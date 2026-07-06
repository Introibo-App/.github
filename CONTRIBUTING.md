# Contributing to Directorium

Thank you for helping build an accurate, authoritative, open resource for the traditional liturgy. These
guidelines apply to every repository in the [Directorium-App](https://github.com/Introibo-App-App) organization.

## Two things every contribution affirms

By opening a pull request you affirm **both** of the following for your contribution.

### 1. Developer Certificate of Origin (DCO)

We use the [DCO](https://developercertificate.org/) instead of a CLA. Every commit must be signed off:

```bash
git commit -s -m "your message"
```

This adds a `Signed-off-by: Your Name <you@example.com>` trailer certifying that you wrote the change (or
have the right to submit it) under the project's licence. Commits without a sign-off will not be merged.

### 2. Clean-room & provenance attestation

Directorium is a **clean-room** project. Signing off also attests that your contribution:

- was written from **published rubrics and liturgical fact**, or your own work — **not** ported, copied, or
  machine-translated from another calendar/liturgy engine's source code;
- does **not** transcribe text from a **copyright-restricted** edition. Public-domain and freely-licensed
  sources may be transcribed; restricted editions may be **consulted as reference to establish facts**
  (e.g. that a feast is I class in a given edition) but their text must not be copied; and
- for any **liturgical datum** (a feast's date/rank/colour, a rubric, a text), carries a **citation** to the
  authoritative source it comes from (see the repository's `SOURCES.md`). Data without provenance cannot be
  merged — accuracy is the product.

If you are unsure whether a source is safe to transcribe, ask in an issue first.

## Workflow

Directorium repos follow a two-branch model:

- **`develop`** — the default, integration branch. Work happens here.
- **`main`** — release branch, protected: pull request + passing checks + signed commits, no force-push.

To contribute:

1. Branch off `develop`: `git switch -c feature/<short-slug> origin/develop`.
2. Make focused commits, **signed off** (`-s`). Commit under your own identity.
3. Open a **pull request into `develop`** with a [Conventional Commits](https://www.conventionalcommits.org/)
   title (e.g. `feat: …`, `fix: …`, `docs: …`) — the squash-merge commit uses it, and release notes are
   generated from it.
4. Ensure CI is green. For engine code that means coding standards (PSR-12), static analysis, and tests;
   for data changes it means the corpus validation and oracle cross-checks pass.

## Correcting liturgical data

Found a wrong feast, rank, colour, or date? Please open a **Liturgical correction** issue. A correction is
only actionable with **evidence**: the printed citation (edition + rubric/page) that establishes the correct
value, and — where relevant — which independent oracle agrees. Confirmed errors are recorded in the
repository's `ERRATA.md` and fixed with a data-version bump.

## Code of Conduct

Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). Be charitable.
