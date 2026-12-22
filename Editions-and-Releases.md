# Editions and Releases

How a book made from this template keeps its branches, how a release is checked before it is tagged, and how the
workflows are set in a private repository.

---

# Branches and Tags

A book keeps two long-lived branches: a work branch that takes every change by pull request, and a release branch
that holds only what was released. A book in several languages keeps one such pair per edition, named after the
language, and tags each edition on its own:

| Book            | Work branch  | Release branch | Tag         |
|-----------------|--------------|----------------|-------------|
| One language    | `develop`    | `main`         | `vX.Y.Z`    |
| German edition  | `develop-de` | `main-de`      | `vX.Y.Z-de` |
| English edition | `develop-en` | `main-en`      | `vX.Y.Z-en` |

A change that concerns several editions goes into each work branch by its own pull request.

---

# The Release Gate

```bash
make release-check
```

`make release-check` checks one commit and runs, in this order:

1. every pre-commit hook on all files (`make precommit`);
2. the e-book and the print files the book has the input for: the interior always (`make print-interior`), the
   paperback cover when `assets/covers/cover.png` exists (`make paperback`), the hardcover files when
   `config/metadata.yaml` also has `hardcover_cover` (`make paperback hardcover`); `make print-targets` names
   which of the three it will be, and the Export workflow takes its print targets from the same place;
3. [EPUBCheck](https://www.w3.org/publishing/epubcheck/), the EPUB validator of the W3C, on every EPUB in `output/`
   (`make epubcheck`).

It refuses a working tree with uncommitted changes, since its result stands for a commit, and it stops at the first
step that fails. After its steps it looks at the working tree again: when they changed it (a hook that rewrote a
file, an export that left a file git does not ignore), it fails, because the result would no longer stand for the
commit. Its last line names the commit it passed for.

EPUBCheck has to be installed. When its command is not called `epubcheck`, name it:

```bash
make release-check EPUBCHECK=/path/to/epubcheck
```

`make epubcheck` runs the validation alone, on the EPUB files `make ebook` wrote to `output/`. It fails when
`output/` holds no EPUB.

---

# Releasing an Edition

1. Raise `version` in `pyproject.toml` by pull request into the work branch. Change the repository's own texts that
   describe the release (the README, publishing notes) in the same step, so that the tag holds them.
2. Run `make release-check` on that commit.
3. Cut a release branch from the work branch (`release/X.Y.Z`, or `release/X.Y.Z-de` for an edition) and open the
   release pull request from it into the release branch. Where the repository deletes the head branch of a merged
   pull request (its setting "Automatically delete head branches"), the work branch itself must not be the head:
   the merge would delete it.
4. Merge, and check that the merge commit has the tree that step 2 checked:

   ```bash
   git diff --quiet <checked commit> <merge commit>
   ```

5. Set an annotated tag on the merge commit, with the results of step 2 in its message. `make tag-message` writes a
   tag message file, see [Generate AI-ready Tag Messages](Generate-AI-ready-tag-messages).

---

# Workflows in a Private Repository

`ci.yml` starts on every push to `main` and `develop` and on every pull request; `export.yml` starts by hand or on a
branch named `export/...`. Standard GitHub-hosted runners are free in a public repository; in a private one each run
uses the account's included minutes and is billed beyond them
([GitHub Docs, "GitHub Actions billing"](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).

To spend runs on releases only, let both workflows start on the release branches alone and run the same checks
locally in between (`make precommit`, `make release-check`):

```yaml
on:
  push:
    branches:
      - main        # with editions: main-de, main-en
```

---
