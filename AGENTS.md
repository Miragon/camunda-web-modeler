# AGENTS.md

A published React component that embeds the bpmn.io BPMN and DMN modelers with the Camunda 7 properties panel.

Read `CONTRIBUTING.md` for the setup and all scripts.

- **Verify gate:** `yarn lint && yarn format:check && yarn typecheck && yarn test && yarn build && yarn lint:package`
- **Changes to the editor or the examples:** also run `yarn test:e2e`.
- **Support React 18 and 19.** The dev dependencies stay on 18, the oldest supported version; CI repeats the checks with 19.
- **Code in `README.md` and `docs/` is type-checked** by `yarn typecheck`. Update it together with the API.
- **A breaking change** needs a section in `MIGRATION.md` and a `!` in the PR title.
- **Branch from `develop`** and target it with pull requests.
