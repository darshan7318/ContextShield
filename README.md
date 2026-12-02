# ContextShield
![ContextShield](assets/logo.svg)

**Inspect content. Protect context.**

Free closed-source offline heuristic content auditor for Windows x64. No separate .NET installation required. [Releases](https://github.com/darshan7318/ContextShield/releases) will contain binaries once published. Extract the complete archive.

CLI: `ContextShield.exe scan <path>`, `ContextShield.exe approve <file> <baseline>`, `ContextShield.exe compare <file> <baseline>`. Compare exits 0 unchanged, 1 changed, 2 error. Scan exits 0 on completion even with findings, 2 on error.

Supports UTF-8 txt, md, json, jsonc, html, xml, yaml, yml, csv. Maximum 1 MiB per file, 16 file attempts per directory scan, 1000 entries, 200 findings per file. No PDF, Office, live MCP or OCR. DPAPI baselines bind individual files to user and path. Reports include filenames and hashes. Unsigned heuristic preview; automated tests passed, interactive clean-machine testing pending. See license and bundled notices.