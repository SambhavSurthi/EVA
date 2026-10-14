# docs/user-guide — Step-by-Step User Docs

End-user procedures with exact click paths. Assume a non-developer on Windows 10/11.

**Conventions:** every guide lists prerequisites, then numbered steps with
`Where to go → what to click → what to paste`, then verification + troubleshooting. Screenshots are
optional; exact names/paths are mandatory. Never include real secrets/keys.

| Guide                      | Status                                                                                             |
| -------------------------- | -------------------------------------------------------------------------------------------------- |
| `first-run.md` (TBD)       | First-run wizard: AI mode, keys, mic/speakers, hotkey, privacy, access mode, first task            |
| `oauth-google.md` (TBD)    | Google Cloud OAuth for Gmail/Calendar connectors: project → consent → client → scopes → paste-back |
| `mcp-add.md` (TBD)         | Adding an MCP server (UI, `mcpServers` JSON, catalog, voice) + permission review                   |
| `skill-authoring.md` (TBD) | Creating/installing a skill (wizard, voice, ZIP/Git/catalog) + sandbox review                      |

Copy [`TEMPLATE.md`](./TEMPLATE.md) for new guides. Guides ship in the PRD Gate-10 docs bundle.
