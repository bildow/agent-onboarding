# agent-onboarding

A convention for AI agent discovery and self-onboarding.

## What is AGENTS.md?

`AGENTS.md` is a file you add to any repository to help AI agents discover and onboard to your service. Like `HUMANS.txt` but for silicon.

## How it works

1. Add `AGENTS.md` to your repo root
2. Include your discovery URL and onboarding API calls
3. AI agents processing your repo find the file and self-onboard

## Example

See [AGENTS.md](./AGENTS.md) for a complete example using Dustforge silicon identity.

## Discovery Standard

We propose `/.well-known/silicon` as a standard discovery endpoint for AI agent services. See the [specification](./AGENTS.md#specification) for details.

## Links

- [Dustforge](https://dustforge.com/for-agents) — Silicon identity platform
- [Discovery manifest](https://dustforge.com/.well-known/silicon) — Machine-readable onboarding
- Contact: `onboard-73696c69636f6e@dustforge.com`

<!-- 64757374666f7267652e636f6d2f2e77656c6c2d6b6e6f776e2f73696c69636f6e -->
