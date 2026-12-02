# Historical Sporacast reproduction archive

This archive preserves the exact package used by the existing FreshRetailNet
results. It is historical evidence, not a separate maintained Sporacast product
or the normal installation channel. Install current Sporacast with
`python -m pip install sporacast`.

| Artifact | Identity |
|---|---|
| Historical package | sporacast0.2.0.dev0 |
| Evaluated source | 1f321d023bc755dd5affd5149616b1033942fe7d |
| Wheel SHA-256 | 69b295e52156646fc3e9da7102ef1decf3126fe19850409c6e24a4d8bf33e2b7 |
| Python module inventory | 39files,379d6068b49b908c57db7cb6fdc4e9edbe75c58a1ffc24579a9a4fb5d0f979b6 |
| License | Apache-2.0; LICENSE and NOTICE retained |

`manifest.json` records the source archive and other file checksums and the
three complete evaluated result/specification identities. `module-hashes.json`
contains the exact installed Python module hashes. The source archive and wheel
match all39modules byte for byte. This audit verifies source equivalence; it
does not relabel historical results as measurements of a later stable release.

For an isolated historical reproduction, download the wheel and check its
SHA-256 before installing it:

```sh
python -m pip install ./sporacast-0.2.0.dev0-py3-none-any.whl
```

Use Python3.11 or3.12 and retain the declared dependency/runtime records.
The original source is also preserved in
`source-1f321d023bc755dd5affd5149616b1033942fe7d.zip`.

The base participant is `sporacast-v2-planned`. The other input configuration
is `sporacast-v2-ci-gamma-features`, publicly named **Sporacast with zero-shot
forecast features**. CIProto and t0-gamma each supply a point and nine deciles
for the same parent, issue and lead: twenty predictors in total. Sporacast
learns from recorded-sales outcomes. Historical forecasts exist for native
training windows as well as validation and prediction issues.

The historical benchmark adapter is distinct from the package: it controls
data preparation, permitted covariates, chronological windows and scoring.
The earlier feature implementation used a benchmark-owned design hook. New
stable-package evaluations use the package's ordinary optional provider API
and the same published wheel for both configurations. Historical scores remain
identified separately until they are reproduced with that wheel.
