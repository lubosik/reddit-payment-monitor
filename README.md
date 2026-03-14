# Reddit Payment Processing Community Monitor

A lightweight monitoring tool that helps payment processing professionals stay on top of discussions across multiple Reddit communities. Built to surface unanswered questions and under-served threads so subject matter experts can provide timely, high-quality responses.

## Problem

Small business owners frequently post payment processing questions across Reddit — account freezes, chargeback management, gateway selection, high-risk merchant accounts — and many of these posts go unanswered for hours or receive only surface-level advice. Knowledgeable professionals who could help don't have time to manually refresh 10+ subreddits throughout the day.

## What This Does

- **Monitors** public subreddit feeds (new posts) across payment processing and small business communities
- **Identifies** posts that match payment processing topics and need expert input
- **Reads** existing comment threads to understand what advice has already been provided
- **Notifies** via digest so the operator can prioritise which discussions to join
- **Posts** human-reviewed comments on behalf of the operator (never automated without review)

## How It Works

```
Subreddit feeds (.json) → Keyword detection → Comment analysis → Notification digest → Human review → Response
```

1. Polls `/new.json` endpoints every 10-15 minutes across monitored subreddits
2. Filters posts by payment processing keywords and topic relevance
3. Checks existing replies to avoid contributing to already well-answered threads
4. Sends notification with post summary and context
5. Operator reviews, writes/approves response, and the tool posts on their behalf

## Subreddits Monitored

| Subreddit | Focus |
|-----------|-------|
| r/merchantservices | Merchant accounts, payment processors |
| r/paymentprocessing | Payment gateways, processing issues |
| r/smallbusiness | General small business, including payment questions |
| r/ecommerce | Online store operations and payment setup |
| r/Entrepreneur | Business operations and vendor selection |
| r/startups | Early-stage company infrastructure |
| r/woocommerce | WooCommerce-specific payment integrations |
| r/shopify | Shopify payment and gateway questions |

## API Usage

- **Read operations**: ~95% of API calls. Polling subreddit feeds and reading comment threads.
- **Write operations**: ~5%. Human-reviewed comments only, estimated 2-5 per day.
- **Rate limiting**: Respects Reddit API rate limits with built-in delays between requests.
- **Data storage**: Only post IDs stored locally for deduplication. No user data collected or retained.

## Technical Stack

- Python 3.10+
- Reddit API (OAuth2 script application)
- SQLite (local deduplication)
- Telegram Bot API (notifications)

## What This Does NOT Do

- Send unsolicited DMs or private messages
- Post promotional content, links, or advertisements
- Generate or post content without human review
- Scrape or store personal user data
- Operate autonomously without operator oversight
- Bypass any Reddit rate limits or terms of service

## Setup

```bash
git clone https://github.com/YOUR_USERNAME/reddit-payment-monitor.git
cd reddit-payment-monitor
pip install -r requirements.txt
cp .env.example .env
# Fill in your credentials
python main.py
```

## Environment Variables

```
REDDIT_CLIENT_ID=
REDDIT_CLIENT_SECRET=
REDDIT_USERNAME=
REDDIT_PASSWORD=
REDDIT_USER_AGENT=payment-monitor/1.0 by /u/YOUR_USERNAME
```

## License

MIT
