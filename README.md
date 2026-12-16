# PRAW and snoowrap alternative: Reddit data with the SocialTap API

Working code for the SocialTap guides for PRAW and snoowrap users. Each program calls the published SocialTap SDK, catches the errors the endpoint can return by their classes and, on a list, walks its pages with a page and a credit guard.

Get an API key at [socialtap.dev/signup/](https://socialtap.dev/signup/?ref=gh-praw-alternative). Every account starts with 100 free credits.

## Python: replacing PRAW

PRAW needs a Reddit client ID and secret. Reddit stopped accepting new requests for them on October 31, 2026, and closes public API access in March 2027. Here is Reddit data in Python without one.

The guide: [No Reddit API Key? Read Reddit From Python Without PRAW](https://socialtap.dev/guides/praw-alternative/?ref=gh-praw-alternative)

```sh
cd python
pip install -r requirements.txt
export SOCIALTAP_API_KEY=<your key>
python reddit_subreddit_posts.py
```

## Node.js: replacing snoowrap

snoowrap was archived in March 2024, and Reddit stopped accepting requests for new API keys on October 31, 2026. Here is Reddit data in Node.js from one request, with no Reddit app.

The guide: [snoowrap Alternative: Read Reddit From Node.js in 2026](https://socialtap.dev/guides/snoowrap-alternative/?ref=gh-praw-alternative)

```sh
cd node
npm install
export SOCIALTAP_API_KEY=<your key>
node reddit_subreddit_posts.mjs
```

The code here is generated from the SocialTap SDK's own examples, so it matches the published package.

## More from SocialTap

- For other libraries: [instaloader-alternative](https://github.com/SocialTapDev/instaloader-alternative) (Instaloader and instagram-private-api), [snscrape-alternative](https://github.com/SocialTapDev/snscrape-alternative) (snscrape and twitter-scraper), [tiktokapi-alternative](https://github.com/SocialTapDev/tiktokapi-alternative) (TikTokApi and tiktok-scraper) and [youtube-transcript-api-alternative](https://github.com/SocialTapDev/youtube-transcript-api-alternative) (youtube-transcript-api and youtube-transcript).
- The SDKs: [TypeScript](https://github.com/SocialTapDev/socialtap-node), [Python](https://github.com/SocialTapDev/socialtap-python) and [Go](https://github.com/SocialTapDev/socialtap-go).
- [Docs](https://socialtap.dev/docs/?ref=gh-praw-alternative), [pricing](https://socialtap.dev/pricing/?ref=gh-praw-alternative) and [the changelog](https://socialtap.dev/docs/changelog/?ref=gh-praw-alternative).
