# Publish & Schedule Examples

Scheduling publishes content to the outside world through the Buffer connection or publish endpoints set up in the user's ContentGenius account. Schedule only when the user asks. Before each call, show what will be published, where and when, and wait for a yes. Never ask for Buffer keys or social account passwords.

## Schedule a blog post

Show the user first:

```
I will schedule this content:
  Content: content-id-123, "How AI is transforming sales in 2026"
  Platform: blog
  Date: 2026-05-20 10:00 UTC
Schedule it? (yes/no)
```

After the user says yes:

```
/contentgenius publish schedule content-id-123 --platform blog --date 2026-05-20T10:00:00Z
```

## Schedule a social post

Confirm the same way, with the post text and the social profile it goes to, then:

```
/contentgenius publish schedule content-id-456 --platform social --date 2026-05-18T14:00:00Z
```

## List scheduled content

Listing only reads, so it needs no confirmation:

```
/contentgenius publish list --status scheduled
```

## List published content
```
/contentgenius publish list --status published
```
