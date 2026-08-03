# Indigo Night

Dark indigo, editor-inspired Hugo theme for developer portfolios. A
skills taxonomy links roles and projects; includes dark/light mode, a
career journey graph, project filtering, and i18n.

**Demo:** https://lorainemg.github.io/

## Requirements

- Hugo **extended**, v0.148.0+
- Node.js — the theme styles with Tailwind CSS 4 via Hugo's
  `css.TailwindCSS`, which runs the Tailwind CLI from *your site's*
  `node_modules`:

  ```sh
  npm install -D tailwindcss @tailwindcss/cli
  ```

## Installation

### As a Hugo module (recommended)

Requires Go. In your site:

```sh
hugo mod init github.com/<you>/<your-site>
hugo mod get github.com/lorainemg/hugo-theme-indigo-night
```

```toml
# hugo.toml
[module]
  [[module.imports]]
    path = "github.com/lorainemg/hugo-theme-indigo-night"
```

### As a plain clone (no Go needed)

```sh
git clone https://github.com/lorainemg/hugo-theme-indigo-night themes/hugo-theme-indigo-night
```

```toml
# hugo.toml
theme = "hugo-theme-indigo-night"
```

## Required site configuration

The theme reads Tailwind's build stats from your project, so copy this
into your `hugo.toml` (see `exampleSite/hugo.toml` for a complete,
working config):

```toml
[taxonomies]
  skill = "skills"

[build]
  [build.buildStats]
    enable = true
  [[build.cachebusters]]
    source = 'assets/notwatching/hugo_stats\.json'
    target = 'css'

[module]
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
  [[module.mounts]]
    disableWatch = true
    source = 'hugo_stats.json'
    target = 'assets/notwatching/hugo_stats.json'
```

Content lives in `content/experience/` and `content/projects/`; data in
`data/skills.yaml`, `data/stats.yaml`, `data/education.yaml`,
`data/achievements.yaml`. The experience entry with `endDate: null` is
treated as your current role. All params are shown in
`exampleSite/hugo.toml`.

## Running the example site

```sh
cd exampleSite
npm install
hugo server --themesDir ../..
```

(The clone directory must be named `hugo-theme-indigo-night` for
`--themesDir ../..` to resolve.)

## License

[MIT](LICENSE)
