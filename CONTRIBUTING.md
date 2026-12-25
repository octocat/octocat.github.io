# Contributing

Thank you for helping improve this static website.

## Before you start

- Keep changes focused and describe the problem or improvement clearly.
- Search existing issues and pull requests before starting work.
- Open an issue or pull request for substantial changes or design decisions.

## Get the project locally

Fork `octocat/octocat.github.io`, then clone your fork:

```bash
git clone https://github.com/<your-username>/octocat.github.io.git
cd octocat.github.io
git remote add upstream https://github.com/octocat/octocat.github.io.git
```

## Make a change

Keep `master` in your fork synchronized before creating a branch:

```bash
git switch master
git fetch upstream
git merge upstream/master
git push origin master

git switch -c <short-description>
```

Edit `index.html`, the files in `stylesheets/`, `javascripts/`, or `images/`, and update related files when necessary.

## Preview and test

This is a static site. From the repository root, start a local server:

```bash
python3 -m http.server 4000
```

Open `http://localhost:4000` and verify:

- The page loads without browser console errors.
- Links and navigation work.
- The layout remains usable at desktop and mobile widths.
- Images and assets load correctly.
- Changes do not affect unrelated pages or styling.

## Commit and submit

Write clear commit messages and keep each commit limited to one logical change:

```bash
git add <changed-files>
git commit -m "Describe the change"
git push origin <short-description>
```

Open a pull request from your fork branch to `octocat/octocat.github.io:master` unless maintainers request a different target.

In the pull request description, include:

- What changed and why
- How the change was tested
- Screenshots for visible layout or styling changes
- Any related issue number

## Review expectations

Be responsive to review feedback and keep the pull request focused. A maintainer may request changes or ask for additional testing before a change is merged.
