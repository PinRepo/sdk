# Product: PinRepo SDK

> Plans are checked against this file; the product-owner reads it first.

## What it is
Build, preview and lint PinRepo card templates locally.

## Who it is for
First, the PinRepo team building the 3 launch templates (Ledger, Case file, Showcase grid). Later, outside template designers (Community and Select tiers), once PinRepo has 1,000 active embeds. See the product repo's ADR 0002.

## The problem
"I can't see what my template looks like with real-shaped data, and I only find out it breaks the rules when review rejects it."

## Non-goals
No access to real GitHub data or PinRepo accounts. No hosting. Contains nothing about how PinRepo fetches or protects data. Public and MIT-licensed, to attract designers; the product itself stays closed source.

## What success looks like
A designer goes from `init` to a template that passes lint on all fixtures in under an hour.

## How people get it
A CLI published to npm once public . Package format and `repo@1` contract: see the product repo's `docs/spec/04-template-system.md`.

## Companion website
Product: PinRepo/app (private). Site: PinRepo/site (private).

