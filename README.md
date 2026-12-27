# humanize-ai-writing
A Claude skill that rewrites English text to remove common signs of AI writing, such as inflated claims, stock phrases, heavy formatting and chatbot leftovers, while keeping your facts and meaning. Based on Wikipedia's "Signs of AI writing" guide.

Humanize AI Writing

A Claude skill that rewrites English text to remove common signs of AI writing: inflated claims, stock vocabulary, "not just X, but Y" lines, heavy formatting and leftover chatbot phrases.

It keeps your facts and meaning. It does not invent details, and it does not promise that text will pass an AI detector.

Example

Before:

Nestled in the heart of Cairo, our café stands as a testament to quality. It's not just a coffee shop — it's a vibrant hub for creativity, community, and connection.

After:

Our café is in central Cairo. We care about quality, and we want it to be a place where people meet and make things.

Install

1. Download SKILL.md from this repository.
2. In Claude, check that code execution and file creation is turned on under Settings > Capabilities.
3. Go to claude.ai/plugins, choose Add, then Upload plugin, and select the file. If your sidebar shows Customize, use Customize > Skills > Upload skill.
4. Ask Claude: "humanize this", then paste your text.

Contributing

Pull requests are welcome. Useful things to work on:

• Before and after examples from emails, essays, product pages and social posts
• Patterns the skill misses, with a real example of each
• Cases where the skill changes too much or loses meaning
• Support for Arabic and other languages

To contribute, fork the repository, make one focused change and open a pull request that explains what it fixes. Please don't include private or copyrighted text in examples.

Credits and license

The patterns are adapted and condensed from Wikipedia's Signs of AI writing, written by Wikipedia contributors and available under CC BY-SA 4.0.

This project is shared under the same CC BY-SA 4.0 license. It is not affiliated with Wikipedia or Anthropic.
