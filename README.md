# Sharpe-ratio climb desk round entry

![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)
![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/sharpe-climb-p1269/rank.svg)
![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/sharpe-climb-p1269/reward.svg)

Entry for the [Sharpe-ratio climb desk round on make.fun](https://make.fun/bounty/desk-sharpe-climb-20261224).

This repository holds the one-file desk entry, `DESK.json`, naming the
`sharpe-climb` campaign. The work itself — changes to the campaign's shared
trading strategy, checked by its desk on synthetic market paths — is sent to
the campaign's desk, never to this entry. Points in the round count the
credits the desk decides for the account while the round is open.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

The markets in the campaign are simulated; a credit says a change was
checked on the house's generator, nothing more.
