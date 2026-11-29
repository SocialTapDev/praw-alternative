# PRAW and snoowrap alternative: Reddit data with the SocialTap API

Working code for the SocialTap guides for PRAW and snoowrap users. Each program calls the published SocialTap SDK, catches the errors the endpoint can return by their classes and, on a list, walks its pages with a page and a credit guard.

Get an API key at https://socialtap.dev/signup/. Every account starts with 100 free credits.

## Python: replacing PRAW

PRAW needs a Reddit client ID and secret, and since November 2025 Reddit gives those out only after it approves your request. Here is Reddit data in Python without one.

The guide: [No Reddit API Key? Read Reddit From Python Without PRAW](https://socialtap.dev/guides/praw-alternative/)

```sh
cd python
pip install -r requirements.txt
export SOCIALTAP_API_KEY=<your key>
python reddit_subreddit_posts.py
```

## Node.js: replacing snoowrap

snoowrap was archived in March 2024, and since November 2025 a new Reddit API key needs Reddit's approval. Here is Reddit data in Node.js from one request, with no Reddit app.

The guide: [snoowrap Alternative: Read Reddit From Node.js in 2026](https://socialtap.dev/guides/snoowrap-alternative/)

```sh
cd node
npm install
export SOCIALTAP_API_KEY=<your key>
node reddit_subreddit_posts.mjs
```

The code here is generated from the SocialTap SDK's own examples, so it matches the published package.
