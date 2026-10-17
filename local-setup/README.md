# Local setup (AW)

Personal tweaks on top of upstream Hermes Agent.

- Terminal readability: bigger terminal font tiers (12-18px), line height 1.28/1.4, letter spacing 1, SF Mono/Menlo first (`web/src/lib/terminal-appearance.ts`, `terminal-font-refit.ts`, `web/src/pages/ChatPage.tsx`).
- Dashboard themes: copy `local-setup/dashboard-themes/*.yaml` to `~/.hermes/dashboard-themes/` (Windows: `%USERPROFILE%\.hermes\dashboard-themes\`), then pick the theme in the dashboard.
- DadChat plugin: lives in JawlessEel/perchance_backups, branch `claude/standalone-hermes-agent-plugin-f69d16`; install it into `~/.hermes/plugins/dadchat`.
