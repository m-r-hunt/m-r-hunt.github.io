---
layout: post
title: "Roguelike History"
date: 2026-12-16 06:00:00 +0000
categories: gamedev
---

I've been working on a Roguelike, very early stages, just to stretch my coding muscles. No AI, all hand coded, gotta keep my eye in.

_AI Usage Disclosure: I had the AI to generate me the SVG diagram in this post based on a description. AI had no other input into the content of this post._

I've made quite a few roguelikes, and I wanted to come up with something technically stretching. I decided that I want to implement an unlimited history with the ability to rewind time to any point, and choose a new action creating "branching" timelines that you would then be able to jump around.

<div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 290" width="100%" role="img" aria-labelledby="state-chain-title" font-family="Helvetica Neue, Helvetica, Arial, sans-serif" font-size="13" text-anchor="middle">
  <title id="state-chain-title">A chain of actions leading from an initial state to the current state, with a branch leading to an alternate current state</title>
  <defs>
    <marker id="state-chain-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0 0 L10 5 L0 10 z" fill="#424242"/>
    </marker>
  </defs>
  <!-- Actions (arrows) -->
  <g stroke="#424242" stroke-width="1.5" fill="none" marker-end="url(#state-chain-arrow)">
    <path d="M103 80 H185"/>
    <path d="M273 80 H355"/>
    <path d="M443 80 H538"/>
    <path d="M602 80 H690"/>
    <path d="M262 109 L366 200" stroke-dasharray="5 4"/>
    <path d="M443 230 H538" stroke-dasharray="5 4"/>
    <path d="M602 230 H690" stroke-dasharray="5 4"/>
  </g>
  <!-- Action labels -->
  <g fill="#424242">
    <text x="144" y="70">Action 1</text>
    <text x="314" y="70">Action 2</text>
    <text x="490" y="70">Action 3</text>
    <text x="645" y="70">Action N</text>
    <text x="298" y="174" text-anchor="end">Action 2b</text>
    <text x="490" y="220">Action 3b</text>
    <text x="645" y="220">Action M</text>
  </g>
  <!-- States (bubbles) -->
  <g fill="#fdfdfd" stroke="#424242" stroke-width="1.5">
    <circle cx="60" cy="80" r="42" fill="#e8e8e8"/>
    <circle cx="230" cy="80" r="42"/>
    <circle cx="400" cy="80" r="42"/>
    <circle cx="735" cy="80" r="42" fill="#2a7ae2" stroke="#2a7ae2"/>
    <circle cx="400" cy="230" r="42" stroke-dasharray="5 4"/>
    <circle cx="735" cy="230" r="42" fill="#e3eefc" stroke="#2a7ae2" stroke-dasharray="5 4"/>
  </g>
  <!-- "..." -->
  <g fill="#424242">
    <circle cx="558" cy="80" r="3"/><circle cx="570" cy="80" r="3"/><circle cx="582" cy="80" r="3"/>
    <circle cx="558" cy="230" r="3"/><circle cx="570" cy="230" r="3"/><circle cx="582" cy="230" r="3"/>
  </g>
  <!-- State labels -->
  <g fill="#111">
    <text x="60" y="76">Initial<tspan x="60" dy="16">state</tspan></text>
    <text x="230" y="84">State 1</text>
    <text x="400" y="84">State 2</text>
    <text x="735" y="76" fill="#fff">Current<tspan x="735" dy="16">state</tspan></text>
    <text x="400" y="234">State 2b</text>
    <text x="735" y="218">Alternate<tspan x="735" dy="16">current</tspan><tspan x="735" dy="16">state</tspan></text>
  </g>
</svg>
</div>

After thinking about it I came up with the following performance requirements:

- Can run on a reasonable desktop PC and I don't think anyone will be able to play long enough to exhaust memory. To put some numbers on it, let's say 100,000 player actions should consume at most 1GB of memory.
- Can rewind time "instantly". Rewinding to a recent point should be instant enough to fit in a 60 fps frame. Rewinding to anywhere in history can allow for a longer hitch but not more than say 2s. Long enough to notice but not long enough to question if the game has crashed.

## Ideas

### Idea 1 - Keep all states

Simple enough, just retain every game state visited.

**Implementation Difficulty** - Trivial

**Memory Usage** - Highest

**CPU Usage** - Lowest, to revisit any point in history

### Idea 2 - Just keep inputs

We keep a list (well, tree) of just the player's inputs, the initial state and the current state. To rewind time, start from the initial state and reapply inputs until you get to the desired state.

**Implementation Difficulty** - Easy, just need to keep updates deterministic

**Memory Usage** - Very Low

**CPU Usage** - High, especially for recent states where you have to reapply almost every input

### Idea 2.5 - That but with snapshots

As previous, but include periodic full state snapshots. Then you only have to reapply inputs from the most recent snapshot before you want to get to.

**Implementation Difficulty** - Slightly harder but still easy

**Memory Usage** - Low but manageable, can be dynamically adapted with varying snapshot policy

**CPU Usage** - Low with enough snapshots. Recent states can be covered with dense snapshots to keep them fast, older history can have sparse snapshots

### Idea 3 - State deltas

Keep a state delta representation that can be applied forward or backwards

**Implementation Difficulty** - Very hard

**Memory Usage** - Low but higher than Idea #2

**CPU Usage** - High for the "middle" of history, recent history is low as we can work backwards from present

### Idea 3.5 - That but with snapshots

Again we could improve this with periodic full snapshots. More memory, more complexity, very good **CPU Usage** for any point in history

**Implementation Difficulty** - Even more Very hard

**Memory Usage** - Higher, again can be managed

**CPU Usage** - Low

### Idea 4 - Structural Sharing/Copy on Write State

Similar to Idea#1 but we compress history by exploiting the fact that states don't change once written in to history. We can use structural sharing so that between states where nothing changes, they share data, and only data that changes needs to be copied and modified

**Implementation Difficulty** - Moderate

**Memory Usage** - Moderately high

**CPU Usage** - Low, almost as Idea#1

## Conclusion

On balance I think Idea#2.5 gives the best tradeoffs. I was in love with Idea#4 for a while, inspired by Clojure's immutable data structures, but I think that the **Memory Usage** will grow too much with time.

Some guesstimation of **Memory Usage** in this case:

For the player's inputs, I can imagine this kind of structure

```
16 bits - Action Type  - E.g. "throw item"
16 bits - Parameter #1 - E.g. item index to throw
16 bits - Parameter #2 - E.g. throw x coordinate (relative to player)
16 bits - Parameter #3 - E.g. throw y coordinate (relative to player)
```

16 bits gives a large enough range on each of these values, and could the bytes could be redistributed for specific actions if necessary. That's 8 bytes, so for 100000 actions we're looking at about 0.8MB, which is extremely fine.

For the game state snapshots it's definitely a rougher estimate. Let's say 1000 entities, 256 bytes each. Not storing full maps but deltas away from the generated state which we can reconstitute on demand, 1000 deltas of 16 bytes each. That gives about 0.25MB. Let's round that way up to 1MB each. Then we can store ~1000 snapshots in our most-of-1GB remaining. So we can portion out, say, 50 most recent states + 950 distributed through out our 100000 move tree. So the most actions we'll have to reapply in a bad case is a bit more than 100. That should be acceptable.

A worst case would be if the player does something were were have to repeatedly re-run map generation like going up and down a staircase, so we have to regenerate a map 100 times during a replay. That might get slow, but that's quite a pathological case.

Overall I think this idea is a goer.
