# Case Navigator: new-computer handoff

This is a public-safe orientation note for someone opening Case Navigator on another computer. It transfers context, **not** permission to change product meaning, deploy, enable live AI, or use sensitive data.

## Which project to open

- Public repository: [Neverlost-AI/neverlost-case-navigator](https://github.com/Neverlost-AI/neverlost-case-navigator).
- The public repository is the source for the judge-facing application. Do not substitute an older development checkout or copy an entire computer folder over a fresh clone.
- This handoff was prepared from commit `25cedc03be5232a9cb785ffb61cbf021197b3e97`. Check the current branch, commit, and working-tree status on the new computer; later commits may supersede this note.
- The [README](../README.md) gives current setup, architecture, demo, and deployment instructions. [Project background](project-background.md) explains the design intent; the [synthetic-data notice](../SYNTHETIC-DATA-NOTICE.md) states the data and safety boundary.

## Reconstruct the working context

1. Clone the public repository and check its branch, commit, and working-tree status.
2. Read the README, project background, and synthetic-data notice before making changes.
3. Run `pnpm install --frozen-lockfile`, then `pnpm typecheck`, `pnpm lint`, `pnpm test`, and `pnpm build`. Report actual results; this note is not a substitute for verification on the new machine.
4. Use `pnpm dev` to inspect the deterministic/reference workflow. It needs no API key.
5. Confirm the intended work request and its authorized file boundary before modifying code or deployment settings. Historical chat requests are context, not standing authorization.

## Implementation map

| Concern | Starting point |
| --- | --- |
| Case, source, proposal, review, output, and provenance types | [`src/domain/contracts.ts`](../src/domain/contracts.ts) |
| Synthetic Maya case and six preserved sources | [`src/fixtures/maya/`](../src/fixtures/maya/) |
| In-memory case decisions and accepted state | [`src/services/in-memory-case-navigator.ts`](../src/services/in-memory-case-navigator.ts) |
| Browser workflow and client state | [`src/components/case-navigator-demo.tsx`](../src/components/case-navigator-demo.tsx), [`src/state/`](../src/state/) |
| Optional OpenAI proposal analysis and server route | [`src/ai/`](../src/ai/), [`src/app/api/ai/proposals/route.ts`](../src/app/api/ai/proposals/route.ts) |
| Deterministic output and trace | [`src/outputs/`](../src/outputs/), [`src/provenance/build-trace.ts`](../src/provenance/build-trace.ts) |
| Automated and unit/component tests | [`tests/`](../tests/) |

## Public/private boundary

Do not transfer `.env.local`, API keys, local deployment credentials, `node_modules`, build outputs, browser caches, or private Neverlost materials through the public repository. If any genuinely private context or uncommitted work must move, handle it separately through an appropriate secure channel after reviewing exactly what is being transferred. Do not paste secret values into a handoff note or chat.

The public application supports an optional live OpenAI proposal path, but the public portfolio mode is intended to run with `ENABLE_LIVE_AI=false` and without `OPENAI_API_KEY`. Enabling live AI, changing deployment configuration, or introducing real records requires a separate decision and scope. The experimental AI packet-draft route remains disabled.

## What this handoff does not establish

This note does not verify the current live website, prove that a later commit is accepted, or carry over local chat history. It does not authorize a new tranche or supersede the repository's code, README, or explicit human acceptance decisions. Check those sources and ask for the current work objective before proceeding.
