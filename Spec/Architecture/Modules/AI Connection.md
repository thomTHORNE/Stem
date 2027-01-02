# AI connection

The words used here are in the [Spec terms](../../Terms.md).

## Purpose

The door through which an AI reads and changes your boards. It speaks MCP, an open standard, so Stem isn't tied to one AI.

## Role

**It does**

- Offer what the core can do as tools an AI understands, such as reading a board or adding a card
- Explain in those tools how a board is meant to be used
- Tell the core which AI is asking, so its work is marked as contributed
- Tell the AI what happened, and why something was refused

**It doesn't**

- Have rules of its own. The core decides
- Hold a conversation or run an AI

## Place

Inside the [server](Server.md), where an AI in the cloud can reach it. It can also run on a computer, for an AI that works without a connection.

## Depends on

- **The core,** for everything it offers
- **MCP,** and how each AI app supports it. Both are outside Stem's control

## Affects

How well an AI works with a board. Unclear tools lead to wrong changes, even with every rule in place.

## If it fails

An AI can't reach your boards. You can go on working, and so can an AI on anything that isn't a board.

## Upkeep

Moderate. MCP and the AI apps change often. Tools need adjusting when an AI keeps misusing them.

## Risks

| Risk | Answer |
|---|---|
| A text on a board tells an AI to do something harmful | The AI can only do what the tools offer, and can't change what you wrote without you |
| Someone else gets in | Only an AI you signed in is let in, and you can end its access |
| An AI changes a lot at once | Every change can be undone. Limits are not yet specified |

## Not yet specified

Which tools it offers, and what an AI may see.
