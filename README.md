# prompt-refined

Reusable AI prompts and guidance for prompt refinement, software development workflows, and accessible HTML reports. The repository also maintains the shared CSS and JavaScript used by its report-generation prompts.

This is a collection of prompt and source files, not an application with a runtime installation command. To try a prompt, open its Markdown file, follow the input instructions inside it, and paste the prompt with your task and relevant context into an LLM that accepts long prompts. Review the result against your project before acting on it. A prompt can guide work, but it does not verify the generated result.

For example, open the [prompt refinement template](highest-quality-most-effective-prompt-possible.md), replace the request between its markers with a task such as “Add CSV export while preserving the report's current filters,” and submit the filled template with relevant project context to an LLM. Review the returned prompt, then use it with a coding assistant in the target repository.

## Choose a starting point

| If you want to... | Start with |
|---|---|
| Refine a software request into a more complete coding prompt | [Prompt refinement template](highest-quality-most-effective-prompt-possible.md). It has a marked input section; replace that section with your request before use. |
| Give an AI agent ongoing prompt-engineering guidance | [Expert prompt-engineering skill](SKILLS-expert-prompt-engineering-optimization.md). Load it using your agent tool's supported skill format, paste it as session guidance, or use it as a reference. |
| Create an image-generation prompt from a reference image | [Image prompt](image-prompt.md) |
| Turn a software issue into an implementation prompt with Beads and OpenSpec requirements | [AI feeder prompt](ai-feeder-prompt.md) |
| Follow a disciplined AI-assisted development workflow | [Vibe-coding guide](vibe-coding.md) |
| Plan installation, upgrade, rollback, diagnostics, and removal work | [Fresh-install prompt](Fresh%20install.md) |
| Investigate a service build failure | [Build troubleshooting prompt](service-is-not-building-correctly.md) |
| Review a repository and produce an evidence-based design report | [Repository review prompt](refactor-it.md) |
| Generate a pre-mortem report from a repository | [Pre-mortem prompt](pre-mortem-with-prompts.md) |
| Compare an existing HTML report with the current repository | [Report comparison prompt](Review-the-existing-HTML-report-and-Compare-its-issues-and-gaps-with-the-repository-in-its-current-state.md). Supply the source report path where requested. |
| Review a worktree that contains extensive unrelated changes | [Worktree review prompt](worktree-already-contains-extensive-unrelated-edits.md) |

The report-generation files are prompts, not report outputs. Their output naming, evidence, issue-count, and HTML contracts are defined in each prompt and in [AGENTS.md](AGENTS.md). Do not treat the historical HTML file under `ai-prompts/` as a current report template.

## Shared report assets

- [css/style.css](css/style.css) contains Basic, Minimal, and Full report styles, color modes, responsive layout, and print rules.
- [js/code.js](js/code.js) provides appearance preferences, per-issue progress, and copy controls for reports that include its expected markup.
- [Publish workflow](.github/workflows/publish-report-assets.yml) uploads those two assets over explicit FTPS when either asset changes on `main`, or when manually run on `main`.
- [Publishing script](scripts/publish-report-assets.sh) validates its configuration and uploads only the two shared assets.

The workflow requires these GitHub Actions secrets: `PROMPT_ASSET_FTP_HOST`, `PROMPT_ASSET_FTP_USERNAME`, and `PROMPT_ASSET_FTP_PASSWORD`. Set `PROMPT_ASSET_FTP_REMOTE_DIR` as a repository variable. `PROMPT_ASSET_FTP_PORT` is optional and defaults to `21`. The destination must already exist and map to `/tools/m/config/prompts` on the website. The workflow uses explicit FTPS and does not fall back to plaintext FTP.

Keep the FTP password in GitHub Actions secrets. Never commit it or place it in a tracked file.

A local asset or successful upload does not prove that a hosted URL serves the current file. Verify the exact URLs after publishing before claiming hosted availability or treating generated report controls as ready for release.

## Checks for maintainers

The browser suite uses Playwright and runs in [GitHub Actions](.github/workflows/playwright.yml). On Ubuntu, the workflow installs dependencies and browsers, then runs:

```sh
npm ci
npx playwright install --with-deps
npx playwright test
```

The prompts themselves need no package installation. `npm` dependencies are for the repository's browser checks.

## Project information

- [Changelog](CHANGELOG.md) records repository changes.
- [Repository maintenance guide](AGENTS.md) documents report and asset requirements.
- [Open an issue](https://github.com/mytech-today-now/prompt-refined/issues) to report a problem or discuss a change.

## Version and releases

The repository has a [`v1.0.0` source tag](https://github.com/mytech-today-now/prompt-refined/tree/v1.0.0). A Git tag identifies a source snapshot; it is not a GitHub Release. The [Releases page](https://github.com/mytech-today-now/prompt-refined/releases) currently has no published release entry. Browse [all tags](https://github.com/mytech-today-now/prompt-refined/tags) for tagged source snapshots.

This checkout has no separate `CONTRIBUTING.md`. Review `AGENTS.md` before changing shared assets or report-generation prompts.
