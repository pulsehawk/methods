# Zcash mainnet, NU7 after 30 days (PH-UR-2026-002)

Inputs of the follow-up report PH-UR-2026-002 to PH-UR-2026-001. It uses the definitions of specification v1.0 over 30 times 24 hours on each side of the header time of the activation block 3,543,405 (6 November 2026, 02:34:02 UTC). The windows are set in `config.json` with `window_h`.

| File | Content |
|---|---|
| `config.json` | the config of PH-UR-2026-001 with `window_h` 720 and 720 |
| `heads.csv.gz` | our heads (sha256 of the unpacked CSV 626138351b6b9e12aeff1c76c49e5a8e373871974c76be0f60e194b12cbee2f8), blocks 3,509,007 to 3,646,878, fetched 2026-12-06T09:09:26Z with `headers/ph_headers.py` (PH-M-001) |
| `expected/report-v1-zcash-mainnet-nu7.sha256` | sha256 of the report CSV and the uncertainty CSV that `report_v1.py` writes from these inputs |
| `waits.json` | waits for 1, 3, 6 and 130 confirmations before and after, counted and computed, from `tools/conf_wait.py` |
| `listener/series-first.json`, `listener/series-continuous.json` | counts of our two listener series (PH-M-005), from `listener/evaluate_zcash.py` |
| `listener/gap.json` | the times without listener data, between the two series and at the end of the window |
| `listener/probe-plus-30d.json` | no probe: no listener ran in the hour around activation plus 30 days (PH-M-003) |

Reproduce the report values in a checkout of this repository

```
python3 upgrade_report/report_v1.py --config data/zcash-mainnet-nu7-30d/config.json --heads data/zcash-mainnet-nu7-30d/heads.csv.gz --out out
cd out && sha256sum -c ../data/zcash-mainnet-nu7-30d/expected/report-v1-zcash-mainnet-nu7.sha256
```

The waits come from `python3 tools/conf_wait.py --heads data/zcash-mainnet-nu7-30d/heads.csv.gz --target 25 --k 1 3 6 130 --from-height 3543405 --to-height 3646878`, and before activation from the same command with `--target 75 --from-height 3509008 --to-height 3543404`. The listener files are summaries; the raw runs are not part of this folder. Header times are set by miners, orphaned blocks are a lower bound from one listener, and the probe counts connections, not distinct nodes.
