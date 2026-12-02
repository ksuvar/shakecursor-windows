# Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

## What gets signed

Only `ShakeCursor.exe` attached to the [GitHub Releases](https://github.com/ksuvar/shakecursor-windows/releases) of this repository.
It is built from this repository's source by GitHub Actions ([`.github/workflows/build.yml`](.github/workflows/build.yml))
and signed only after a maintainer approves each signing request.

## Team roles

| Role | Members |
|---|---|
| Committers and reviewers | [ksuvar](https://github.com/ksuvar) |
| Approvers | [ksuvar](https://github.com/ksuvar) |

## Privacy policy

This program will not transfer any information to other networked systems unless specifically requested by the user or
the person installing or operating it.

The program itself never connects to the internet. A few tray menu items (**Check for updates...**, **About / GitHub**,
**Support Shake Cursor** and **Star on GitHub**) open a web page in your default browser, and only when you click them.
