# Humanizer Skill for Claude, Claude Code and Codex

A free humanizer skill that rewrites AI-sounding text so it reads like a person wrote it. It keeps your facts, works without an account, and can show an AI score before and after.

**Before** (written by ChatGPT, 82% AI):

> Responding to online reviews is essential for small businesses because it demonstrates that they value customer feedback and care about the overall customer experience. Whether a review is positive or negative, a thoughtful response helps build trust, strengthen customer relationships, and show potential customers that the business is attentive and professional. Replying to positive reviews encourages customer loyalty, while addressing negative feedback provides an opportunity to resolve problems and improve services. Additionally, regular engagement with reviews can enhance a business’s online reputation and influence purchasing decisions. By taking the time to respond, small businesses can build credibility, attract new customers, and support long-term growth.

**After** (Claude with this skill, 0% AI):

> If you run a small business, reply to your online reviews. It shows customers that you read what they write and care how they were treated. Thank the people who leave good reviews and they're more likely to stay loyal. A bad review is a chance to put the problem right and improve your service. Your replies aren't only for the reviewer, either. Potential customers read them too, and a thoughtful answer tells them you're attentive and professional. That can affect whether they buy from you. Keep it up and you'll build a better reputation, which brings in new customers and helps the business grow over time.

Scored with the [SpeedHumanizer AI detector](https://speedhumanizer.ai/ai-detector), which we also make. This was one of the best results: across eight drafts, the average went from 90% to 29%. See [how it compares with three other humanizer skills](https://speedhumanizer.ai/blog/best-claude-humanizer-skill).

## Install

### Claude Code

```bash
npx skills add speedhumanizer/humanizer-skill -g -a claude-code
```

### Codex

```bash
npx skills add speedhumanizer/humanizer-skill -g -a codex
```

### Claude on the web or desktop

1. Download [speedhumanizer-skill.zip](https://speedhumanizer.ai/downloads/speedhumanizer-skill.zip). Don't unzip it.
2. In Settings → Capabilities, check that code execution is on.
3. Open Customize → Skills, click **+**, choose **Create skill**, then **Upload a skill**.

### Other agents

Copy [`skills/speedhumanizer`](skills/speedhumanizer) into your agent's skills folder.

## Use

Ask in plain language:

```text
Humanize this: [your text]
```

```text
Does this sound like AI? Fix the parts that do. [your text]
```

## What it changes

- Stock transitions and filler, such as "Furthermore" and "It is important to note"
- Inflated words, such as "delve", "leverage" and "seamless"
- Sentences that are all the same length
- Lists of three everywhere
- Hedging that adds nothing
- Generic claims with no detail behind them
- Too much bold, too many headings and dashes
- Chatbot openers and closing summaries

It is told never to add facts, quotes or sources you didn't provide. The full instructions are in [`SKILL.md`](skills/speedhumanizer/SKILL.md).

## Optional: AI scores and Word files

The skill works on its own. Connect [SpeedHumanizer](https://speedhumanizer.ai) and it can also:

- check the AI score of each paragraph, free
- rewrite text with SpeedHumanizer's own model
- flag any number that changed in the rewrite
- rewrite a Word file and keep its formatting

Add the MCP server, then run `/mcp` in Claude Code to sign in with your browser:

```bash
claude mcp add --transport http speedhumanizer https://speedhumanizer.ai/mcp
```

Or set `SPEEDHUMANIZER_API_KEY` to a [free API key](https://speedhumanizer.ai/ai-humanizer-api). New accounts include free words. The MCP server's source is in [speedhumanizer/speedhumanizer](https://github.com/speedhumanizer/speedhumanizer).

## FAQ

**Will it get my text past AI detectors?** No skill can promise that. Detectors disagree with each other and change often.

**Can I use it for school or work?** Follow the rules that apply to you. The skill tells the agent not to help hide AI use where it isn't allowed.

**Can I change the rules?** Yes. Edit `SKILL.md`. It is plain Markdown.

## License

[MIT](LICENSE)
