# Development

Development requirements: Node.js 24.14 or newer, npm, Git, and Docker Engine with Compose V2 for integration testing.

```bash
npm install
npm run dev
```

The frontend runs at <http://localhost:5000> and the backend at <http://localhost:5001>. You can run `npm run dev:frontend` and `npm run dev:backend` separately. Before submitting a change, run:

```bash
npm run lint
npm run check-ts
npm run build:frontend
npm test
```

See [CONTRIBUTING.md](https://github.com/one-zero-eight/dockgeek/blob/master/CONTRIBUTING.md) for code style, project layout, pull request guidance, and manual test expectations. Report security issues using [private security advisories](https://github.com/one-zero-eight/dockgeek/security/advisories/new), not public issues.
