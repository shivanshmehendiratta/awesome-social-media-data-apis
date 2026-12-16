# Awesome Social Media Data APIs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Every way to get data out of social networks in 2026: the official APIs, what they cost and who can still get in, the third-party data APIs, open-source libraries, MCP servers for AI agents, and open datasets.

Social data access changed a lot in the last three years. X moved to paid, pay-per-use access, Reddit is closing its public Data API in March 2027, TikTok and Meta push researchers to dedicated programmes, and Bluesky and the fediverse went the other way with fully open protocols. This list tries to say plainly, per platform, what exists today and what it takes to use it.

[![Links checked](https://github.com/shivanshmehendiratta/awesome-social-media-data-apis/actions/workflows/links.yml/badge.svg)](https://github.com/shivanshmehendiratta/awesome-social-media-data-apis/actions/workflows/links.yml)
![Last reviewed](https://img.shields.io/badge/last%20reviewed-2026--11--30-2a78d6)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)](LICENSE)

**How to read it.** Facts about access and prices come from each provider's own public pages, checked on the date at the top. Within a section, entries are alphabetical. Nobody paid to be listed. Disclosure: I build [Groundsocial](https://groundsocial.dev/?ref=awesome-social-media-data-apis), which is one of the entries below; it is listed by the same rules as the rest. Corrections and additions are welcome, see [contributing](CONTRIBUTING.md).

## Contents

- [Official platform APIs](#official-platform-apis)
  - [Bluesky](#bluesky) · [Discord](#discord) · [Facebook](#facebook) · [GitHub](#github) · [Hacker News](#hacker-news) · [Instagram](#instagram) · [LinkedIn](#linkedin) · [Mastodon and the fediverse](#mastodon-and-the-fediverse) · [Pinterest](#pinterest) · [Reddit](#reddit) · [Snapchat](#snapchat) · [Stack Overflow](#stack-overflow) · [Telegram](#telegram) · [Threads](#threads) · [TikTok](#tiktok) · [Tumblr](#tumblr) · [Twitch](#twitch) · [X (Twitter)](#x-twitter) · [YouTube](#youtube) · [Music and apps](#music-and-apps) · [Search and trends](#search-and-trends)
- [Third-party data APIs](#third-party-data-apis)
  - [Multi-platform](#multi-platform)
  - [Single-platform specialists](#single-platform-specialists)
  - [Search engine results](#search-engine-results)
  - [Creator data with the creator's consent](#creator-data-with-the-creators-consent)
  - [Publishing and scheduling](#publishing-and-scheduling)
- [Open-source libraries](#open-source-libraries)
- [MCP servers for AI agents](#mcp-servers-for-ai-agents)
- [Open datasets and archives](#open-datasets-and-archives)
- [Protocols and standards](#protocols-and-standards)
- [Picking an approach](#picking-an-approach)

---

## Official platform APIs

### Bluesky

- [AT Protocol HTTP API](https://docs.bsky.app/docs/category/http-reference) - Public, unauthenticated reads for profiles, posts, threads and feeds through the public AppView. Free.
- [Firehose](https://docs.bsky.app/docs/advanced-guides/firehose) - The full network event stream over WebSocket. Free, no key.
- [Jetstream](https://github.com/bluesky-social/jetstream) - A lighter JSON version of the firehose, filterable by collection and account.

### Discord

- [Discord API](https://discord.com/developers/docs/intro) - Bots and apps read the servers they are invited to. There is no API for public discovery or for servers you are not in.

### Facebook

- [Graph API](https://developers.facebook.com/docs/graph-api/) - Data for Pages and accounts you manage, behind app review. Public content from other Pages needs the Page Public Content Access feature, which is restricted.
- [Ad Library API](https://www.facebook.com/ads/library/api/) - Ads about social issues, elections or politics, plus all ads delivered in the EU. Needs identity confirmation.
- [Meta Content Library and API](https://transparency.meta.com/researchtools/meta-content-library/) - Near-complete public Facebook and Instagram content for approved academic and non-profit researchers. Applications go through ICPSR.

### GitHub

- [REST API](https://docs.github.com/en/rest) and [GraphQL API](https://docs.github.com/en/graphql) - Repositories, users, issues, stars and events. 60 requests an hour without a token, 5,000 with one.
- [GH Archive](https://www.gharchive.org/) - Every public GitHub event since 2011, hourly, also on BigQuery.
- Trending has no official API; the [GitHub trending page](https://github.com/trending) is HTML only.

### Hacker News

- [Hacker News API](https://github.com/HackerNews/API) - Official Firebase API: items, users, top/new/best/ask/show/job lists. Free, no key, no documented rate limit.
- [HN Search API by Algolia](https://hn.algolia.com/api) - Full-text search over stories and comments, with date filters. Free.

### Instagram

- [Instagram Platform](https://developers.facebook.com/docs/instagram-platform) - For Business and Creator accounts you manage: media, insights, comments, messaging, publishing. Business Discovery reads basic public data of other professional accounts. Personal accounts and hashtag search beyond 30 unique hashtags a week are not available.
- The Instagram Basic Display API was shut down on 4 December 2024 ([Meta's notice](https://developers.facebook.com/blog/post/2024/09/04/update-on-instagram-basic-display-api/)).

### LinkedIn

- [LinkedIn API](https://learn.microsoft.com/en-us/linkedin/) - Partner programmes only (Marketing, Sales Navigator, Talent, Learning, Community Management). Sign In with LinkedIn and Share on LinkedIn are self-serve. There is no public API for profiles, jobs or posts of other members.

### Mastodon and the fediverse

- [Mastodon API](https://docs.joinmastodon.org/api/) - Every instance exposes the same REST and streaming API. Public timelines, accounts and statuses can usually be read without a token, subject to each instance's settings.
- [ActivityPub](https://www.w3.org/TR/activitypub/) - The W3C protocol behind Mastodon, Pixelfed, PeerTube, Lemmy and Threads' fediverse sharing.
- [Lemmy API](https://join-lemmy.org/docs/contributors/04-api.html) - The Reddit-like fediverse forum software.

### Pinterest

- [Pinterest API v5](https://developers.pinterest.com/docs/api/v5/) - Pins, boards and analytics for the authenticated user, plus ads. Trial access first, standard access after review.
- [Pinterest Trends](https://trends.pinterest.com/) - Web tool only; no public API.

### Reddit

- [Reddit Data API](https://support.reddithelp.com/hc/en-us/articles/16160319875092-Reddit-Data-API-Wiki) - OAuth API with a free tier of 100 queries a minute for non-commercial use; commercial use needs an agreement. Reddit stopped taking new Data API access requests on 31 October 2026 and plans to end public access in March 2027 ([TechCrunch, 30 Sep 2026](https://techcrunch.com/2026/09/30/reddit-is-killing-rss-feeds-ending-public-api-access-because-of-ai-bots/); [PPC Land](https://ppc.land/reddit-to-halt-public-data-api-access-in-march-2027-as-14-000-apps-register/)).
- [API documentation](https://www.reddit.com/dev/api) - The endpoint reference.

### Snapchat

- [Snap Marketing API](https://developers.snap.com/api/marketing-api/Ads-API/introduction) - Ads, audiences and reporting for advertisers.
- [Snap Political and Advocacy Ads Library](https://www.snap.com/en-US/political-ads) - Downloadable CSVs of political ads. No API for public Stories or Spotlight.

### Stack Overflow

- [Stack Exchange API](https://api.stackexchange.com/docs) - Questions, answers, users and tags across all Stack Exchange sites. 300 requests a day without a key, 10,000 with one.
- [Stack Exchange data dump](https://stackoverflow.co/data-licensing/) - Periodic dumps, now with licensing terms for commercial and AI use.

### Telegram

- [Bot API](https://core.telegram.org/bots/api) - HTTP API for bots; reads only chats the bot is in.
- [Telegram API (MTProto)](https://core.telegram.org/api) - The full client API, used by user clients and libraries like Telethon and TDLib. Reads public channels with a user account.

### Threads

- [Threads API](https://developers.facebook.com/docs/threads) - Publish, read your own posts and replies, insights, keyword search of public posts and profile lookup, behind Meta app review.

### TikTok

- [Research API](https://developers.tiktok.com/products/research-api/) - Public videos, comments and accounts for approved non-profit academic researchers in the US, EEA, UK and Switzerland.
- [Commercial Content API](https://developers.tiktok.com/products/commercial-content-api) - Ads and commercial content shown in the EU, under the Digital Services Act.
- [Display API](https://developers.tiktok.com/products/display-api/) and [Content Posting API](https://developers.tiktok.com/products/content-posting-api/) - Read and post for users who log in to your app. No access to other accounts.
- [TikTok Creative Center](https://ads.tiktok.com/business/creativecenter/) - Trending hashtags, songs, creators and top ads. Web tool only; no public API.

### Tumblr

- [Tumblr API](https://www.tumblr.com/docs/en/api/v2) - Blogs, posts, tags and the authenticated user's dashboard. OAuth, free with rate limits.

### Twitch

- [Twitch API (Helix)](https://dev.twitch.tv/docs/api/) - Streams, channels, clips, videos, games and chat. Free with an app token.

### X (Twitter)

- [X API](https://docs.x.com/x-api/introduction) - Pay-per-use: credits bought in the developer console and charged per resource returned (on the [pricing page](https://docs.x.com/x-api/getting-started/pricing), checked 26 Nov 2026: $0.005 per post read, $0.010 per user).

### YouTube

- [YouTube Data API v3](https://developers.google.com/youtube/v3) - Search, videos, channels, playlists, comments. Free with a default quota of 10,000 units a day; a search costs 100 units. More quota after an audit.
- [YouTube Analytics and Reporting APIs](https://developers.google.com/youtube/analytics) - Analytics for channels you own.
- Captions of other people's videos are not available through the Data API (`captions.download` needs the owner's permission).

### Music and apps

- [Spotify Web API](https://developer.spotify.com/documentation/web-api) - Artists, albums, tracks, playlists and search. Since late 2024, new apps can't use recommendations, audio features or related artists.
- [Apple Media Services RSS feeds](https://rss.marketingtools.apple.com/) - Top charts for Apple Music, App Store, books and podcasts as JSON. Free, no key.
- [iTunes Search API](https://performance-partners.apple.com/search-api) - Search Apple's catalogue. Free, about 20 calls a minute.
- [SoundCloud API](https://developers.soundcloud.com/docs/api/guide) - Tracks, playlists and users; new app registrations are limited.

### Search and trends

- [Google Trends API (alpha)](https://developers.google.com/search/apis/trends) - Official API, launched in alpha in July 2025 with limited tester access.
- [Wikimedia REST API](https://api.wikimedia.org/wiki/Getting_started_with_Wikimedia_APIs) and [pageviews](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/) - Articles and page views for every Wikipedia. Free.

---

## Third-party data APIs

These collect public data and return it over one API, so you skip per-platform approvals and quotas. Check each platform's terms for your use case; logged-out public data is the common ground.

### Multi-platform

- [Apify](https://apify.com/) - Marketplace of thousands of community and official scrapers ("Actors") for every major network, run on Apify's cloud. Pay per result or compute; free monthly credit.
- [Bright Data](https://brightdata.com/products/web-scraper/social-media-scrape) - Social media scraper APIs and ready datasets, built for bulk collection with delivery to S3, Snowflake or webhooks. From $1.50 per 1,000 records ([pricing](https://brightdata.com/pricing/web-scraper), checked 26 Nov 2026).
- [Data365](https://data365.co/) - Social media data API (Instagram, TikTok, Facebook, X and more) that collects asynchronously: you request an update, then fetch the result. Monthly plans.
- [EnsembleData](https://ensembledata.com/) - Real-time public data endpoints for TikTok, Instagram, YouTube, Snapchat, Threads and more, on plans with a daily unit allowance.
- [FeedMCP](https://feedmcp.com/) - Unified public social media and ad library API across 21 platforms (YouTube, X, Instagram, TikTok, LinkedIn, Reddit, Meta/Google/TikTok/LinkedIn ad libraries, plus Xiaohongshu, Douyin and WeChat), 193 normalized endpoints. Pay per call from $0.0003 with failed calls free and $0.10 trial credit ([pricing](https://feedmcp.com/pricing/), checked 16 Dec 2026).
- [Groundsocial](https://groundsocial.dev/?ref=awesome-social-media-data-apis) - REST API and hosted MCP server over 82 platforms (~590 endpoints), responses in each platform's own JSON shapes. Prepaid credits that don't expire, from $1.00 down to $0.40 per 1,000; 100 free credits without a card. Disclosure: mine.
- [ScrapeCreators](https://scrapecreators.com/) - Public data from TikTok, Instagram, YouTube, X, LinkedIn, Facebook, Reddit, Threads and the big ad libraries. Credit packs that never expire, no rate limits.
- [SocialCrawl](https://www.socialcrawl.dev/) - Unified social data API, 95 platforms and 806 endpoints ([llms.txt](https://www.socialcrawl.dev/llms.txt), 29 Nov 2026), with cross-platform search, creator discovery and listening. Credit packs in GBP that never expire; 100 free credits.

### Single-platform specialists

- [RedditAPIs](https://www.redditapis.com/) - Reddit reads and writes (posts, comments, votes, DMs) through hosted accounts, plus keyword monitors.
- [SocialData](https://socialdata.tools/) - X (Twitter) data API: tweets, users, search and followers, priced per item.
- [TikAPI](https://tikapi.io/) - Unofficial TikTok API: profiles, videos, comments, hashtags and music, with optional logged-in account actions.
- [TwitterAPI.io](https://twitterapi.io/) - X (Twitter) read API priced per 1,000 tweets or profiles, plus a webhook for new tweets.

### Search engine results

- [SerpApi](https://serpapi.com/) - The established multi-engine SERP API: Google, Bing, YouTube, Google Trends, Maps, Shopping and more. Monthly plans from $25 for 1,000 searches ([pricing](https://serpapi.com/pricing), checked 26 Nov 2026).
- [Serper](https://serper.dev/) - Fast, low-cost Google Search API: $1.00 per 1,000 searches at entry, $0.30 at volume ([pricing](https://serper.dev/), checked 26 Nov 2026).

### Creator data with the creator's consent

- [Phyllo](https://www.getphyllo.com/) - Creators connect their own accounts (YouTube, TikTok, Instagram, Twitch and others) and you get their first-party data and audience insights.

### Publishing and scheduling

- [Ayrshare](https://www.ayrshare.com/) - One API to post, schedule and read analytics across X, Instagram, Facebook, LinkedIn, TikTok, YouTube, Pinterest, Reddit, Threads, Bluesky and others.

---

## Open-source libraries

Python unless noted. Check each project's issues before you depend on it: scrapers break when sites change.

- [atproto](https://github.com/MarshalX/atproto) - Bluesky / AT Protocol SDK, including firehose clients.
- [@atproto/api](https://www.npmjs.com/package/@atproto/api) - Official TypeScript client for Bluesky.
- [gallery-dl](https://github.com/mikf/gallery-dl) - Downloads images and metadata from Instagram, Reddit, X, Pinterest, Tumblr and 100+ other sites.
- [google-api-python-client](https://github.com/googleapis/google-api-python-client) - Official client for the YouTube Data API and other Google APIs.
- [Instaloader](https://github.com/instaloader/instaloader) - Downloads Instagram posts, stories, comments and metadata.
- [Mastodon.py](https://github.com/halcy/Mastodon.py) - Full wrapper for the Mastodon API.
- [PRAW](https://github.com/praw-dev/praw) - The Python Reddit API Wrapper, for the official Data API.
- [Telethon](https://github.com/LonamiWebs/Telethon) - Telegram MTProto client: read public channels and groups as a user.
- [TikTok-Api](https://github.com/davidteather/TikTok-Api) - Unofficial TikTok wrapper driven by a headless browser.
- [Tweepy](https://github.com/tweepy/tweepy) - Client for the official X API v2.
- [twikit](https://github.com/d60/twikit) - Unofficial X client that works without an API key, using an account login.
- [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) - Fetches YouTube transcripts and auto-generated captions without an API key.
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - Downloads video, audio and metadata from YouTube, TikTok, X, Instagram, Twitch and thousands of other sites.

---

## MCP servers for AI agents

Model Context Protocol servers that let Claude, ChatGPT, Cursor and other agents fetch social data as tools.

- [Apify MCP server](https://github.com/apify/apify-mcp-server) - Exposes Apify Actors (including the social scrapers) as MCP tools.
- [Bright Data MCP](https://github.com/brightdata/brightdata-mcp) - Web and social scraping tools over MCP; 5,000 free requests a month (README, checked 30 Nov 2026).
- [FeedMCP MCP](https://github.com/FeedMCP/social-media-mcp) - Hosted Streamable HTTP MCP server at `https://api.feedmcp.com/mcp` exposing 193 endpoints across 21 social platforms and 4 ad libraries through 4 compact tools (`find`, `describe`, `call`, `account`); OAuth 2.1 or API key, `find` and `describe` are free without a key ([docs](https://feedmcp.com/mcp/), checked 16 Dec 2026).
- [Groundsocial MCP](https://groundsocial.dev/docs/mcp?ref=awesome-social-media-data-apis) - Hosted MCP at `https://api.groundsocial.dev/mcp` with one tool per endpoint across 82 platforms; filter with `?platforms=` to keep the tool list small. Disclosure: mine.
- [MCP Reddit server](https://github.com/Hawstein/mcp-server-reddit) - Reads Reddit front page, subreddits and threads over MCP.

---

## Open datasets and archives

- [Arctic Shift](https://github.com/ArthurHeitmann/arctic_shift) - Reddit posts and comments archive with dumps and a search API, the main successor to Pushshift for research.
- [Bluesky firehose](https://docs.bsky.app/docs/advanced-guides/firehose) - Not a dataset, but the whole network live, which makes your own dataset trivial to build.
- [GH Archive](https://www.gharchive.org/) - All public GitHub events since 2011.
- [Hacker News on BigQuery](https://console.cloud.google.com/marketplace/product/y-combinator/hacker-news) - Every story and comment, as a public BigQuery dataset.
- [social-trends-daily](https://github.com/shivanshmehendiratta/social-trends-daily) - Google trending searches, YouTube trending, TikTok trending videos and sounds, Apple Music charts, GitHub trending, Hacker News, top Reddit tech posts and Bluesky trends, collected daily into JSON and CSV history. CC BY 4.0. Disclosure: mine.
- [Wikimedia dumps](https://dumps.wikimedia.org/) - Full Wikipedia content and page view history.

---

## Protocols and standards

- [ActivityPub](https://www.w3.org/TR/activitypub/) - Federated social networking (Mastodon, Threads' fediverse sharing, PeerTube).
- [AT Protocol](https://atproto.com/) - Bluesky's open protocol: portable identity, public repositories, open firehose.
- [oEmbed](https://oembed.com/) - Embed metadata for a URL; supported by YouTube, X, TikTok, Reddit, Spotify, Vimeo and others.
- [The Open Graph protocol](https://ogp.me/) - The `og:` tags most pages publish, useful as a lowest-common-denominator profile and post preview.

---

## Picking an approach

| You need | Usually best |
|---|---|
| Your own accounts' data and analytics | The platform's official API |
| Academic research at scale | Official research programmes (TikTok Research API, Meta Content Library), then archives |
| Public data across several networks from one app or agent | A multi-platform data API or MCP server |
| Millions of records in bulk, delivered to storage | Bulk dataset providers or a scraping platform |
| One open network, everything | Its protocol: Bluesky firehose, ActivityPub, Hacker News API |
| A one-off export | An open-source library |

## License

[CC BY 4.0](LICENSE). Platform names and logos belong to their owners; nothing here is affiliated with or endorsed by them.
