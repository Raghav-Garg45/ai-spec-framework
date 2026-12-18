# AI-Spec for Cursor teams

This archive is the source of a private Cursor marketplace with one plugin. Each developer can use its 14 explicitly invoked skills across workspaces. The eight always-applied rules include separate Git commit and push authorization, naming, compatibility, feature documentation, verification and patch reporting. Review the rules before enabling the plugin because they apply across projects for recipients.

## Central rollout

1. Extract this archive into a dedicated private source repository. Keep the hidden .cursor-plugin directory at the repository root. The top-level marketplace manifest points to the ai-spec folder. The plugin's own .cursor-plugin/plugin.json lives under that folder. Keep both manifests.
2. Review the package and use your team's ordinary source review process to publish it internally. No external services, executable hooks or packages are bundled.
3. A Cursor Teams or Enterprise admin opens the dashboard, selects Plugins & MCPs, then Team marketplaces and New marketplace. Import the repository URL. Inspect the parsed AI-Spec plugin, set access and save. For an existing marketplace use its add-plugins flow or add the plugin entry to the existing manifest while preserving other entries.
4. Choose Default On for automatic installation with opt-out. Use Default Off for individual opt-in. Required keeps the plugin installed. Installation policies govern availability. They do not enforce use of a specific development process.
5. Test in two unrelated workspaces using the checks below. Once verified, expand access to the rest of the team. For GitHub imports, enable Auto Refresh when available with the Cursor GitHub App, or refresh the marketplace manually after an approved version change.

## One-time install per developer

If local plugin imports are enabled, place the extracted ai-spec directory under ~/.cursor/plugins/local/ so the manifest is at ~/.cursor/plugins/local/ai-spec/.cursor-plugin/plugin.json. Reload Cursor, open Customize and verify the plugin appears. This route requires a local update on each machine when the plugin changes.

Avoid duplicate installations. A developer using a local pilot should remove that local plugin copy once the managed installation is available. For workspaces with the older project ZIP, compare its specific packaged rules and skills and retain any intentional project customizations. Preserve project specs, docs, active changes, local hooks and history.

## Acceptance test

- In project A, type / in Agent chat. Find and select spec-status from AI-Spec. Expect a read-only status result. A new project should show no active work.
- Select spec-init and request a summary of this project's build, tests and dependencies. Verify it writes only the relevant ai-spec/context/ files for that project.
- Use spec with “Plan a change to validate configuration before activation. Stop before editing application code.” Inspect the generated proposal, design, tasks and impact analysis.
- Open project B. Check that the same skill names are present. Its status should reflect only B. Verify that opening a workspace created no files.
- Ask a teammate to open A on a different machine. The teammate can see context and change files once you share those through the team's normal repository process. Plugin availability and project data sharing are separate.

## Scope and updates

The plugin embeds workflow instructions and template outlines directly in each relevant skill. A repository only needs its own project context, specs, changes, history and feature documentation. Initialization is optional for read-only discovery. One teammate can initialize each selected project and share the resulting project files through ordinary source review.

The package uses agent-led validation, reconciliation and archive procedures. The separate project kit's Python validator, locking and optional shell confirmation hook are outside this distribution. Keep any existing machine-generated sync receipts under their original procedure. The rule against automatic Git commits and pushes is an agent instruction. Do not treat it as a technical block on Git clients.

Each skill is self-contained. The template files are reference copies. When changing a shared procedure or template, update its embedded versions as well. Review the eight rules, increment the plugin version, refresh the marketplace and repeat the two-project check. To roll back, restore the previous reviewed package and refresh. To withdraw the integration, remove marketplace access and any local test installation. Project data stays with its repository.

## Official references

- [Plugin manifest and discovery](https://cursor.com/docs/plugins/building)
- [Marketplace administration and local testing](https://cursor.com/docs/plugins)
- [Installation policies](https://cursor.com/changelog/05-01-26)
