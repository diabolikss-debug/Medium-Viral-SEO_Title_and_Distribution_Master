# Medium Viral SEO Title & Distribution Master

A Claude Skill that generates viral Medium article titles, complete SEO optimization, tag strategy, and multi-platform distribution plans from a single command.

Built for content creators, bloggers, and digital entrepreneurs who publish on Medium and want maximum reach with minimum guesswork.

## What it does

You provide:
- A topic + target audience (e.g. "AI ethics for tech managers")
- Or a full article draft (pasted or uploaded)
- Or an existing article you want to re-optimize

Claude delivers all of this in a single response:

### 1. Viral Title & Subtitle Package
- 12 unique title + subtitle combinations
- Each balanced between clickbait curiosity and genuine value
- Numbered for A/B testing reference
- Top 3 recommendations highlighted with specific reasoning
- "Why this title goes viral" explanation for each option

### 2. SEO Optimization (Medium 2025-2026 algorithm)
- Primary + secondary keywords for each Top 3 title
- Long-tail keyword suggestions
- Readability score and improvement notes
- Ready-to-use meta description (150-160 characters)

### 3. Tag & Internal Optimization
- 7 ranked tag suggestions (pick your best 5 for Medium's limit)
- Series connection and cross-linking ideas
- Publication submission suggestions with approximate audience sizes

### 4. Distribution & Promotion Plan
- **X (Twitter)**: Thread opener + 3 tweet variations
- **LinkedIn**: Professional post with hashtags
- **Instagram / Threads**: Visual concept + caption
- **Newsletter / Email**: Subject line + CTA block
- **Communities**: Specific subreddits, groups, forums with framing advice

## Language Support

The skill automatically detects the language of your article or prompt and generates everything in that language. Supports:
- **Turkish**: Full Turkish SEO, Turkish-specific tags, Turkish community suggestions (Technopat, DonanımHaber, Eksi Sozluk etc.)
- **English**: Full English SEO, global community suggestions
- **Bilingual**: On request, generates complete packages in both languages

If language is ambiguous, the skill asks one quick confirmation question before proceeding.

## What it does NOT do

- No article writing (this skill optimizes titles and distribution, not content)
- No fake engagement metrics or inflated promises
- No keyword stuffing or black-hat SEO tactics
- No em dashes in any output

## How to install

### Option 1: Manual install on Claude.ai

1. Download or clone this repository
2. Compress the `medium-viral-seo-master/` folder into a `.zip` or `.skill` file
3. Upload it to Claude.ai under Settings > Capabilities > Skills

### Option 2: Use directly in Claude Code

1. Clone this repository:
   ```bash
   git clone https://github.com/[username]/medium-viral-seo-master.git
   ```
2. Place the `medium-viral-seo-master/` folder in your skills directory
3. Claude Code will pick it up on next session

## Usage examples

**Basic (English):**
> "Generate viral titles for my Medium article about productivity myths for remote workers"

**Basic (Turkish):**
> "Remote calisanlar icin uretkenlik mitleri hakkinda Medium makaleme viral baslik onerisi ver"

**With draft article:**
> [paste full article text]
> "Optimize this for Medium: titles, SEO, tags, and distribution plan"

**Specific platform focus:**
> "I need Twitter thread hooks and LinkedIn posts for my article about AI in healthcare"

**Re-optimization:**
> "This article got 200 views in a week. Help me re-optimize the title and distribution: [URL or title]"

## Repository structure

```
medium-viral-seo-master/
├── SKILL.md                              Main skill instructions and workflow
├── references/
│   ├── medium-seo-2026.md               Algorithm notes and SEO best practices
│   ├── medium-tags-strategy.md          Tag selection strategy and popular tags
│   └── title-psychology.md              Headline psychology and proven formulas
├── evals/
│   └── evals.json                       Test cases for skill evaluation
├── README.md                            This file
├── LICENSE                              MIT
└── CHANGELOG.md                         Version history
```

## Writing style rules (built into the skill)

- No em dashes anywhere
- No generic filler ("leverage synergies", "thought leadership")
- Titles must be deliverable by the article content
- All tweet variations under 280 characters
- Meta descriptions exactly 150-160 characters
- Tags ordered by impact, not alphabetically
- Community suggestions are specific (actual subreddit names, not just "Reddit")

## Who this is for

- Medium writers who want more views and engagement
- Content creators managing multiple platforms
- Digital entrepreneurs building audience through blogging
- Anyone who writes great content but struggles with distribution

## Customizing

The reference files in `references/` can be updated as Medium's algorithm evolves. The tag lists and SEO patterns should be refreshed periodically to stay current.

## Roadmap

- [x] **v1.0** - Core title generation + SEO + tags + distribution (current)
- [ ] **v1.1** - Competitor title analysis (paste competitor URLs, get differentiated titles)
- [ ] **v1.2** - Performance tracking integration (connect with Medium stats API)
- [ ] **v1.3** - Seasonal/trending topic overlay (auto-suggest timely angles)
- [ ] **v2.0** - Full content calendar mode (weekly title + distribution batches)

## Contributing

Issues and pull requests welcome. Areas where help is appreciated:

- Additional language support beyond Turkish and English
- Updated Medium algorithm observations
- New distribution platform templates (TikTok, Bluesky, Mastodon)
- Real-world A/B test data on title formulas

## License

MIT - see LICENSE file.

## Author

Built by Mehmet (Diabolikss) - content creator, IT professional, and digital entrepreneur. 20+ years in tech, building digital products and content across Medium, YouTube, Gumroad, and podcast platforms.

## Acknowledgements

Built using the [Anthropic Skills](https://docs.claude.com/) framework. Headline psychology patterns drawn from decades of copywriting research and adapted for the Medium platform.
