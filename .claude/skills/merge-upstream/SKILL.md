---
name: merge-upstream
description: Merge new upstream SonarSource sonarlint-language-server tags into Riverside OpenEdge-<major>.<minor> branches, set the SLCore version and the project version to <major>.<minor>.99001, then list what to test. Use when asked to merge, integrate or upgrade to an upstream sonarlint-language-server tag or release.
argument-hint: "[upstream-tag]"
---

# Merging new upstream releases

Upstream tag to merge: `$ARGUMENTS`

If a tag is given, merge only that one. If empty, do this for each upstream tag (newer than the latest `OpenEdge-x.y` branch) that has not been merged yet. **Never push** unless explicitly asked.

1. `git fetch upstream --tags`, then list tags with `git tag --sort=v:refname`.
   - Only one branch per `x.y`: when several patch tags exist (`6.0.0`, `6.0.1`, `6.0.2`), merge only the latest one.
2. Create the branch from the previous OpenEdge branch:
   `git checkout -b OpenEdge-x.y OpenEdge-<previous>`
3. Merge the tag: `git merge --no-ff --no-edit <tag>` (message: `Merge tag '<tag>' into OpenEdge-x.y`).
4. Resolve conflicts:
   - `pom.xml` project `<version>` and `<sonarlint.core.version>`: take the tag's side (e.g. `x.y-SNAPSHOT`, upstream SLCore version). They are changed in the following commits.
   - Other upstream property changes (analyzer versions, removed properties...): take the tag's side.
   - Always keep the OpenEdge customizations:
     - `<sonar.oe.version>` property, `sonar-openedge-plugin` artifactItem (`sonaroe.jar`)
     - text and omnisharp artifactItems commented out
     - `<distributionManagement>` pointing to `nexus.rssw.eu`
   - `EnabledLanguages.java`: keep the fork side (only `OPENEDGE` / `OPENEDGE_DB` standalone, `CONNECTED_ADDITIONAL_LANGUAGES = EnumSet.noneOf(...)`), ignore upstream language additions.
   - Sanity check: `git diff <tag> --stat` should only show the usual OpenEdge delta (~24 files).
5. Commit `SLCore a.b.99001`: set `<sonarlint.core.version>` to `a.b.99001`, where `a.b` is the major.minor of the SLCore version used by the tag. Check that `../sonarlint-core` has branch `OpenEdge-a.b` with version `a.b.99001`.
6. Commit `Version x.y.99001`: set the project `<version>` to `x.y.99001` (also for patch tags: `6.0.2-SNAPSHOT` becomes `6.0.99001`).

Each of steps 5 and 6 is a separate commit that changes only one line of `pom.xml`.

7. Write the list of items to test in this version (one list per merged tag). Change nothing in the repository: the list goes in the final answer.
   - Collect the upstream changes with `git log --no-merges --oneline <previous-tag>..<tag>` and `git diff --stat <previous-tag> <tag>`. `<previous-tag>` is the upstream tag of the merge before this one: second line of `git log --first-parent --merges --grep='^Merge tag' -2 --format=%s`. Upstream PR numbers and `SLLS-` ticket ids are in the commit titles.
   - Read the diff of every commit that changes production code. Commit titles alone are not enough to say what to test.
   - Keep only what can affect the fork: OpenEdge analysis in VSCode, standalone and connected mode. The only client is `../sonarlint-vscode`.
   - Leave out:
     - analyzers and languages that the fork doesn't enable (java, javascript, php, python, C/C++ compile commands, C# / OmniSharp, notebooks...)
     - CI, test-only and build-only changes
     - features that the client doesn't use. Check for the request, notification or command in `../sonarlint-vscode` (mainly `src/lsp/protocol.ts`, `src/lsp/client.ts`, `src/extension.ts`), rather than guessing from the title. `../sonarlint-vscode` may not have the matching upstream tag merged yet: a feature with no caller there may be used by the next version, so list it as not assessed instead of leaving it out. Changes internal to the server (settings, bindings, caches, scopes...) have no direct caller: keep them if a feature used by the client depends on them.
   - Dependency updates: group them in one item, with the feature that exercises them. Give one its own item only if it is a major version or is likely to change behavior.
   - SLCore update: when step 5 changes `a.b`, add one item that refers to the test list of the `merge-upstream` skill in `../sonarlint-core` for that version. Don't redo that list here, but do test the code of this repository that was adapted to the new core.
   - Give extra attention to code that the fork customizes: files with conflicts in step 4, and the files of `git diff --stat <tag> HEAD -- src/main`. Mainly:
     - `SonarLintLanguageServer`, `OpenFilesCache`: analysis triggered on save and not on change
     - `OpenEdgeConfigCache`, `AnalysisHelper`: `sonar.oe.*` properties and source encoding read from the client (`getOpenEdgeConfig`), wait for the end of the compilation (`waitForOpenEdgeCompilation`)
     - `CommandManager`: `SonarLint.ABL.` command ids, `CABL: ` action prefix, quick fixes rejected if the document was modified since the analysis. Also look for new upstream commands without the `SonarLint.ABL.` prefix.
     - `SettingsManager`, `WorkspaceSettings`: `sonarlint-abl` settings namespace, `abl.completion.upperCase`, C# settings ignored. Also look for new upstream code with a hardcoded `sonarlint` namespace.
     - `RulesConfiguration`: rule keys stored with underscores instead of periods
     - `ModuleEventsProcessor`: no file is considered a test file
   - For each item, give: what to do, the expected result, and the source (commit or ticket). Sort by risk, highest first.
   - List separately the protocol changes that need a code change in `../sonarlint-vscode` (`SonarLintExtendedLanguageServer`, `SonarLintExtendedLanguageClient`: removed or changed method, new client request to implement), with the calling file.
   - End with these smoke tests, needed for every version:
     - the language server starts without error in the log, with the expected versions of the server and of SLCore
     - standalone analysis of an OpenEdge project: issues found on `.p`, `.w`, `.cls` and `.df` files when opening and when saving the file, rule description displayed
     - analysis of a file with non-ASCII characters in a non-UTF-8 project: issues at the right position
     - quick fix applied on a saved file, with and without `abl.completion.upperCase`
     - rule deactivated, then reactivated in the settings
     - connected mode: create a connection, bind an OpenEdge project, synchronize, check that issues and quality profile match the server
     - official SonarQube extension installed next to this one: no conflict on commands or settings
   - Finally, list in one line the changes that were left out and why, so that the selection can be checked. Say so if a change could not be assessed.
