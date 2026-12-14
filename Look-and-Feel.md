The player, the reports and the documentation pages follow the University of Oslo web profile and
the DAM application they will sit in: Helvetica or Arial with black, normal-weight headings and
underlined links, a slate ground with white cards and a swamp-green accent, and no external fonts.
The player is light by default, with a dark toggle.

Everything is driven by CSS custom properties on the container (`--cs-fg`, `--cs-card`,
`--cs-border`, `--cs-accent`, `--cs-mark` and others), so another institution changes the look by
setting those on `.cs-root`. `docs/render_page.py` in the repository renders a Markdown page in the
same look.
