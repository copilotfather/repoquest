# RepoQuest

**Understand a repository by solving it.** RepoQuest turns a public GitHub project into a small, file-backed learning route: understand its purpose, follow its startup path, and find how it checks its own work.

Paste a repository URL. RepoQuest reads its metadata, README, and file tree, then builds three short missions from files that actually exist in that repository. Open a mission to inspect its source file. Mark it complete to save progress in your browser.

## Try it

**[Open RepoQuest](https://copilotfather.github.io/repoquest/)**

Or download this repository and open `index.html` in a modern browser. No build step, account, API key, backend, or dependency install is needed.

## What makes it different

Most tutorials start with a toy project. RepoQuest starts with a project you already care about. Its route is generated from the repository's actual README, manifest, entry point, test files, and CI configuration. It uses transparent heuristics, not an AI-generated summary, so every prompt points back to inspectable source.

## How to use it

1. Paste a public GitHub URL, such as `https://github.com/expressjs/express`.
2. Read the repository map and open the first mission.
3. Inspect the linked source file and answer the prompt for yourself.
4. Mark the mission complete. Progress stays in this browser, per repository.

## Privacy and limits

- RepoQuest only requests public repository data from the GitHub REST API.
- It does not send code to an AI service or store progress on a server.
- Progress is stored in browser `localStorage` on this device.
- GitHub applies anonymous API rate limits. Large or private repositories may not load fully.
- Mission selection uses simple file-name and extension heuristics; it is a learning aid, not a full static analyzer.

## Development

The app is a single static `index.html` with no build tooling. Edit it and refresh the browser. GitHub Pages deploys the root directory on every push to `main`.

## Русский

RepoQuest помогает разобраться в незнакомом GitHub‑проекте через три короткие миссии: понять цель, проследить запуск, найти тесты или проверки. Маршрут строится по реальным файлам репозитория; ответы ИИ не выдумываются. Вставь ссылку на публичный репозиторий или открой `index.html`.

## License

MIT. See [LICENSE](LICENSE).
