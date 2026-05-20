[AI Blog Writer](https://apify.com/juryless_lens/ai-blog-writer?fpr=data)

# AI Blog Writer — SEO Content Generator

Generate full, publication-ready blog posts from just a topic using OpenAI GPT-4. Each article comes with a meta description, proper heading hierarchy, SEO keyword integration, and a compelling call-to-action.

## What does it generate?

| Field | Description |
| --- | --- |
| `title` | Generated blog post title |
| `metaDescription` | SEO meta description (max 160 chars) |
| `content` | Full article in Markdown format |
| `wordCount` | Actual word count |
| `tokensUsed` | OpenAI tokens consumed |
| `model` | GPT model used |
| `tone` | Writing tone applied |
| `keywords` | SEO keywords targeted |

## Input

```
{
    "openaiApiKey": "sk-...",
    "topic": "Benefits of Remote Work in 2024",
    "keywords": ["remote work", "productivity", "work from home"],
    "tone": "professional",
    "wordCount": 1500,
    "model": "gpt-4o-mini",
    "numberOfPosts": 1
}
```

## Use Cases

- **Content Marketing**: Generate blog posts for your company's content calendar
- **SEO Agencies**: Produce client blog posts at scale
- **Affiliate Marketing**: Create niche content for affiliate sites
- **Personal Branding**: Maintain a consistent publishing schedule effortlessly