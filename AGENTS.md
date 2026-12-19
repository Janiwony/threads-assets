# Threads Auto-Publish Queue (`Janiwony/threads-assets`)

When the user gives you a Coupang product (name/price/short link or screenshot), prepare one Threads post in `queue/`:

1. **Image**: Save a candid, everyday Korean smartphone-style photo (no text, no watermark, 1:1 or 4:5 PNG/JPG) as `queue/<YYYYMMDD-HHMM>-<slug>.png` (or `.jpg`).
2. **Metadata JSON**: Save `queue/<YYYYMMDD-HHMM>-<slug>.json` with UTF-8 JSON:
```json
{
  "text": "1st-person conversational Korean hook line 1\nline 2 with 1 natural emoji (<= 150 chars, NO links, NO hashtags)",
  "reply_text": "https://link.coupang.com/a/...\n\n이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.\n1-line friendly closing comment",
  "image": "<YYYYMMDD-HHMM>-<slug>.png"
}
```
3. Commit and push to `main`. Do NOT touch `published/`.
