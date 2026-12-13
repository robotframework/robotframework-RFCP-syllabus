# Contributing

Thanks for helping us improve the RFCP syllabus! The notes below explain how to bootstrap the tooling, run Docusaurus locally, and keep the docs consistent.

## 1. Install prerequisites
- Node.js 22.12.0+ (needed for Docusaurus and Playwright)
- Python 3.14+ (the repo bootstrap script creates a virtual environment for you)
- npm (ships with Node)

## 2. Project setup
1. From the repository root, bootstrap both the Python and JavaScript toolchains:
   ```bash
   python bootstrap.py
   ```
   The script upgrades `pip`, installs `pre-commit`, and asks whether you want to pull in the optional PDF toolchain (Robot Framework + Browser batteries from `requirements.txt`, plus Chromium via `rfbrowser install chromium`). Answer "y" only if you plan to regenerate the PDF. Regardless of that choice, the script installs the pre-commit hook and then runs `npm install` inside `website/` so Docusaurus has its dependencies.
2. Start Docusaurus in development mode while you edit:
   ```bash
   cd website  # if not already there
   npm run start
   ```

## 3. Quality checks before committing
- `pre-commit` automatically runs `python tools/gen_numbering.py` on every commit. If headings, learning-objective numbering, or internal links change the hook updates the files, prints a diff, and blocks the commit until you stage the fixes.
- All fenced code blocks must stay within 100 characters per line. Run `npm run build` in the `website/` directory to check code block line lengths (or let CI run it).
- Docusaurus validates internal links during builds. Run `npm run build` before submitting a PR to catch broken anchors or missing pages early.

## 4. Generating the syllabus PDF
To rebuild the syllabus PDF from the Robot Framework assets, run the Robot Framework suite from the repo root:

1. Activate the created virtual environment so local commands use the same interpreters as the hooks:
   - macOS/Linux: `source .venv/bin/activate`
   - Windows (PowerShell): `.venv\Scripts\Activate.ps1`

2. Run the suite to generate the PDF:
    ```bash
    robot -d results tools/gen_pdf.robot
    ```
The PDF and execution logs land inside `results/`.

## 5. Reviewing Surge previews

The **Build Surge preview** workflow checks non-draft PRs and pushes to `main`
with Node.js 26.15.0 and Python 3.15. The build has read-only repository access
and uploads the static site for five days. Fork contributors may need a
maintainer to approve the build.

The **Publish Surge preview** workflow runs from the default branch. For a PR,
review the changes and the commit in the triggering build before approving the
`preview` deployment. The publisher checks that the PR still points to that
commit, publishes the site and comments with the preview URL. When GitHub omits
the PR number from a build run, the publisher looks for a unique match targeting
`main`. Treat preview pages as contributor-provided content. Pushes to `main`
publish automatically.

Maintainers should restrict the `preview` and `main-preview` environments to
`main`, keep required reviewers on `preview`, and configure `SURGE_TOKEN` as
an environment secret in each. Every six hours, cleanup uses the `main-preview`
token to list sites and remove this repository's previews for closed PRs.
That token needs access to those preview domains.

Once the publisher is on the default branch, test with a fork PR. Approve the
preview, check the URL in the PR comment, push a new commit and verify the
updated site. Close the PR and confirm the next cleanup removes its preview.
