# Reproducing the manual-verification samples

This protocol reproduces the two account samples in
`results/manual_verification/`: batch 1 contains 100 accounts and batch 2
contains 200 additional accounts. Sampling is at the account level, without
replacement within each bot-score band. The batches have no accounts in common.

## 1. Source files and environment

Run the reproduction code from the repository root. It requires Python and
`pandas`; exact reproduction was verified with Python 3.14.0 and pandas 3.1.0.
The random-number generator is the Python standard library's `random.Random`,
not a NumPy or pandas random-number generator.

| Input | Purpose |
| --- | --- |
| `data/raw/English_100_vectionary_scored.csv` | Identify accounts with an observed original tweet |
| `data/bot_scores_recovered.csv` | Audited account IDs, recorded handles, and BotometerLite scores |
| `data/account_status.csv` | Recorded account-status labels |

The raw tweet file is local-only and gitignored; another researcher must obtain
the same file separately. Source provenance is documented in
[docs/provenance.md](../../docs/provenance.md). The code below checks the SHA-256 hashes
of all three inputs before sampling.

## 2. Define the eligible population

An account is eligible if it satisfies all three conditions:

1. It authored at least one tweet whose `referenced_tweets.type` equals the
   literal string `original` in the tweet export.
2. Its exact `author_id` matches a `user_id` in the audited score file, with a
   finite `botometerlite_score` between 0 and 1, inclusive.
3. Its exact `user_id` has `account_status == "active"` in the status file.

Count each account once, regardless of its number of tweets. Keep IDs as
strings throughout linkage; never match by handle or convert IDs through
floating-point numbers. Numeric conversion is used only to sort exact ID
strings before sampling.

Use the export's `original` label without adding a filter on
`in_reply_to_user_id`. Some original-labeled tweets contain reply-recipient
metadata; excluding those would change the agreed population. Eligibility
concerns tweets observed in this dataset, not an account's full posting history.

| Population step | Unique accounts |
| --- | ---: |
| All authors in the tweet export | 390,804 |
| At least one original-labeled tweet | 55,429 |
| At least one original-labeled tweet and an audited score | 54,764 |
| Above conditions and recorded `active` status | **44,125** |

The tweet export spans November 2021 through December 2022. Status checks were
performed on **11 November 2026, Asia/Singapore**. Here, `active` means a public
profile was returned at that check; protected accounts are excluded. The
`current_account_status` output column retains this recorded status, rather
than a newly checked status. Handles are also recorded historical handles.
Neither live availability checks nor new exclusions are part of reproducing
these draws.

Read the tweet CSV with `lineterminator="\n"`. Its embedded carriage returns
otherwise cause some CSV readers to split records incorrectly. The correct
file contains 945,686 tweet rows.

## 3. Score bands, allocation, and seeds

Use ten non-overlapping score bands of width 0.1. Each includes its lower
boundary and excludes its upper boundary, except `[0.90, 1.00]`, which includes
1.00. Thus, 0.70 belongs to `[0.70, 0.80)`. Use decimal arithmetic for band
assignment.

| Bot-score band | Eligible before batch 1 | Batch 1 sampled | Eligible after excluding batch 1 | Batch 2 sampled |
| --- | ---: | ---: | ---: | ---: |
| [0.00, 0.10) | 12,092 | 10 | 12,082 | 10 |
| [0.10, 0.20) | 10,578 | 10 | 10,568 | 10 |
| [0.20, 0.30) | 6,984 | 10 | 6,974 | 10 |
| [0.30, 0.40) | 4,871 | 10 | 4,861 | 10 |
| [0.40, 0.50) | 3,461 | 10 | 3,451 | 10 |
| [0.50, 0.60) | 2,266 | 10 | 2,256 | 25 |
| [0.60, 0.70) | 1,437 | 10 | 1,427 | 25 |
| [0.70, 0.80) | 1,164 | 10 | 1,154 | 34 |
| [0.80, 0.90) | 930 | 10 | 920 | 33 |
| [0.90, 1.00] | 342 | 10 | 332 | 33 |
| **Total** | **44,125** | **100** | **44,025** | **200** |

| Batch | Seed | Score < 0.70 | Score >= 0.70 |
| --- | ---: | ---: | ---: |
| 1 | `20261126` | 70 | 30 |
| 2 | `20261214` | 100 | 100 |

These are model-classified groups, not verified human/bot labels.

For each batch:

1. Build the eligible pools. For batch 2, first remove all 100 batch-1 IDs.
2. Sort each pool by `int(user_id)` in ascending order. Do not rely on set,
   dictionary, CSV, or dataframe iteration order.
3. Initialize one `random.Random(seed)` instance for the batch.
4. Visit score bands in ascending order, from `[0.00, 0.10)` to `[0.90, 1.00]`.
   Call `rng.sample(pool, n)` once per band, preserving the returned order when
   appending to the combined sample. Do not reset the RNG between bands.
5. Call `rng.shuffle(combined_sample)` exactly once using the same RNG instance.
   Do not reseed before shuffling.
6. Write the master and annotator files in this identical shuffled order.

Changing the pool sort, RNG implementation, order of calls, or shuffle procedure
can change the sample even when the seed is unchanged.

## 4. Output files

All filenames below are under `results/manual_verification/`.

| Batch | Master file | Annotator file |
| --- | --- | --- |
| 1 | `accounts_for_manual_verification_master.csv` | `accounts_for_manual_verification_annotator.csv` |
| 2 | `accounts_for_manual_verification_2_master.csv` | `accounts_for_manual_verification_2_annotator.csv` |

Master fields are `user_id`, `handle`, `current_account_status`, `profile_link`,
`inclusion_probability`, and `botometerlite_score`. Batch 2 additionally has
`score_band`, appended after the score. Handles have one leading `@`; profile
links use `https://x.com/i/user/{user_id}`. Do not refresh handles while
reproducing the original files.

Annotator fields are `profile_link`, `classification`, and `remarks`. The last
two are empty when the template is created. Annotators receive this template;
the master contains the withheld score information.

## 5. Inclusion probabilities and weighting

Let `N_h` be the original eligible population in band `h` (before either batch),
and let `n_1h = 10` and `n_2h` be the numbers sampled in each batch.

| Analysis | Inclusion probability | Design weight |
| --- | --- | --- |
| Batch 1 | `10 / N_h` | `N_h / 10` |
| Batch 2, conditional on excluding the realized first batch | `n_2h / (N_h - 10)` | `(N_h - 10) / n_2h` |
| Combined batches 1 and 2 | `(10 + n_2h) / N_h` | `N_h / (10 + n_2h)` |

The batch-2 master records the **conditional** inclusion probability, using
the remaining pool after exclusion. Its inverse weight represents that
remaining population of 44,025 accounts. For a pooled analysis of all 300
accounts representing the original 44,125, calculate the combined weights;
do not concatenate the batches and reuse their separate weights.

If batch 2 alone is analyzed as an unconditional sample from the original
population, its marginal inclusion probability is `n_2h / N_h` across both
random draws. This is a different target/design interpretation from the
conditional probabilities stored in its master.

For an estimated population proportion, compute `sum(weight * outcome) /
sum(weight)` over accounts, with the target population and missing-outcome
handling stated explicitly. Missing annotation outcomes require separate
treatment. Confidence intervals should account for the stratified design,
rather than treating this as a simple random sample of 100, 200, or 300 accounts.

## 6. Runnable reproduction code

Save the following Python block to `/tmp/reproduce_manual_verification.py`,
then run from the repository root:

```sh
.venv/bin/python /tmp/reproduce_manual_verification.py --output-dir /tmp/manual-verification-reproduced
```

Use a new output directory. The code writes four CSVs there and compares their
headers, cell values, and row order against the saved research files. It does
not overwrite the originals. If annotators have subsequently completed a
template, those filled-in annotation cells will intentionally fail the
empty-template comparison; compare against the original blank template instead.

```python
import argparse
import csv
import hashlib
import random
from collections import Counter
from decimal import Decimal
from pathlib import Path

import pandas as pd


HASHES = {
    "data/raw/English_100_vectionary_scored.csv":
        "02ccfa09a846963be2c48fe0cf653527dedadadf3193e055506f87930d0a12f8",
    "data/bot_scores_recovered.csv":
        "2d37c7c41a73e923c809180c149c699ced7794331c2fc2f7576d9fdf62886347",
    "data/account_status.csv":
        "71cd82e397445803332ecb481fe1f2dd0497f018d74369748cdf595197c2cb6f",
}
MASTER_FIELDS = [
    "user_id", "handle", "current_account_status", "profile_link",
    "inclusion_probability", "botometerlite_score",
]
ANNOTATOR_FIELDS = ["profile_link", "classification", "remarks"]
N = [12092, 10578, 6984, 4871, 3461, 2266, 1437, 1164, 930, 342]
ALLOCATIONS = [[10] * 10, [10, 10, 10, 10, 10, 25, 25, 34, 33, 33]]
SEEDS = [20261126, 20261214]
REFERENCE = Path("results/manual_verification")


def read_csv(path):
    with Path(path).open(newline="", encoding="utf-8-sig") as stream:
        reader = csv.DictReader(stream)
        return reader.fieldnames, list(reader)


def score_band(score):
    value = Decimal(score)
    assert value.is_finite() and 0 <= value <= 1
    return min(int(value * 10), 9)


def band_label(index):
    lower, upper = Decimal(index) / 10, Decimal(index + 1) / 10
    return f"[{lower:.2f}, {upper:.2f}" + ("]" if index == 9 else ")")


def write_and_compare(output, name, fields, rows):
    path = output / name
    with path.open("x", newline="", encoding="utf-8") as stream:
        writer = csv.DictWriter(stream, fieldnames=fields)
        writer.writeheader()
        writer.writerows(rows)
    assert read_csv(path) == read_csv(REFERENCE / name), name
    print(f"PASS: {name} (headers, values, and row order)")


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--output-dir", type=Path, required=True)
    args = parser.parse_args()
    # An existing directory is rejected to protect previously written samples.
    assert not args.output_dir.exists(), "Choose a new output directory"

    for name, expected in HASHES.items():
        digest = hashlib.sha256()
        with Path(name).open("rb") as stream:
            for block in iter(lambda: stream.read(8 * 1024 * 1024), b""):
                digest.update(block)
        assert digest.hexdigest() == expected, f"Source hash mismatch: {name}"

    tweets = pd.read_csv(
        "data/raw/English_100_vectionary_scored.csv",
        usecols=["author_id", "author.id", "referenced_tweets.type"],
        dtype=str, keep_default_na=False, lineterminator="\n",
    )
    assert len(tweets) == 945686
    assert tweets["author_id"].eq(tweets["author.id"]).all()
    assert tweets["author_id"].nunique() == 390804
    original_ids = set(tweets.loc[
        tweets["referenced_tweets.type"].eq("original"), "author_id"
    ])
    assert len(original_ids) == 55429

    _, score_rows = read_csv("data/bot_scores_recovered.csv")
    _, status_rows = read_csv("data/account_status.csv")
    scores = {row["user_id"]: row for row in score_rows}
    statuses = {row["user_id"]: row for row in status_rows}
    assert len(scores) == len(score_rows) == 386327
    assert len(statuses) == len(status_rows) == 386327
    scored_ids = original_ids & scores.keys()
    assert len(scored_ids) == 54764 and scored_ids <= statuses.keys()
    eligible = {
        uid for uid in scored_ids if statuses[uid]["account_status"] == "active"
    }
    assert len(eligible) == 44125
    for uid in eligible:
        assert Decimal(scores[uid]["botometerlite_score"]) == Decimal(
            statuses[uid]["botometerlite_score"]
        )
        score_band(scores[uid]["botometerlite_score"])

    args.output_dir.mkdir(parents=True)
    excluded = set()
    for batch, (seed, allocation) in enumerate(zip(SEEDS, ALLOCATIONS), 1):
        pools = {i: [] for i in range(10)}
        for uid in eligible - excluded:
            pools[score_band(scores[uid]["botometerlite_score"])].append(uid)
        sizes = [len(pools[i]) for i in range(10)]
        assert sizes == [n - (10 if batch == 2 else 0) for n in N]

        rng = random.Random(seed)
        selected = []
        for i, count in enumerate(allocation):
            selected.extend(rng.sample(sorted(pools[i], key=int), count))
        rng.shuffle(selected)
        assert len(selected) == len(set(selected)) == sum(allocation)
        assert not (set(selected) & excluded)
        observed = Counter(
            score_band(scores[uid]["botometerlite_score"]) for uid in selected
        )
        assert [observed[i] for i in range(10)] == allocation
        assert sum(
            Decimal(scores[uid]["botometerlite_score"]) >= Decimal("0.7")
            for uid in selected
        ) == (30 if batch == 1 else 100)

        master = []
        for uid in selected:
            source = scores[uid]
            i = score_band(source["botometerlite_score"])
            row = {
                "user_id": uid,
                "handle": "@" + source["screen_name"].strip().lstrip("@"),
                "current_account_status": statuses[uid]["account_status"],
                "profile_link": f"https://x.com/i/user/{uid}",
                "inclusion_probability": format(allocation[i] / sizes[i], ".17g"),
                "botometerlite_score": source["botometerlite_score"],
            }
            if batch == 2:
                row["score_band"] = band_label(i)
            master.append(row)
        annotator = [
            {"profile_link": row["profile_link"], "classification": "", "remarks": ""}
            for row in master
        ]
        stem = "accounts_for_manual_verification" + ("_2" if batch == 2 else "")
        fields = MASTER_FIELDS + (["score_band"] if batch == 2 else [])
        write_and_compare(args.output_dir, stem + "_master.csv", fields, master)
        write_and_compare(
            args.output_dir, stem + "_annotator.csv", ANNOTATOR_FIELDS, annotator
        )
        excluded.update(selected)

    assert len(excluded) == 300
    print("PASS: 300 unique accounts across both batches")


if __name__ == "__main__":
    main()
```
