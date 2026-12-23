# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **The `maloja-startos` npm dependency exists only for `uiHostId`/`uiPort`.** They are
  scalars, so nothing of Maloja's code reaches the built bundle — don't import a value object
  from it without checking what that pulls in.
