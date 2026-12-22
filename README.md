# claude-plugins

The plugins of Azam Khan for Claude Code, as one marketplace called `azamkhanuk`.

## Install

Add the marketplace once:

```sh
claude plugin marketplace add azamkhanuk/claude-plugins
```

Then install a plugin by its name:

```sh
claude plugin install context-central@azamkhanuk
claude plugin install pod@azamkhanuk
claude plugin install custodian@azamkhanuk
```

Or from inside a session:

```
/plugin marketplace add azamkhanuk/claude-plugins
/plugin install context-central@azamkhanuk
```

On the GitHub Copilot command line, context-central installs from a marketplace of its own, [`azamkhanuk/copilot-plugins`](https://github.com/azamkhanuk/copilot-plugins).

## The plugins

| Plugin | What it does |
|---|---|
| [context-central](https://github.com/azamkhanuk/context-central) | Gives all the context behind your work one central place: a map of plain Markdown notes about your repositories and the work in flight |
| [pod](https://github.com/azamkhanuk/pod) | Runs one piece of work from its ticket to finished local commits in one session, and pushes only when you type `/rollout`. For Macs with Apple silicon |
| [custodian](https://github.com/azamkhanuk/custodian) | Audits where your Claude Code context sits, and shows what leaks from one client's work into another's, on a page on your own machine |

Each plugin lives in a repository of its own, with its own README, changelog and releases. This repository holds only the list. pod needs context-central, which is installed with it. The others stand alone.

## Update

A plugin carries a version, and an installed copy stays on its release until a newer one is published:

```sh
claude plugin marketplace update azamkhanuk
claude plugin update context-central@azamkhanuk
```

Auto-update is off by default for a marketplace you add yourself. To turn it on, open `/plugin`, go to Marketplaces, choose `azamkhanuk` and enable auto-update.

## Remove

Uninstall a plugin by its name. On Claude Code, removing the marketplace uninstalls every plugin you installed from it.

```sh
claude plugin uninstall context-central@azamkhanuk
claude plugin marketplace remove azamkhanuk
```

## Licence

[MIT](LICENSE).
