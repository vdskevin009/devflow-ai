# Using DevFlow AI on a phone

Open [DevFlow AI](https://vdskevin009.github.io/devflow-ai/) in your phone browser. Bookmark it or choose **Add to Home Screen**. Drafts stay in the browser profile where you saved them. Use **Download Markdown** to move a brief to another device or keep a copy before clearing browser storage.

## Optional setup for contributors

You can use [Codex Cloud](https://learn.chatgpt.com/docs/cloud) to work on the repository from a phone. The app itself runs independently of Codex.

1. Sign in to ChatGPT and open Codex on mobile, or choose **Work in → Cloud** in the browser. Access depends on your account.
2. Connect GitHub and select `vdskevin009/devflow-ai` or your fork. If the repository is missing, check which repositories the GitHub connection can access. Keep personal access tokens out of chat.
3. Choose an existing environment with the SDK in [global.json](../global.json), or configure one for the repository. Use `bash scripts/setup.sh` as the install script. Allow access to Microsoft downloads and NuGet during setup. If the script installs .NET in `$HOME/.dotnet`, add that directory to the task's `PATH` or invoke `$HOME/.dotnet/dotnet` directly.
4. Start a task in that environment. It can run while your computer is offline.

## Request a change

Adapt this request to the change you want.

> Read AGENTS.md and REQUIREMENTS.md. Implement [describe the change] on a feature branch. Preserve GitHub Pages hosting, existing local data and mobile layouts. Run the domain test harness and publish a release build. Open a pull request describing the behavior, checks and limitations. Leave it open for review and avoid paid services.

## Review and deploy

1. Open the pull request in GitHub Mobile or a browser. Review the summary and changed files. Request revisions in the cloud task if needed.
2. Confirm that **Build, test and deploy / build** passed on the latest commit. Resolve any failures before merging.
3. If you maintain the repository and approve the change, select **Squash and merge** and confirm. Use GitHub in the browser if the mobile app lacks that control.
4. Open [Actions](https://github.com/vdskevin009/devflow-ai/actions/workflows/ci.yml) and wait for the `main` run to build, test and deploy successfully.
5. Reopen the app. If an older version appears, close all app tabs and open the site again.

To redeploy the same version, choose **Actions → Build, test and deploy → Run workflow** and select `main`. To undo a change, open a revert pull request and repeat the review and deployment checks. Keep browser storage intact so you retain local drafts.

## Costs and privacy

The public project uses GitHub Pages and standard GitHub-hosted runners. Optional cloud tasks count toward your account's usage allowance. Keep private records, credentials and tokens out of source files, issues, pull requests and prompts.
