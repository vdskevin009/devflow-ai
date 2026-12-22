# DevFlow AI

Turn a feature request into an editable Markdown brief with a user story, acceptance criteria, implementation tasks and a test plan. The Blazor WebAssembly app runs a deterministic C# template in your browser. It makes no AI model calls and needs no account or API key to create a brief.

[Try the app](https://vdskevin009.github.io/devflow-ai/) · [C# planner](src/Core/Planning.cs) · [Domain tests](tests/Core.Tests/Program.cs) · [CI runs](https://github.com/vdskevin009/devflow-ai/actions/workflows/ci.yml)

## Try a CSV export

In **Describe the feature**, enter the following request and select **Create requirements**.

| Field | Example |
| --- | --- |
| Feature title | Export CSV |
| What should it do? | Export filtered records to CSV |
| Who is it for? | an organizer |
| Constraints | Free only |

The planner checks the **description** for keywords. `export` or `csv` triggers the export rules. The word `filtered` also matches `filter`, so the brief includes search requirements. Here are three lines from **Requirements to review**.

> - Export the selected dataset with a header row and UTF-8 encoding.
> - Honor the current filters and document the exported columns.
> - Provide a clear-filters action and a no-results state.

Try removing “filtered” and generating the brief again. The export requirements stay and the search rules drop out. The planner also recognizes sign-in and notification requests through terms such as `login` and `remind`.

Treat the suggestions as a starting point. For example, replace a generic acceptance criterion with “Given eight records and a filter matching three, the downloaded CSV contains one header and exactly those three records.”

## Save or share a brief

- **Save draft** keeps up to 30 drafts in this browser profile. Saving under the same title replaces the previous draft. Browser storage can be cleared, and other apps on the same `github.io` origin can access it. Keep sensitive data out of drafts.
- **Download Markdown** saves the full brief as `requirements.md`.
- **Prepare GitHub draft** creates a link for the selected `owner/repository`. Check the destination and remove private text before opening it. **Review on GitHub** sends the title and body to GitHub in the URL. You submit the issue manually.

Prepare the link again after editing. For bodies longer than 4,500 characters, the link includes only the first 4,500 and a truncation notice. If the draft is truncated or your browser rejects the URL, paste the full downloaded Markdown into the issue before submitting.

## Run locally

Install the .NET SDK `11.0.101` pinned in [global.json](global.json). The web project uses [ASP.NET Core packages `11.0.1`](src/Web/Web.csproj). Upgrade and test the SDK and packages together.

```sh
dotnet run --project src/Web
```

From the repository root, run the executable test harness and publish a release build.

```sh
dotnet run --project tests/Core.Tests -c Release
dotnet publish src/Web -c Release -o artifacts/site
```

The harness uses `dotnet run` and exits with a nonzero status on a failed assertion. It covers CSV formula injection, authorization, reminders, URL encoding and input validation.

## Architecture and delivery

The [planner](src/Core/Planning.cs) validates the request, builds Markdown and encodes the GitHub draft URL. The [Blazor dashboard](src/Web/Dashboard.razor) handles editing and uses a [browser adapter](src/Web/wwwroot/app.js) for storage and downloads. The static app requires no application server, database or paid API. It includes no analytics or third-party scripts.

[GitHub Actions](.github/workflows/ci.yml) runs the domain tests and publishes the Blazor build on pull requests. It sets the `/devflow-ai/` base path before publishing so the offline asset hashes match the deployed files. Successful runs on `main` deploy to GitHub Pages.

- Set **Settings → Pages → Source** to **GitHub Actions**. To redeploy, choose **Actions → Build, test and deploy → Run workflow** and select `main`.
- To roll back, revert the problematic merge in a new pull request. Merging the revert triggers a fresh deployment.
- The service worker caches offline assets after the first successful load. Close all app tabs and reopen the site to activate a waiting update.

See the [architecture](docs/ARCHITECTURE.md), [requirements and proposed integrations](REQUIREMENTS.md), [Linux setup script](scripts/setup.sh) and [phone workflow](docs/PHONE-WORKFLOW.md).
