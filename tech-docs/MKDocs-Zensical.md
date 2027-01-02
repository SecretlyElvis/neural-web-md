### Zensical vs MKDocs Project Setup  (02-Jan-2027)

https://zensical.org/docs/setup/basics/?utm_source=chatgpt.com#site_name-zensicaltoml

### Previous Content (30-Dec-2026)

Yes. The key Obsidian settings are:

1. Open `gallery/docs/` as the Obsidian vault.
2. Under **Settings → Files & Links**:
   - Disable **Use Wikilinks**.
   - Set **New link format** to **Relative path to file**.
   - Enable **Automatically update internal links**.
   - Set attachments to a predictable folder such as `images/`.
3. Use standard Markdown links and images:

```markdown
[Related project](../projects/example.md)

![Architecture diagram](images/architecture.png)
```

Avoid Obsidian-specific syntax such as:

```markdown
[[Other Page]]
![[diagram.png]]
```

Obsidian supports both Wikilinks and ordinary Markdown links, but MkDocs is most reliably compatible with standard Markdown links. [Obsidian Help](https://obsidian.md/help/links?utm_source=chatgpt.com)

Also avoid relying heavily on Obsidian-only features such as block references, Dataview, embedded notes and Obsidian callout syntax. Basic Markdown, headings, tables, code blocks, images, links and ordinary HTML are safe choices. [Obsidian Help](https://obsidian.md/help/obsidian-flavored-markdown?utm_source=chatgpt.com)

For the workflow:

```bash
cd gallery
mkdocs serve

-or-

zensical serve
```

Then, when ready to publish:

```bash
mkdocs build --clean

-or-

zensical build
```

The generated site will be placed in:

```text
publish/gallery/
```

## Homepage update

I added:

- Dark teal wireframe cubes and a pyramid
- Dark faces with cyan edge highlights
- More dimensional background decoration
- A standalone cropped vector symbol
- A glass-style cyan treatment
- Simulated extrusion using layered depth shadows
- Specular edge lighting and glow

The homepage now uses:

:chatgpt-content-reference{index="3"}[homepage/index.html](sandbox:/Users/auldd/Documents/Codex/Website-Refresh/homepage/index.html)

:chatgpt-content-reference{index="4"}[homepage/styles.css](sandbox:/Users/auldd/Documents/Codex/Website-Refresh/homepage/styles.css)

The new symbol assets are:

:chatgpt-content-reference{index="5"}[pure-symbol.svg](sandbox:/Users/auldd/Documents/Codex/Website-Refresh/homepage/assets/pure-symbol.svg)

:chatgpt-content-reference{index="6"}[pure-symbol-glass.svg](sandbox:/Users/auldd/Documents/Codex/Website-Refresh/homepage/assets/pure-symbol-glass.svg)

The rendering remains a static SVG—no WebGL, JavaScript or live 3D object—so it should stay fast and secure while looking substantially more integrated with the Tron-style environment.
