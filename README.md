# War and Peace reading companion

Mobile-first, offline-capable companion to the Louise and Aylmer Maude translation. Current content covers Book One through Chapter 11. No server, build step or API key.

## Reading position
Choose a chapter, mark it finished only once you've read it, or use Previous/Next. The position is stored locally on the device. All reference sections and search results are filtered to the earlier of the selected completed chapter and prepared coverage. Book One (28 chapters) is selectable; subsequent books will be added as reading advances. Moving ahead does not generate content or notify ChatGPT. Report new reading progress in the ChatGPT project to expand the material.

## Launch
GitHub Pages: main, /(root). Open the HTTPS site in Chrome, add to home screen and open online once before testing airplane mode.

## Maintenance
`chapter-content.json` is the active, chapter-gated source of truth. Follow `AGENTS.md` when expanding it. Legacy `content.json` is retained for older cached app versions only. Keep the service worker compatible with the active data. No future plot content or personal information.

## Roadmap
Interactive family trees, clickable cross-references, more chapter-specific recaps, and Android offline testing.