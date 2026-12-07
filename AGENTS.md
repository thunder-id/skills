# ThunderID Skills: Agent Instructions

This repository holds the agent skills and plugins that developers install to use ThunderID.

## Repository banner

The banner at the top of the `README.md`, `.github/assets/banners/repo-banner.png`, is rendered from the
design that every ThunderID repository shares. Its entry is in `.github/banners.json`.

To change it, follow the [repo-banner skill](https://github.com/thunder-id/thunderid/blob/main/.agent/skills/repo-banner/SKILL.md) in `thunder-id/thunderid`. Install it with
`npx skills add thunder-id/thunderid --skill repo-banner`, edit `.github/banners.json`, and render
again. Do not edit the PNG by hand.
