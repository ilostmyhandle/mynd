# mynd

> Your memory across every AI.

A Chrome extension (Manifest V3) that gives you one memory across ChatGPT, Claude and Gemini, instead of a separate amnesiac assistant in every tab.

## The problem

I move between AI tools all day, and every new chat starts from zero. I keep re-pasting the same context: who I am, what I'm working on, how I like answers. Mynd is my attempt to fix that. One memory layer that follows me across every AI I use, local-first by default.

## What's in the repo

- **Capture layer** — content scripts that live inside chatgpt.com, claude.ai and gemini.google.com (`content/`) and watch conversations as they happen
- **Memory** — local storage and summarization (`memory/storage.js`, `memory/summarizer.js`), with an offscreen document for background processing
- **Popup** — the UI for browsing and managing what mynd remembers (`popup/`)
- **Backend** — Supabase edge functions for memory extraction and a billing path I was sketching with Lemon Squeezy (`supabase/`)
- **Build** — webpack, `npm run build`

## Status

Work in progress, paused since May 2026. The capture and storage layer exists; the recall-and-inject loop and the billing path don't yet. I'm keeping the repo public as-is, because an unfinished project with its story told beats a folder of code nobody understands.

## Why I built it

I'm a social media strategist and designer by trade, a builder by compulsion. This started as a personal itch, then turned into the most interesting problem I've played with: what does it mean for an AI to actually know you?

---

Michael Aririatu · [GitHub](https://github.com/ilostmyhandle) · [X](https://x.com/quantisol) · [Portfolio](https://ilostmyhandle.github.io/portfolio/)
