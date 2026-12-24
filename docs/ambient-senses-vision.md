# Vision: ambient senses (parked)

**Parked.** Nobody is building this, and nothing here is a promise. It is an
idea for a future sibling app that reuses this repository's desktop shell. It
came from an earlier desktop project, now archived, and was kept in
[#47](https://github.com/wazootech/wiki-desktop/issues/47) from 2026-10-10.

## The idea

The app sees your screen and hears your meetings, then turns those moments into
a local knowledge graph that agents can query.

Clicky captures what you see. Cluely and Granola capture what you hear. When we
looked in 2026, they stopped at an answer or a note. Here the graph is the
result.

## Parts

1. **Capture:** screen and system audio on macOS and Windows. Only on a hotkey
   or a detected meeting, and local first.
1. **See:** a hotkey takes a screenshot, a model explains it, and an overlay
   points at things. Screenshots are never stored.
1. **Hear:** live transcription and help during a call. Speech recognition is
   local, with a cloud option you turn on.
   [#9](https://github.com/wazootech/wiki-desktop/issues/9) already covers this.
1. **Remember:** each event becomes RDF in a local Worlds store, with inference
   when you query.
1. **Act:** a local MCP server lets any agent ask the graph.

A demo that would prove it: you finish a pricing call with Alex, then ask your
coding agent "what did I promise Alex?", and the graph answers.

## Building blocks

- **Shell:** this app. It already runs on `deno desktop`, with one command
  registry.
- **Storage:**
  [`@wazootech/worlds-sdk`](https://github.com/wazootech/worlds-sdk-ts) with its
  SQLite store. The libSQL and IndexedDB stores in the first plan are
  [parked](https://github.com/wazootech/worlds-sdk-ts/blob/main/ARCHITECTURE.md#parked-backends).
- **Queries:**
  [`@wazootech/sparql-engine`](https://github.com/wazootech/sparql-engine).
- **Inference:** [`@wazootech/reasoner`](https://github.com/wazootech/reasoner).
- **Agent tools:** `@wazootech/tools`.

## Proposed design rules

All seven are open. Confirm, change or drop each one before drawing a window.

- **D1: The tray shows live status**, such as running, blocked or done. It never
  becomes a command menu.
- **D2: Live items are grouped by session**, one row per job. If the list needs
  a search box, it is no longer live.
- **D3: The window is for history.** People move by time and by entity, not by
  file. The graph view is
  [#34](https://github.com/wazootech/wiki-desktop/issues/34).
- **D4: The overlay and the in-call panel stay small.** The overlay points at
  one thing. Neither repeats the tray's status.
- **D5: Show where each fact came from.** For any edge, a person can answer "did
  I say that, or did it infer it?" without leaving the app.
- **D6: Show how long a capture lives:** in memory, then an event, then graph
  data, then long-term memory. People can set how long events are kept.
- **D7: Build on this app's shell** instead of starting again.

## Possible order

1. Shell test: tray, overlay, in-call panel and `wazoo://` links.
1. Screen capture with the overlay.
1. Audio, transcription and in-call help.
1. Meeting briefs, notes and action items.
1. The MCP server and a page that explains privacy.

## Open questions

- Is a session the right unit, or a source such as calendar or screen?
- What shows live status when the window is closed?
- Does one app own capture, or do this and #9 each have their own?
- Can the reasoner report, for each inferred fact, the rule and the facts behind
  it? D5 needs that.
- Which calendars, which speech recognition, and what happens to the overlay
  when you share your screen?
