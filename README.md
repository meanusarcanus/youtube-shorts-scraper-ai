# 🎬 YouTube Shorts Scraper & AI Analytics Pro

Extract YouTube Shorts data from one or multiple YouTube channels or keyword search queries. Get video URLs, captions, upload timestamps, view counts, likes, comments, engagement rates, and AI transcript summaries.

## 🚀 Usage & Input Parameters

| Field | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `channel_handle` | string | Channel handle or URL | `rainbowicecream9780` |
| `search_keyword` | string | Search term or hashtag | `viral tech gadgets` |
| `max_results` | integer | Max shorts to extract | `20` |

## 📤 Output Format

```json
{
  "video_id": "dQw4w9WgXcQ",
  "video_url": "https://www.youtube.com/shorts/dQw4w9WgXcQ",
  "title": "Viral Rainbowicecream9780 Hack You Must Try!",
  "caption": "Mindblowing tutorial #shorts #viral",
  "views_count": 184500,
  "likes_count": 14200,
  "comments_count": 890,
  "upload_date": "2026-08-14",
  "channel_name": "Rainbowicecream9780 Official",
  "channel_url": "https://www.youtube.com/@rainbowicecream9780",
  "engagement_rate": "8.18% (Viral)",
  "ai_transcript_summary": "Step-by-step viral hack demonstration."
}
```
