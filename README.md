# GTK Native Engineering

A reusable skill for AI coding agents building and reviewing native GTK4 and Libadwaita applications.

It guides agents toward platform-native interfaces, idiomatic Rust/gtk-rs, maintainable architecture, accessible interactions, GTK CSS that respects the actual GTK feature set, and honest verification.

## What it covers

- GTK4 and Libadwaita widget selection and application patterns
- GNOME Human Interface Guidelines
- Rust and gtk-rs conventions
- GTK CSS and theme-aware styling
- Application architecture and maintainability
- Accessibility, adaptive layouts, and performance
- Anti-slop code review and implementation checks

## Install

The easiest way to install this skill is with the [Agent Skills CLI](https://skills.sh/). It supports OpenCode and many other coding agents.

Requires Node.js 22.20 or later.

### OpenCode — global install

Available across all your projects:

```sh
npx skills add italiatroller-1990/gtk-native-engineering -g -a opencode
```

### OpenCode — project install

Run this from the root of the project where you want the skill:

```sh
npx skills add italiatroller-1990/gtk-native-engineering -a opencode
```

### Other agents

Replace `opencode` with the agent identifier supported by the CLI. For example, to install globally for Codex:

```sh
npx skills add italiatroller-1990/gtk-native-engineering -g -a codex
```

To see the available agents and installation options:

```sh
npx skills add --help
```

### Manual OpenCode install

If you prefer not to use the CLI, copy the root `SKILL.md` into either location:

- Global: `~/.config/opencode/skills/gtk-native-engineering/SKILL.md`
- Project-local: `.opencode/skills/gtk-native-engineering/SKILL.md`

## Documentation

- [GTK4 documentation](https://docs.gtk.org/gtk4/)
- [GTK getting started](https://docs.gtk.org/gtk4/getting_started.html)
- [GTK CSS overview](https://docs.gtk.org/gtk4/css-overview.html)
- [Libadwaita documentation](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.8/)
- [gtk-rs GTK4 bindings](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/)
- [libadwaita-rs bindings](https://gtk-rs.org/gtk4-rs/stable/latest/docs/adw/)
- [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)

Always verify API availability against the GTK, Libadwaita, and gtk-rs versions used by the target project.

## License

Apache-2.0. See [LICENSE](LICENSE).
