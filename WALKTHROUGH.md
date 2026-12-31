# Walkthrough in 4 minutes

1. Run `python -m unittest discover -s tests -v`: eight tests. Run `python starter/check_puzzle.py results/final/*.json` on Linux/macOS (Windows: list the three paths individually).
2. Open `results/final/final-1.json` or run `python -m crossword.demo results/final/final-1.json --replay`. Point out 9×9, eight answers, all connected, same-date source metadata, three independent traces.
3. Explain the two-agent boundary: creator has the answer; reader only has clue/length/coordinates/topic and allowed reading material. Its oracle can tell whether a submitted guess is correct, never give it the answer.
4. Explain the hard constraint solver versus a language model's uncertain grid construction. Legal placement enumerates matching crossing letters, checks boundaries and side adjacency; beam search trades salience, intersection density, topic variety and predicted difficulty.
5. Explain learning: each observed result is a binary label. Logistic regression forecasts P(correct) from clue visibility, persona/topic match, interaction, length. Update is w += learning_rate * (label - prediction) * features. This happens once per attempted word, regardless of whether solved. We never update the player; after round 5 creator weights are frozen.
6. Explain the evaluation honestly: all 15 training persona-days and all 9 learned held-out persona-days hit 5-6. Baseline also hit 9/9; no improvement in target-hit metric can be demonstrated because of the ceiling effect. But on the *same* 72 held-out baseline attempts, Brier score fell from 0.06586 to 0.05452 (17.2% reduction) and log loss from 0.26985 to 0.23031. Forecasting improved, actual target satisfaction tied. The small sample and simplistic player make the conclusion cautious.

## Likely questions

- Why not an LLM? Structured grid constraints have deterministic solutions; a retrieval policy is cheap, reproducible, and respects persona information boundaries. I would test a separate fixed LLM player next, not claim the lexical reader is equivalent to a human.
- How is the creator self-improving? The actual guess outcomes update learned weights and can change future selected words and clue types. Show the five before/after arrays in improvement_log.json.
- Why use previous-day news? The final three dates are disjoint from training; last date is checked against the submission date by the CLI.
- What would you improve with more time? Manually reviewed semantic crossword definitions, larger independent test set, news coverage beyond one publisher, date-local-time handling, human playtests, calibrated difficulty and failure-aware search.
- What was supplied vs developed? Starter JSON/checker supplied by dubdub, used unmodified; the ingestion, creator, player, learning loop, paired experiment, memo and tests were built with ChatGPT assistance, which the brief expressly permits.

## V2: the most interesting finding

The initial version's primary player scored 9/9 target hits before and after learning. Testing the same puzzles through an unrelated pretrained MiniLM semantic reader revealed a regression from 9/9 to 6/9, even though the training evaluator had stayed perfect. This is exactly why an independent evaluation matters.

V2 introduces source-grounded natural-clue alternatives, conservative validators, a learned style feature, and a frozen independent MiniLM persona model. It is a real local neural checkpoint, not a second prompt to the same simulator. The Qwen local rewrite pilot was deliberately excluded from the default experiment after observing answer leakage and unsupported names on a training puzzle. We don't claim AI-generated text is inherently accurate.

V2's three required held-out days: primary baseline 7/9, learned 7/9; independent baseline 2/9, learned 6/9. On three additional untouched stress dates: primary 4/9 -> 6/9, neural 6/9 -> 7/9. Primary squared distance outside the target falls 23 -> 9 on stress. This is stronger evidence of learning/generalization than the earlier perfect but evaluator-specific score. The primary reader still misses two target ranges on the required dates. Discuss this openly rather than manually replacing any puzzle or claiming universal success.

To reproduce V2: install the optional dependencies and local encoder (README), run `python -m crossword.experiment_v2`; validate `results_v2/final/final-1.json`, `final-2.json`, `final-3.json`. Inspect `results_v2/clue_audit/`, `results_v2/independent/` and `results_v2/evaluation.json`.
