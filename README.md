# methods

Methods and scripts behind PulseHawk reports. Reproduce our numbers in three commands.

## Reproduce the Zcash NU7 upgrade report in three commands

You need Python 3.9 or later and nothing else. The scripts use the standard library only.

```
git clone https://github.com/pulsehawk/methods && cd methods
python3 upgrade_report/report_v1.py --selftest
python3 upgrade_report/report_v1.py --config examples/zcash-testnet-2026-10-17/config.json --heads examples/zcash-testnet-2026-10-17/heads.csv.gz --raw examples/zcash-testnet-2026-10-17/raw --out out
```

The self test checks the rules of every metric and recomputes the example. It must end with `all tests passed`. The third command writes the report CSV, the uncertainty CSV, a `.sha256` file and the sha256 of every input to `out/`. Check the result with

```
cd out && sha256sum -c report-v1-zcash-testnet-example-nu7-example.sha256
```

The example is a short excerpt of the Zcash testnet, from our own header chain and our own listener on 17 Oct 2026. It places a pretend activation at height 4,512,127 inside that recording, so the example is not a statement about the real testnet upgrade. See `examples/zcash-testnet-2026-10-17/README.md`.

The block intervals around the Zcash NU7 activation are in `data/zcash-nu7/`, the testnet from 4 to 18 Oct 2026 and the first 250 mainnet intervals after activation. The inputs of the full mainnet report follow there once the measurement window has closed. The report names the commit of this repository and the sha256 of every input it was computed with.

## Check the header client in three commands

```
python3 headers/ph_headers.py --selftest
python3 headers/ph_headers.py --check-raw headers/fixtures/zcash-mainnet-3543405.json --out heads.csv.gz
grep zcash-mainnet-3543405.csv headers/fixtures/SHA256SUMS
```

The self test checks 20 real headers per network offline and must end with `all tests passed`. The second command checks the raw headers of the first 20 Zcash blocks after NU7 again and writes their heads CSV. Its `csv_unpacked_sha256` must equal the line from `SHA256SUMS`. The sha256 is taken over the unpacked CSV, because gzip libraries may pack the same CSV into different bytes. Fetching headers from the network needs DNS seed names or a peers file, see `headers/ph_headers.py`.

## Reproduce the Bitcoin Cash tempnet analysis in three commands

```
python3 bch_tempnet/weekly.py --selftest
python3 bch_tempnet/chunks.py --selftest
python3 bch_tempnet/example.py
```

The self tests must end with `all tests passed`, the example with `19 files, all sha256 match`. The example recomputes the weekly count, the hash windows and the chunks of 120 blocks on an excerpt of our own tempnet headers and listener runs in `bch_tempnet/examples/`. `windows.py` and `build_switch.py` have their own `--selftest`.

## Reproduce the listener evaluations in three commands

```
python3 listener/listen.py --selftest
python3 listener/evaluate_zcash.py --selftest
python3 listener/example.py
```

The self tests run offline and must end with `all tests passed`, the example with `42 files, all sha256 match`. The example evaluates recorded runs from `listener/examples/` (Zcash mainnet, Bitcoin Cash chipnet and tempnet) and replays recorded messages through the listener. `evaluate_bch.py` and `propagation.py` have their own `--selftest`. Listening on a network needs DNS seed names or a peers file, see `listener/listen.py`.

## What is here

| Path | Content |
|---|---|
| `upgrade_report/report_v1.py` | raw values M1 to M7 of the upgrade report, specification v1.0 |
| `upgrade_report/configs/` | one config per chain and upgrade |
| `METHODS.md` | the named methods PH-M-001 to PH-M-008, uncertainty and traceability |
| `FORMATS.md` | the input and output formats |
| `ROUND_ROBIN.md` | how a third party counts one metric with their own data |
| `headers/ph_headers.py` | header client for Zcash and Bitcoin Cash over the peer to peer protocol, PH-M-001 |
| `tools/heads_from_rpc.py` | heads CSV from your own node, for the round robin |
| `tools/bchn_chainparams.py` | checkpoints and seed names of one network from BCHN `src/chainparams.cpp` |
| `tools/conf_wait.py` | counted waiting time for k confirmations from a heads CSV, beside the computed value |
| `bch_tempnet/` | weekly count, hash windows, chunks of 120 blocks and build switch of the Bitcoin Cash tempnet 2027, PH-M-007 and PH-M-008, with an example and its sha256 |
| `listener/` | listener for Zcash and Bitcoin Cash over the peer to peer protocol and its evaluations (first seen, propagation spread, compact block path, stale blocks, two vantage points), PH-M-004 and PH-M-005, with an example and its sha256 |
| `examples/` | small example inputs with the expected sha256 |
| `data/zcash-nu7/` | block intervals around the Zcash NU7 activation, testnet and mainnet, with sha256 |

## Principles

We do not claim any accreditation. We work along the same lines as a test laboratory. Every number comes from a named method, every metric states its uncertainty, every input can be traced by its sha256, and we invite others to count the same metric with their own data.

Every number in a report carries its kind. counted is counted by us from our own data, source is taken from a named outside source, computed comes from a model, a forecast or a difference to a forecast.

## History

The scripts were written in our working repository and published here together by 9 Nov 2026. The data behind our public results was collected from 15 Oct to 9 Nov 2026.

## License

MIT, see `LICENSE`.
