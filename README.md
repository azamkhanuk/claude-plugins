# claude-plugins

The plugins of Azam Khan, as one marketplace called `azamkhanuk`. Both are for Claude Code, and context-central installs on the GitHub Copilot command line as well.

## Install

Add the marketplace once:

```sh
claude plugin marketplace add azamkhanuk/claude-plugins
```

Then install a plugin by its name:

```sh
claude plugin install context-central@azamkhanuk
claude plugin install custodian@azamkhanuk
```

Or from inside a session:

```
/plugin marketplace add azamkhanuk/claude-plugins
/plugin install context-central@azamkhanuk
```

### On the GitHub Copilot command line

From its release 0.22.0, context-central installs from this marketplace on the Copilot command line too, where it was run on Copilot 1.0.116:

```sh
copilot plugin marketplace add azamkhanuk/claude-plugins
copilot plugin install context-central@azamkhanuk
```

The first command writes the marketplace into `~/.copilot/settings.json`. Give that entry `"autoUpdate": true`, once, so that it reads as below and a release reaches you by itself, as a session starts in a folder you have trusted:

```json
{
  "extraKnownMarketplaces": {
    "azamkhanuk": { "source": { "source": "github", "repo": "azamkhanuk/claude-plugins" }, "autoUpdate": true }
  }
}
```

[Its install page](https://github.com/azamkhanuk/context-central/blob/main/docs/install.md#on-the-copilot-command-line) says what Copilot asks you to allow and what has been shown there. The other plugin listed here has not been tried on Copilot.

## The plugins

| Plugin | What it does |
|---|---|
| [context-central](https://github.com/azamkhanuk/context-central) | Gives all the context behind your work one central place: a map of plain Markdown notes about your repositories and the work in flight |
| [custodian](https://github.com/azamkhanuk/custodian) | Audits where your Claude Code context sits, and shows what leaks from one client's work into another's, on a page on your own machine |

Each plugin lives in a repository of its own, with its own README, changelog and releases. This repository holds only the list. Neither plugin needs the other.

## Update

A plugin carries a version, and an installed copy stays on its release until a newer one is published:

```sh
claude plugin marketplace update azamkhanuk
claude plugin update context-central@azamkhanuk
```

Auto-update is off by default for a marketplace you add yourself. To turn it on, open `/plugin`, go to Marketplaces, choose `azamkhanuk` and enable auto-update.

On Copilot, `copilot plugin update context-central@azamkhanuk` fetches a release by hand, and `"autoUpdate": true` on the marketplace's entry in your own settings, as above, turns auto-update on. Copilot takes any change of a plugin's files as an update, whatever its version, so this marketplace names context-central's `release` branch, which only a release moves.

## Remove

Uninstall a plugin by its name. On Claude Code, removing the marketplace uninstalls every plugin you installed from it.

```sh
claude plugin uninstall context-central@azamkhanuk
claude plugin marketplace remove azamkhanuk
```

On Copilot:

```sh
copilot plugin uninstall context-central@azamkhanuk
copilot plugin marketplace remove azamkhanuk
```

## Licence

[MIT](LICENSE).
