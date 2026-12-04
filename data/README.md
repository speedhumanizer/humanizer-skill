# Humanizer skill test, December 2026

[`humanizer-skill-test-2026-12.csv`](humanizer-skill-test-2026-12.csv) holds the AI score and word count of eight ChatGPT-written business paragraphs and seven rewrites of each. Read [the full write-up](https://speedhumanizer.ai/blog/best-claude-humanizer-skill).

| Column | Meaning |
|---|---|
| `draft_id` | Draft number, 1 to 8 |
| `draft_topic` | What the paragraph is about |
| `version` | The original draft, or the skill, API or prompt that rewrote it |
| `source_url` | Where to find that skill or API |
| `ai_score_percent` | Median of three checks with the SpeedHumanizer AI detector |
| `word_count` | Words in that version |

Claude Opus 5.5 did the rewriting, once per draft. The exceptions are "SpeedHumanizer API on its own", which uses SpeedHumanizer's model, and "SpeedHumanizer skill with API", where Claude corrects that model's text.

Keep in mind that SpeedHumanizer makes the detector, one of the skills and the API, and that eight paragraphs is a small test. Other detectors will give different scores.

The data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit SpeedHumanizer with a link to the write-up.
