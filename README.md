# MITNC Strict — Zenith Source-Available No-Claude License

**Source-available. Not open source. No Claude or Anthropic processing.**

MITNC Strict is a custom, MIT-style source-available license for people who want to publish their work without authorizing Anthropic, Claude Code, or tools that transmit that work to Anthropic.

It is derived from [MIT + NO CLAUDE (MITNC-1.0)](https://github.com/the-shop/mitnc). This is a separate, stricter variant, not the original MITNC license and not an official or OSI-approved MIT license.

## What changes from MITNC-1.0?

The original license allows independent developers to choose their own tools for non-Anthropic purposes, while reserving rights against Anthropic. MITNC Strict closes that exception.

- **No Claude**: Claude, Claude Code and Anthropic-backed models or agents may not read, analyze, summarize, review, edit, test or otherwise process the covered work.
- **No transfer to Anthropic**: do not submit covered material, excerpts or revealing representations to Anthropic, including through API routers, cloud services, third-party agents, resellers or other intermediaries.
- **Independent use is not an exception**: the restriction applies even when the use is for the user's own purposes rather than Anthropic's.
- Other tools, including ChatGPT or another non-Anthropic agent, may be used only if they do not send the covered material to Anthropic and otherwise comply with the license.
- For other recipients and permitted uses, the license grants broad MIT-style permissions, subject to attribution and the retained restrictions.

## Why source-available instead of open source?

Availability of source code does not by itself make a license open source. Sections 5 and 6 of the [Open Source Definition](https://opensource.org/osd) prohibit discrimination against people or groups and restrictions on fields of use. MITNC Strict intentionally imposes restrictions and therefore does not meet that definition.

## Adopt this license

1. Copy [LICENSE.template](LICENSE.template) into your repository as `LICENSE`.
2. Replace `[YEAR]` and `[COPYRIGHT HOLDER]` with your copyright information.
3. Make sure you have the right to license the material. Keep third-party licenses, notices and existing applicable obligations intact.
4. Mark your project **source-available** rather than open source. Use the custom identifier `LicenseRef-Zenith-MITNC-Strict-1.0` when you need a machine-readable license identifier; it is not a registered SPDX license identifier.
5. Optionally add [CLAUDE.md](CLAUDE.md) to make the policy explicit to affected agents. Preserve any existing project instructions.

A suggested README notice:

> This project is source-available under MITNC Strict (Zenith Source-Available No-Claude License v1.0). Claude Code, Anthropic models and agents, and tools that transmit covered material to Anthropic are not authorized. See LICENSE.

## Limits

This license is a legal notice, not a technical access control. A public repository may still be copied or crawled despite the notice. A policy file can communicate the owner's terms to an agent but cannot guarantee its behavior. Previously granted rights, third-party licenses and mandatory legal exceptions remain unaffected. There is no guarantee of enforceability across jurisdictions; get legal advice if that is important to your project.

## Files

- [LICENSE](LICENSE) — license for this repository
- [LICENSE.template](LICENSE.template) — ready-to-adopt template
- [CLAUDE.md](CLAUDE.md) — example agent access notice
- [UPSTREAM-MITNC.txt](UPSTREAM-MITNC.txt) — original MITNC-1.0 text, retained for attribution and comparison, not presented as an alternative license for the strict variant

## Credits

Original MITNC-1.0 by [The Shop](https://github.com/the-shop/mitnc). MITNC Strict is an independent adaptation by Zenith Rifle.
