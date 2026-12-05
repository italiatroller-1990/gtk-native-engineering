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

### OpenCode

Clone the repository and place the skill in your global OpenCode skills directory:

```sh
mkdir -p ~/.config/opencode/skills
git clone https://github.com/italiatroller-1990/gtk-native-engineering.git /tmp/gtk-native-engineering
mkdir -p ~/.config/opencode/skills/gtk-native-engineering
cp /tmp/gtk-native-engineering/SKILL.md ~/.config/opencode/skills/gtk-native-engineering/SKILL.md
```

For a project-local installation, copy `SKILL.md` to:

```text
.opencode/skills/gtk-native-engineering/SKILL.md
```

### Agent Skills-compatible tools

The repository keeps `SKILL.md` at its root so it can be inspected and reused directly. Check your agent's skill installation convention before using a third-party installer.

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
