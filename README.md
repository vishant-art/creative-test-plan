# creative-test-plan

Plans a first round of about 10 video ad tests, from the main buyer problem to the shot list and launch, then says what weak results mean.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/creative-test-plan ~/.claude/skills/creative-test-plan
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Python 3 (standard library only) for the slate checker and results reader.
- For reading results: an ad-level CSV from Ads Manager with impressions, 3-second plays, ThruPlays, outbound clicks, spend and purchases.

## First run

```bash
cd ~/.claude/skills/creative-test-plan
python3 scripts/slate_check.py slate examples/sample_slate.csv
python3 scripts/slate_check.py read examples/sample_results.csv --target-cpp 600
```

The first command prints the awareness split (unaware 2, problem 3, solution 3, product 2) and "slate passes the checks". The second prints hook rate, hold rate, CTR and cost per purchase for 10 example ads, each with a one-line read (C2 and E8 come out as winner candidates, C4 as a hook problem). In Claude Code, say "plan our first 10 video ads for [product]".

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.

- `examples/`: sample data to try the scripts on.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
