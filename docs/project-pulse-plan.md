# Project Pulse implementation plan

## Summary and goal

Project Pulse is a lightweight, polished static dashboard that lets Mona's contributors quickly scan active projects, owners, statuses, recent activity, and priority or risk. The implementation goal is a runnable three-file app (`app/index.html`, `app/styles.css`, and `app/project-data.json`) plus `.vscode/launch.json`, with no build system or external backend required.

## Ordered implementation phases

1. **Define the implementation contract.** Confirm the repository brief and available agent roles. Establish the top-level `projects` JSON shape and the dashboard's required markup/hooks.
2. **Create dashboard content and data.** The Coder owns `app/project-data.json`, creates representative project records, and owns `app/index.html` structure and fetch/render behavior. The data file must contain a top-level `projects` array; each item requires `name`, `owner`, `status`, `recentActivity`, and `priority`.
3. **Create the visual design.** The Designer owns `app/styles.css` and defines polished cards, badges, priority cues, typography, spacing, responsive behavior, and deterministic `.dashboard` and `.project-card` hooks.
4. **Add launch support.** The Coder owns `.vscode/launch.json` and adds the **Run Project Pulse Dashboard** configuration, with a strict-JSON server command serving the `app/` directory and opening `http://localhost:<port>/index.html`.
5. **Integrate and verify.** The Coder and Orchestrator review the complete file set together, test the data/render path and launch behavior, and correct only issues within their assigned files.

## File assignments

- **`app/index.html` — Coder:** create semantic dashboard markup and load/render the top-level `projects` array from `app/project-data.json`. Use `.dashboard` and `.project-card` as stable hooks; keep behavior small and deterministic.
- **`app/styles.css` — Designer:** style `app/index.html` with a responsive layout, readable hierarchy, project cards, status badges, and priority/risk treatments. Do not modify HTML or JSON.
- **`app/project-data.json` — Coder:** provide strict JSON with a top-level `projects` array and complete records for name, owner, status, recentActivity, and priority.
- **`.vscode/launch.json` — Coder:** add strict JSON launch support; set `cwd` to `${workspaceFolder}/app`, serve `app/`, open `index.html`, and use a stable configuration name.

## Agent responsibilities

- **Designer:** define layout, information hierarchy, accessibility, interaction clarity, responsive behavior, visual consistency, and validation recommendations. Stay within `app/styles.css`; report tradeoffs and touched files.
- **Coder:** implement `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`; keep code explicit and testable, surface data/loading errors clearly, and validate all assigned files.
- **Orchestrator:** coordinate the phases, enforce file ownership, and verify integration without implementing or overlapping specialist files.
- **Planner:** supplies this plan and identifies ordered work, dependencies, parallel boundaries, edge cases, and validation expectations.

## dependencies

- `app/index.html` depends on the `projects` array and field names from `app/project-data.json`.
- `app/styles.css` depends on the final HTML selectors, especially `.dashboard` and `.project-card`, and should begin only after the markup contract is agreed.
- `.vscode/launch.json` depends on `app/index.html` existing and must serve from the `app/` directory.
- Integration validation depends on all four assigned files being present and internally consistent.

## parallel work

- After the JSON shape and HTML/CSS hooks are agreed, the Coder may create `app/project-data.json` and `app/index.html` while the Designer creates `app/styles.css`; their file scopes do not overlap.
- `.vscode/launch.json` may be prepared in parallel with HTML/CSS work only if phase 4 does not wait on visual results.

## Sequential work decisions

- Complete the data and markup contract before parallel implementation; do not let Designer or Coder invent incompatible field or class names.
- Complete `app/index.html`, `app/project-data.json`, and `app/styles.css` before launch validation and final integration review.
- Keep launch validation after `.vscode/launch.json` is complete and the app files exist.

## Edge cases

- Handle a missing or malformed fetch response without leaving a blank or misleading dashboard; show a concise, actionable error state.
- Support an empty `projects` array with an explicit empty state.
- Preserve readability for long project names, owner names, and activity text.
- Cover narrow screens and wide screens; avoid horizontal overflow and maintain visible focus.
- Use text plus color for status and priority because badges must not rely on color alone.
- Gracefully handle status/priority values not known in advance by using neutral styling rather than dropping data.
- Ensure launch opens `index.html`, not a server directory listing.

## Validation expectations

- Confirm `app/project-data.json` is strict JSON, has `projects` as a top-level array, and every project includes all five required fields.
- Confirm `app/index.html` renders project cards and state handling when opened through the launch configuration.
- Confirm `app/styles.css` includes `.dashboard` and `.project-card`, readable spacing, status/priority cues, and responsive behavior.
- Confirm `.vscode/launch.json` is strict JSON and launches the **Run Project Pulse Dashboard** configuration with `${workspaceFolder}/app` as `cwd`.
- Verify the launch URL opens `index.html` and the dashboard—not a directory listing—on desktop and narrow viewport sizes.
- Check that no file was staged or committed and make no push.
