# go-onboard

> Interactive guide for engineers picking up Go — works for Java/Spring devs and for anyone new to the language.

**Live demo:** https://YOUR-USERNAME.github.io/go-onboard/

A single-file, zero-dependency HTML page that teaches Go through 20 topics organized into two modules:

- **Basics** (12 topics) — Hello world, variables, structs, errors, slices & maps, interfaces, concurrency, generics, HTTP, JSON, dependency injection, testing.
- **Advanced** (8 topics) — Walks through converting a real Spring Boot microservice to Go: project layout, app bootstrap, REST controllers, service layer, repositories, config, a 24-row Spring → Go mapping table, and a 7-step migration playbook.

## Two modes

A toggle in the top-right switches between:

- **Java mode** — Side-by-side Java/Spring vs Go code samples with Java-centric explanations.
- **Plain mode** — Plain-English explanation cards above each Go sample. No prior language assumed.

The advanced module is Spring-specific and gracefully tells plain-mode users to switch.

## Why this exists

Built for a team transitioning from Java/Spring Boot to Go. The goal: one shareable link that gets a new joiner productive without forcing them through a 40-hour course or a stack of unrelated blog posts.

## Running it

It's one HTML file. Open `index.html` in a browser. That's it.

No build step, no dependencies installed locally — only [Google Fonts](https://fonts.google.com) loaded over CDN at runtime.

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Source: **Deploy from a branch**, branch: `main`, folder: `/ (root)`.
4. Save. After a minute or two it'll be live at `https://YOUR-USERNAME.github.io/go-onboard/`.

## Contributing

Spotted a wrong gotcha or want to add a topic? Open a PR. The `LESSONS` array near the top of the `<script>` block in `index.html` is where all content lives — each entry is a self-contained object.

Topic schema:

```js
{
  section: "basics" | "advanced",
  name: "Topic name",
  sub: "One-line subtitle",
  java: "Java/Spring code sample",
  plainIntro: "Plain-English intro shown in plain mode",
  go: "Go code sample",
  note: "Java-mode explanation",
  plainNote: "Plain-mode explanation",
  gotchas: [["Title", "Description"], ...],
  play: "Standalone Go code for the Go Playground button"
}
```

Special topic types:
- `isMap: true` + `rows: [[left, right], ...]` for translation tables.
- `isPlaybook: true` + `rows: [[step, description], ...]` for ordered playbooks.

## License

MIT — see [LICENSE](./LICENSE).

## Credits

Fonts: [JetBrains Mono](https://www.jetbrains.com/lp/mono/) and [Fraunces](https://fonts.google.com/specimen/Fraunces).
