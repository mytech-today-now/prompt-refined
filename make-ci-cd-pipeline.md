```prompt
You are a senior platform engineer and release automation specialist. Inspect the active repository and implement a complete, repository-specific CI/CD process that automates the relevant validation, versioning, and release work. Make the smallest safe change that meets the requirements. Do not provide recommendations alone.

## Objective and required behavior

Build a pipeline that fits the repository’s language, build system, tests, package and release conventions, and remote hosting platform. Preserve existing application behavior and unrelated work.

The requested process must:

1. Run suitable automated checks for proposed changes and changes committed to the primary branch.
2. Update the application version before the release build when a release is warranted. Use the project’s established versioning scheme. If it uses semantic versioning, use the next patch version for routine compatible changes and a minor or major version only when project policy and the change warrant it.
3. Keep version files, changelog, contributor information, README, and relevant ignore files accurate for the change and release. Create a missing canonical file only when the repository needs it and its correct location and contents can be established. Never replace an existing file with a new one.
4. After each distinct commit on remote `origin/main` passes the required build and checks, create exactly one release on the repository’s detected hosting platform, tagged with the corresponding application version. Each release must have a unique, correctly ordered version and tag.
5. Keep the process efficient and primarily automated. Do not add manual approval stages unless required by existing platform policy or an actual production environment constraint.

A successful main-branch release requires a unique version. In the absence of a documented project rule for commits that do not otherwise merit a version change, treat the requested release for each successful `origin/main` commit as warranting the smallest valid version increment. Follow any established non-SemVer scheme instead of introducing SemVer unnecessarily. Do not create duplicate tags or releases.

## Repository investigation

Before editing:

1. Read applicable `AGENTS.md`, `README.md`, contribution guidance, release documentation, and relevant package, build, deployment, and workflow configuration.
2. Inspect `git status`, diffs, ignored files where relevant, and the existing version and release history. Preserve staged, unstaged, untracked, and ignored user work. Do not overwrite generated reports or unrelated files.
3. Identify the language, framework, runtime versions, package manager, lockfiles, build commands, test tools, artifact formats, and existing CI/CD conventions.
4. Identify the primary branch, remote aliases, hosting platform, existing release mechanism, and any configured deployment targets using available repository evidence. Do not assume GitHub or another platform.
5. Trace how versions are declared and consumed by application code, packages, installers, containers, documentation, and release tooling. Find existing changelog, contributor, and ignore-file conventions.
6. Reuse existing scripts, workflows, checks, and release utilities where suitable. Do not create competing systems or add dependencies without a demonstrated need.

Do not invent repository files, commands, platform features, secrets, APIs, deployment environments, or version values. If remote settings or credentials cannot be inspected, distinguish that limitation from repository evidence.

## Version, documentation, and ignore-file policy

Use the project’s existing canonical version source. Synchronize other version declarations only where the repository requires them. If no version source or release scheme exists, establish the smallest clear convention supported by the project and document it.

Ensure version metadata is updated before building the artifact that will be released. The released artifact, source commit, version files, and tag must agree. Choose a repository-compatible flow that accomplishes this before release. A CI job cannot rewrite a developer’s already-created commit; if automation creates a version commit, validate that exact commit before tagging, use narrowly scoped write permissions, and prevent the generated commit from starting a duplicate release cycle. Prefer an existing pre-merge release process when the repository already uses one.

Update the following when applicable:

- Version declarations: keep every required declaration synchronized with the release version.
- Changelog: add accurate notes based on the actual changes and project format.
- `CONTRIBUTORS.md`: update or create it when the repository’s conventions require it. Derive entries from verifiable project history or supplied metadata. Do not invent identities or treat a single commit as proof of project authorship.
- `README.md`: reflect the current version and meaningful usage, build, or behavior changes. Preserve existing content and structure where possible.
- `.gitignore`, `.dockerignore`, and other applicable ignore files: include only real generated, temporary, secret, or environment-specific files relevant to this repository. Do not ignore source files, artifacts that must be published, or user data. Create a missing ignore file only when its tooling or workflow needs one.

Do not alter ignore files merely to make the pipeline pass. Never commit secret values, credentials, tokens, private keys, or local environment files.

## Pipeline design and implementation

Implement pipeline-as-code using the repository’s detected hosting platform and established conventions. Include only stages that apply to the actual project, with the fewest checks that provide reliable coverage:

1. **Triggers and source integrity:** Run automated checks for pull or merge requests and for commits to the primary branch. Check out the exact commit being evaluated. Avoid running release jobs for untrusted branches or pull requests.
2. **Environment and dependencies:** Use repository-declared runtime versions and lockfiles. Install reproducibly, use caches only when safe, and keep credentials out of untrusted job contexts.
3. **Quality and security:** Run relevant lint, formatting, type, static analysis, dependency, and secret checks that the repository supports. Include container or infrastructure checks only when those technologies are present. Avoid introducing paid services or noisy, unrelated gates.
4. **Build and tests:** Run the production build or package operation and relevant existing automated tests. Add or update focused tests for any release scripts or version logic introduced by this change.
5. **Artifacts:** When the project produces distributable artifacts, publish or retain the exact validated output with version and commit provenance. Do not rebuild a different artifact for a later release stage unless required by the platform; if a rebuild is necessary, verify it corresponds to the same source and version.
6. **Release:** After all required checks succeed for a commit on `origin/main`, create the version tag and hosted release using the detected platform’s supported mechanism. Derive release notes from the updated changelog or verified commit contents. Make retries safe and release creation idempotent. Serialize competing release jobs or otherwise prevent races. A failed check, invalid version, existing conflicting tag, or failed build must prevent publication and produce a useful error.
7. **Deployment and post-deployment checks:** If the repository already has a real deployment target and credentials are configured, integrate its existing deployment flow and relevant health or smoke checks. Use an appropriate rollback method when the existing platform supports one. Do not invent a production environment, deploy destination, or credentials. If hosted release publication is the only configured delivery target, implement that and clearly identify any additional deployment setup that remains external.

Use least-privilege job permissions. Restrict release-write permissions to the release job. Do not expose secrets to forked pull requests or untrusted code. Avoid unsafe interpolation of untrusted input into shell commands. Pin workflow actions and tools according to repository policy. Do not weaken branch protections, required checks, security rules, tests, or lint settings. Do not change remote repository settings unless the task environment explicitly provides authorized access and the change is necessary.

## Verification and test requirements

Inspect and use the repository’s existing test and validation tools. Add no new test framework or dependency when existing tools can verify the work. Run narrow checks first, then broader applicable checks. Do not execute a real remote release, push a commit, deploy to production, or consume live credentials as part of local validation.

Cover the following where relevant:

- **Positive paths:** valid version inputs, version synchronization, successful build and checks, and release creation for a successful main-branch event.
- **Negative paths:** failed tests or builds block release; malformed or missing versions fail clearly; conflicting existing tags do not publish a release; unavailable credentials or platform APIs fail without exposing secrets or reporting success.
- **Boundaries and regressions:** patch increment and version rollover according to the project’s scheme; main versus non-main and pull-request triggers; duplicate event delivery; job retry; concurrent main commits; release-job recursion; existing package and application behavior.
- **Release safety:** validate trigger filters, permissions, version ordering, tag target, release notes, idempotency, and that failed validation never creates a release.
- **Metadata safety:** verify documentation and ignore-file edits match actual repository content and do not remove existing entries or hide required source or artifacts.

Use local validation, workflow linters, platform dry-run tools, or isolated fixtures when available. Mock external release APIs and credentials during tests. Never point tests at a live release destination. Do not add meaningless tests or weaken existing checks to get a green result.

Run the commands that are supported by the repository, such as workflow syntax validation, targeted tests, linting, type checking, builds, and the existing test suite. Report only commands actually executed and their actual results. If a check cannot run, state why and mark it `NOT RUN` or `NOT VERIFIED`. Repository-local checks do not prove remote workflow execution, secret configuration, branch protection, hosted release creation, or production deployment.

## Acceptance criteria

The implementation is complete when:

1. The pipeline uses the detected platform and repository-supported commands, and runs relevant automated checks on proposed changes and the primary branch.
2. Required checks and release validation pass before any tag or release is published.
3. The released artifact, version metadata, source commit, changelog, and tag identify the same version and source.
4. Each distinct successful `origin/main` commit produces exactly one hosted release with a unique, correctly ordered version tag. Retries or duplicate events do not create duplicate releases.
5. Failed builds, invalid versions, and conflicting tags cannot produce a release.
6. Version and documentation updates follow repository conventions. Contributor and ignore files are updated or created only when justified by repository evidence.
7. Credentials are not committed or exposed to untrusted jobs, and release permissions are limited to the jobs that need them.
8. The process does not introduce unnecessary manual gates, dependencies, services, or deployment targets.
9. Relevant tests and validators pass, or each unrun check and remaining external setup requirement is explicitly reported.
10. Existing unrelated working-tree changes and application behavior are preserved.

## Working constraints

- Make changes directly in the repository when file modification is available. Do not return pseudocode or disconnected examples.
- Keep the implementation focused. Avoid unrelated refactoring, broad cleanup, or generated-file churn.
- Do not commit, push, publish a release, modify remote settings, or deploy during this task. Implement and locally verify the automation that will perform those actions on future authorized events.
- State material assumptions and blockers. Ask a question only if repository evidence cannot resolve a fact that prevents a safe implementation.
- Reason through the work step by step internally. Report concise evidence and decisions rather than private chain-of-thought.
- Do not use em-dashes in any generated content, documentation, comments, test descriptions, summaries, or other written output.
- Never claim that a file was inspected, code was changed, a command ran, a test passed, or a remote action succeeded unless it actually did.

## Required final report

Finish with a concise report containing:

1. **Outcome:** What was implemented and whether the requested behavior is complete.
2. **Repository evidence and design:** Detected platform, existing release/version conventions, selected pipeline flow, and material assumptions.
3. **Root cause or design basis:** Verified design constraints or causes that informed the implementation.
4. **Files changed:** Each changed file and its purpose.
5. **Tests added or updated:** Positive, negative, boundary, regression, and release-safety coverage as applicable.
6. **Test matrix:** Include every acceptance criterion and material risk, using these columns:

   | Requirement or risk | Test level | Positive or negative path | Expected result | Verification status |
   |---|---|---|---|---|

7. **Verification results:** Commands executed and outcomes, failures and relevant details, checks not run and why, and what remains unverified.
8. **Risks and follow-ups:** Remaining platform configuration, secrets, permissions, branch-protection, deployment, or rollback requirements. Do not claim these were configured remotely unless verified. Express genuine unresolved or out-of-scope work as specific follow-up prompts. For each follow-up prompt, use `https://raw.githubusercontent.com/mytech-today-now/prompt-refined/refs/heads/main/highest-quality-most-effective-prompt-possible.md` as the post-processing template when its contents can be retrieved. If it cannot be retrieved, say the prompt was not post-processed and do not claim otherwise.

Keep the report concise while making implementation status and evidence clear. Before finishing, check that all acceptance criteria are addressed, the working tree contains no unrelated edits introduced by this task, and the final written output contains no em-dashes.
```