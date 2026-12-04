# LaTeX documentation for two authors

This is a clean starting copy of the supplied `Latex Template English.7z`.
It is ready to initialize as a Git repository; it contains no Git history and
has not been connected to GitHub or GitLab.

## What was kept and changed

| Original part | Starter copy |
| --- | --- |
| `arbeit_engl.tex` | Split into `main.tex`, `config/preamble.tex`, `config/metadata.tex`, and `frontmatter/title.tex`. |
| Title-page layout, margins, headers, numbering, and macros | Retained, with editable title, author, advisor, and date placeholders. University/chair details are inherited from the template; confirm they apply. |
| `Versicherung_an_Eides_Statt.tex` and `Urheberrechtsvereinbarung.tex` | Copied unchanged into `frontmatter/`. |
| `einleitung.tex`, `kap1.tex`, `kap2.tex`, `kap3.tex`, `Zusammenfassung.tex` | Replaced by empty sections with labels in `chapters/`. |
| Sample figures and bibliography entries | Removed. `figures/` and `references.bib` are ready for your material. |
| `amsfonts.sty`, `fancyheadings.sty`, `hangcaption.sty` | Kept unchanged because the retained setup uses them. |
| Sample-only `psfrag`, `pstricks`, and `pst-node` loads and related bundled files | Removed from this copy. The empty document does not use those graphics features. |
| `anhang1.tex` and `nomenklatur1.tex` | Sample files omitted; neither was included by the original main document. |
| Generated PDFs, DVI, PS, auxiliaries, and backups | Omitted from the starter archive. |

Keep the original template archive separately as a reference.
The document class remains `article`: use `\section`, not `\chapter`.
Keep the existing notices in bundled style files. No blanket license has been
added for the university template or your future document.

The declaration text is preserved, not certified as the current required form.
Before submission, check with your supervisor whether each author needs a
separate declaration/signature and how individual contributions should be marked.

## Build and edit

Both authors need a LaTeX distribution, such as TeX Live or MiKTeX, in addition
to TeXstudio. Agree on the distribution/release and package versions as far as
practical, and document later changes here.

- Main file: `main.tex`.
- Compiler: **pdfLaTeX**.
- Text encoding: **UTF-8**.
- Bibliography processor when enabled: **BibTeX**.
- Original bibliography style: **alphadin**, supplied by the **din1505** package.
- Other distribution packages used: `a4`, `graphicx`, `amsmath`, `amssymb`,
  `tocloft`, `eurosym`, `tabularx`, and `subfigure`.
- Three local style files are intentionally included. Avoid changing these or
  replacing the formatting packages during ordinary writing.

First update `config/metadata.tex` with your title, both authors, advisor, and
submission date. Then open `main.tex` in TeXstudio and use pdfLaTeX. Compile twice
when using pdfLaTeX directly so the contents and cross-references settle.

The chapter files contain `% !TeX root = ../main.tex`, so TeXstudio knows which
document to build while you edit a chapter. If you have explicitly selected a
different root document in TeXstudio, change that selection to `main.tex`.

For a repeatable command-line build, install `latexmk` and run from this folder:

```bash
latexmk -pdf main.tex
```

The included `.latexmkrc` sends this build's outputs to `build/`, including
`build/main.pdf`. Direct pdfLaTeX builds in TeXstudio may instead create
`main.pdf` beside the source; both locations are ignored by Git. On Windows,
some LaTeX installations require a separate Perl installation to run latexmk.

To enable references:

1. Add your first real entry to `references.bib`.
2. Cite its unique key in a chapter with `\cite{your-key}`.
3. Ensure `alphadin.bst` is installed using your distribution's package manager
   (`din1505`). `kpsewhich alphadin.bst` should print its location.
4. Uncomment the four reference commands at the bottom of `main.tex`.
5. Run latexmk again, or use pdfLaTeX, BibTeX, pdfLaTeX, pdfLaTeX in that order
   with TeXstudio's bibliography command set to BibTeX.

The bibliography is initially disabled so an empty database does not cause a
BibTeX error. No sample citations are forced into the output.

Use relative paths, matching the exact filename capitalization. For example:

```latex
\includegraphics[width=0.8\textwidth]{figures/system-overview.pdf}
```

Use PDF, PNG, or JPEG figures for this pdfLaTeX setup. Restoring PSTricks/PSfrag
or old EPS workflows would need a separate build decision and validation.

## Create the shared repository

Create an **empty private** repository on GitHub or GitLab. Do not initialize
the remote with another README if you use the following local-first sequence.
Use an account each, with your own authentication, and invite your partner as a
collaborator. Do not share passwords or access tokens.

Unzip this starter and open a terminal in the folder containing `main.tex`:

```bash
git init -b main
git add .
git status
git diff --cached --stat
git diff --cached
```

Review the staged files, then create the first commit and connect the empty
remote. Replace the example account/repository path with your actual URL:

```bash
git commit -m "Initialize clean LaTeX documentation template"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

If Git requests your identity, set `user.name` and `user.email` to your own
details. Your partner then clones the same repository into their own local
folder. Each person should work in their own clone, outside a folder that is
also synchronized by OneDrive, Dropbox, or similar software.

## A practical workflow for two people

Keep `main` as the reviewed, compiling version. Use one short-lived branch per
writing task, rather than one permanent branch per author. A pull request (or
merge request on GitLab) lets your partner review a branch before it joins main.

Before a new task, with your current work saved and committed:

```bash
git switch main
git pull --ff-only
git switch -c docs/introduction
```

Edit `chapters/introduction.tex`, save all files in TeXstudio, and compile. Then:

```bash
git diff
git add chapters/introduction.tex
git diff --cached
git commit -m "Draft introduction and project objectives"
git push -u origin docs/introduction
```

Use a new branch name for each task. Stage other changed files explicitly when
they belong to the same change. A commit saves a local snapshot; pushing shares
it on the remote. Push unfinished work to your task branch when you need a
remote backup; do not merge it into main until it is ready.

Open a pull request, have your partner review the text and PDF, and merge once
the combined result compiles. When main advances during your task, first commit
your own work, then update your task branch with:

```bash
git fetch origin
git merge origin/main
```

Resolve any conflicts, compile the combined document, and push the task branch
again. After the pull request is merged, switch to main and pull before starting
the next task. If `git pull --ff-only` refuses, stop and inspect the divergence;
do not force-push or discard local work to make the message disappear.

Where your hosting plan supports it, protect main: require a pull request, one
partner approval, and a passing build check once you have configured one; block
force pushes and branch deletion. GitHub's protected-branch availability for
private repositories depends on the plan. Use the same review agreement even
when it cannot be enforced automatically.

## Rules that prevent most conflicts

- Agree who edits which chapter during each work session. Coordinate changes to
  `main.tex`, the preamble, title, declarations, and shared bibliography.
- Write one sentence per source line. A normal line break is a space in LaTeX;
  leave a blank line only when you want a new paragraph. Avoid rewrapping whole
  chapters or running a formatter over your partner's work.
- Use unique labels such as `sec:introduction`, `fig:system-overview`, and
  `eq:motor-model`, and cite with `\ref`/`\cite` instead of typing numbers.
- Agree on unique bibliography keys. Avoid exporting an entire reference
  manager database over the shared file during unrelated writing changes.
- Keep commits small, with messages that explain the change. Review the diff
  before committing.
- Save all TeXstudio buffers before Git operations. Reload externally changed
  files after pulling, merging, or switching branches so stale editor content
  cannot overwrite the files Git just updated.
- A branch does not lock a file. When both people change the same passage, Git
  may require a manual merge. Compare both contributions, remove all conflict
  markers, then compile and review. Do not blindly choose "ours" or "theirs".
- Coordinate edits to binary figures: Git cannot combine two edited PNGs or
  PDFs as it can text. Keep editable diagram sources alongside exported figures
  where practical. Do not commit large videos or raw datasets with the document.
- `.gitattributes` standardizes text line endings. Both editors should save
  UTF-8. Git's line-ending rules do not convert the character encoding.

## What belongs in Git

Track `.tex`, `.bib`, required local `.sty`/`.cls`/`.bst` files, used figures,
editable diagram sources, the README, and shared build settings.

Ignore generated `.aux`, `.log`, `.toc`, `.bbl`, `.blg`, `.synctex.gz`, the
compiled main PDF, editor backups, and local editor sessions. The provided
`.gitignore` does this. Do **not** add a blanket `*.pdf` rule: your PDF figures
must be versioned. Likewise, do not delete all `.tex` files that are not chapters;
some templates bundle package implementations as `.tex` files.

Create the ignore rules before the first commit. A later ignore rule does not
remove a file that Git already tracks, or erase an older committed version.
Keep signed declarations, credentials, and unrelated personal documents outside
the repository. Keep the final submitted PDF separately with a tag identifying
the exact source commit used to build it.

As a useful later addition, configure CI to compile every pull request using a
fixed TeX environment and publish the generated PDF as a build artifact. Test
the project from a fresh clone on both computers before serious writing starts.

## Validation of this starter

On 4 December 2026, the empty starter compiled successfully to an 11-page PDF
with pdfLaTeX (TeX Live 2025/dev/Debian) and latexmk 4.86. The title, declaration
pages, and contents page were visually checked. The unchanged declaration files
produce minor underfull/overfull box warnings inherited from their layout.
The bibliography is disabled in this starter and was not part of that build.
Install `din1505` and test it when you add your first reference.

## Official references

- [Git: recording changes and ignoring generated files](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)
- [Git: branches and merge conflicts](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Git: line-ending attributes](https://git-scm.com/docs/gitattributes)
- [TeXstudio: root-document magic comments](https://texstudio-org.github.io/advanced.html)
- [latexmk](https://ctan.org/pkg/latexmk)
- [din1505 bibliography styles](https://ctan.org/pkg/din1505)
- [GitHub: protected branches and plan availability](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
