# matilda-mini-eval

A small manual test of Maincode's Matilda, run 3-4 December 2026.

## Method
25 prompts, 5 each in coding, reasoning, Australian knowledge,
made-up facts and instruction following. Pass rules were written
before testing. Python answers were run in Google Colab, and the
SQL query was tested in SQLite with sample data. The test set and
scoring were AI-assisted, and I reviewed the results.

## Results
25/25 met the pass rules.

## Observations
- Did not invent details for any of the 5 made-up fact prompts.
- Gave Batman's Treaty as 16 June 1835; it is usually dated 6 June.
- The HECS-HELP answer mentioned an unexplained "local reference search".

## Limitations
Small sample, one run per prompt, manual scoring, and mostly easy
prompts. Pass rules did not check every extra claim.

## Next steps
Harder multi-step and coding tasks, repeated runs, checking all
cited sources, and comparison with another model.
