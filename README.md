# RepoQuest

**Understand a codebase through small, practical missions.** Paste a public GitHub URL to get a map of key files and a guided route through the project's purpose, startup path, and checks.

## Try it

**[Open the live app](https://copilotfather.github.io/repoquest/)**

You can also download this repository and open `index.html` in a modern browser. No build step, account, API key, backend, or dependency install is needed.

## How it works

RepoQuest reads repository metadata, the README, and the file tree. It uses visible file-name rules to select a manifest, entry point, tests, and CI configuration. Each mission links to a source file and gives you a focused question to investigate.

1. Enter a public GitHub URL, such as `https://github.com/expressjs/express`.
2. Review the file map and open a mission.
3. Inspect the linked source and answer the prompt.
4. Mark the mission complete. Progress is saved per repository in your browser.

## Privacy and limits

- The app requests public repository data from the GitHub REST API.
- Source code is not sent to an AI service.
- Mission progress stays in this browser's `localStorage`.
- Anonymous GitHub API rate limits apply.
- File selection uses simple name and extension rules. Large repositories can have incomplete maps.

## Development

The app is a single static `index.html` with no build tooling. Edit the file and refresh the browser. GitHub Pages deploys the root directory on every push to `main`.

## License

MIT. See [LICENSE](LICENSE).
