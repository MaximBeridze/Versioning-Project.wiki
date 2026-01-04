# Backend API Documentation

## Endpoint: Summarize YouTube Video

### GET /api/summarize

#### Query Parameters
- youtube_url (string): Full YouTube video URL

#### Example Request
- GET /api/summarize?youtube_url=https://www.youtube.com/watch?v=dQw4w9WgXcQ


#### Example Response
```json
{
  "video_id": "dQw4w9WgXcQ",
  "summary": "Summarized transcript text"
}
```

## Error Handling

- 400 Bad Request: invalid or missing parameters

- 500 Internal Server Error: transcript unavailable or model failure

---

