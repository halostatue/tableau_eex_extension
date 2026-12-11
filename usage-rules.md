# TableauEexExtension Usage Rules

TableauEexExtension is a Tableau extension that renders `.eex` templates to
static files (`robots.txt`, `humans.txt`, and similar) after the site is built.

## Core Behavior

The extension (key `:eex`, priority `400`) works in the `post_write` phase:

1. Finds every `**/*.eex` file under the configured `:dir`.
2. Renders each with `EEx.eval_string/2`, passing `token` and `config` as
   assigns.
3. Writes the result to Tableau's `out_dir`, at the same relative path with
   the trailing `.eex` removed. Missing parent directories are created.

`_eex/robots.txt.eex` becomes `<out_dir>/robots.txt`.
`_eex/well/known.json.eex` becomes `<out_dir>/well/known.json`.

## Configuration

```elixir
# config/config.exs
config :tableau, TableauEexExtension,
  enabled: true,
  dir: "_eex"
```

- `:enabled` (default `false`) - Must be set to `true`; the extension is off
  by default.
- `:dir` (default `"_eex"`) - Template directory, relative to the directory
  where the build runs.

Both keyword lists and maps are accepted. There is no required configuration.

## Template Assigns

- `@token` - The full Tableau token (including `@token.site`,
  `@token.extensions`, and so on).
- `@config` - The Tableau site config (`token.site.config`), such as
  `@config.url`, `@config.out_dir`, and `@config.env`.

No other assigns exist. Pages, posts, and frontmatter are reachable only
through `@token`.

```eex
# _eex/robots.txt.eex
User-agent: *
<%= if @config.env == :prod do %>
Allow: /
<% else %>
Disallow: /
<% end %>
Sitemap: <%= @config.url %>/sitemap.xml
```

## Decision Guide

**Use this extension when:**

- You need a non-HTML file with a little dynamic content (`robots.txt`,
  `humans.txt`, `security.txt`, a manifest, a redirects file)
- The content depends on site config or the token

**Use a normal Tableau page when:**

- The output should be in the sitemap, use layouts, or be reachable through
  Tableau's page graph
- The output is HTML or Markdown content

**Put the file in static assets instead when:**

- The content never changes. No rendering is needed.

## Common Gotchas

1. **Disabled by default** - Without `enabled: true`, nothing is rendered.

2. **Not in the page graph** - Output files are written directly. They do not
   appear in `token.site.pages`, in sitemaps, or in other extensions' output.

3. **Runs after the build is written** - It runs at `post_write`, so it
   overwrites any file already at the same output path. Earlier phases
   (`pre_build`, `pre_write`) never see these files.

4. **No HTML escaping** - Templates are plain `EEx`, not HEEx or a
   Phoenix-style engine. `<%= %>` inserts values verbatim. Escape values
   yourself if the output format needs it (XML, JSON, HTML).

5. **Only the final `.eex` is stripped** - `foo.txt.eex` becomes `foo.txt`.
   A file named `foo.eex` becomes `foo`, with no extension.

6. **Dotfiles and dot directories are skipped** - The lookup uses
   `Path.wildcard/1` with its default behavior, so `.well-known/security.txt.eex`
   is not found. Do not rely on templating files inside dot directories.

7. **Relative `:dir`** - A relative `:dir` is resolved against the current
   working directory at build time, not the config file.

8. **Failures are logged, not raised** - Any exception (a template syntax
   error, a missing assign key, a failed write) is logged with
   `Logger.error` and the extension returns `{:error, :fail}`. Files rendered
   before the failure remain on disk, and the original exception is not
   re-raised.

9. **Only two assigns** - Referencing any assign other than `@token` and
   `@config` (`@page`, `@posts`) raises at render time.

## Resources

- **[Hex Package](https://hex.pm/packages/tableau_eex_extension)** - Package
  on Hex.pm
- **[HexDocs](https://hexdocs.pm/tableau_eex_extension)** - Complete API
  documentation
- **[GitHub Repository](https://github.com/halostatue/tableau_eex_extension)** -
  Source code
- **[Tableau](https://hex.pm/packages/tableau)** - Static site generator
