# claude-plugins

Claude Code plugins by 2yong-k, listed in one marketplace.

## Install
In Claude Code, add the marketplaces once:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add 2yong-k/claude-plugins
```

The first line adds Anthropic's official marketplace, where groundwork's dependency superpowers comes from; without it, groundwork installs but fails to load. Skip it if you have already added it, or if you install only studio.

Then install the plugins you want:

| Plugin | What it does | Install | Source |
|---|---|---|---|
| groundwork | Start a software project from an empty folder, or add the same rules and checks to one that already exists, and keep it on rails. Run it with `/groundwork:new`; `/groundwork:security-audit` reviews a codebase's security and `/groundwork:seo` plans and checks how people find it through search. | `/plugin install groundwork@2yong-k` | [2yong-k/groundwork](https://github.com/2yong-k/groundwork) |
| studio | Make images and videos by asking Claude in plain words; nothing is generated until you approve its price estimate. Run it with `/studio:studio`. | `/plugin install studio@2yong-k` | [2yong-k/studio](https://github.com/2yong-k/studio) |

Both run on macOS, Windows and Linux. Each plugin's own README lists what it needs and the settings it asks for.

## Updates
- Automatic: `/plugin` → Marketplaces → turn on auto-update for `2yong-k`.
- By hand, in a terminal: `claude plugin marketplace update 2yong-k`, then `claude plugin update <plugin>@2yong-k`.

## License
MIT (see `LICENSE`). Each plugin carries its own license in its repository.
