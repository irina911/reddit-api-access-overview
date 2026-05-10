# Niche Pain Finder — Reddit API Access Overview

## Project Name
**Niche Pain Finder**

## Purpose
Internal non-commercial MVP that analyzes public Reddit posts and comments to identify audience pain points, content ideas, and business angles for content creators and affiliate marketers.

## Platform
External web application with a **Next.js** frontend and **Python FastAPI** backend. This is NOT a Devvit app — it does not run inside Reddit. It is a standalone web application that accesses the Reddit Data API from an external backend service.

## Data Accessed
- Public subreddit posts (titles, body text, scores, timestamps)
- Public comments and comment threads
- Public metadata (subreddit names, post IDs, comment counts)

## Data NOT Accessed
- No private messages
- No user passwords or authentication tokens
- No vote manipulation
- No posting, commenting, or any write operations
- No automated commenting or spam
- No user profiling or tracking of individual users
- No redistribution of raw Reddit data

## Privacy & Compliance
- **No Reddit usernames or user profile data are stored.** Only source URLs, platform identifier, short text excerpts, and analysis results are retained.
- Deleted Reddit content will be removed in accordance with Reddit API policy.
- Raw data retention is kept short and minimal — only processed analysis results are stored long-term.
- The application monitors and respects Reddit rate-limit headers (`X-Ratelimit-Used`, `X-Ratelimit-Remaining`, `X-Ratelimit-Reset`).

## Authentication
- OAuth 2.0 client credentials flow
- Clear User-Agent string identifying the application per Reddit API guidelines

## Target Subreddits
Initial testing uses public posts/comments from a limited set of subreddits related to the selected research niche, such as:
- r/travel, r/solotravel
- r/smallbusiness, r/Entrepreneur
- r/NewTubers, r/youtubers
- And similar public communities depending on the research niche

The app only accesses **public subreddit content**. The exact subreddit list varies by niche but is always limited to public communities.

## Commercial Status
This is currently **non-commercial / internal testing**. If the project becomes commercial, I will request Reddit commercial API approval before launching publicly.

## Architecture Overview

```
User → Next.js Frontend → FastAPI Backend → Reddit Data API (OAuth)
                                          → Analysis Pipeline
                                          → SQLite Database (no usernames stored)
```

### Data Flow
1. User enters a research niche (e.g., "travel anxiety")
2. Backend searches relevant subreddits via Reddit Data API
3. Posts and comments are filtered locally for pain-signal phrases
4. Text excerpts are scored and deduplicated
5. Analysis results are stored (without any user identifiers)
6. Report is generated with pain clusters, content ideas, and business angles

## Source Code
The production source code is in a **private GitHub repository**. This public repo documents the API use case and platform architecture for Reddit review. Limited access or additional technical details can be provided upon request.

## Why Not Devvit?
Devvit is designed for apps that run inside Reddit (games, custom experiences, moderation tools). This project is an **external web application** that analyzes public Reddit posts and comments for internal niche research and content planning. It needs Data API access from a backend service, not an app hosted inside Reddit.
