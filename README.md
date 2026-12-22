# verCtrl check

**Change your AI app without breaking it.** This action rehearses every pull request against real situations
from your own users, shows what got better and what broke, and fails the job when a change breaks one of your
rules. It runs the open-source [verctrl](https://www.npmjs.com/package/verctrl) CLI on your own model key. No
account needed.

```yaml
name: verctrl
on: pull_request
permissions: { contents: read }
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with: { fetch-depth: 0 }
      - uses: getVerCtrl/check@v1
        with: { gate: no-regressions }
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

To block merges, make the job a required status check in your branch protection rules. The HTML report
is attached to the run as `verctrl-report`.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `world` | `.` | The folder that holds `.verctrl/config.yaml` and `world.lock` |
| `gate` | `no-regressions` | `no-regressions`, `no-required-failures` or `report-only` |
| `calibration-max` | | Highest accepted calibration error, for example `0.05` |
| `episodes` | from the config | How many situations to rehearse |
| `noise` | from the config | `full`, `sample` or `off` |
| `baseline` | merge base with the default branch | The git ref to compare with |
| `version` | `latest` | The verctrl version to run |
| `report-name` | `verctrl-report` | Name of the attached report, when one workflow runs the action more than once |

Outputs: `exit-code` (`0` pass, `1` blocked, `2` usage error, `3` infrastructure error) and `report`, the
path of `report.html`.

With `VERCTRL_TOKEN` set (Team plan), the run is also uploaded to verCtrl.

GitLab and other CI systems: see the [CI recipes](https://verctrl.com/docs/ci).

Apache 2.0. Security reports: security@verctrl.com
