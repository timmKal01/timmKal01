# Hi,

I build small, pay-per-use [Apify](https://apify.com/m_ctim) actors that turn public data into something you can use: local business leads with website audits, YouTube transcripts, jobs from company career boards, startup funding and SEC filings, and official US government data. You run one, you pay per result, no subscription.

- Run any of them: [apify.com/m_ctim](https://apify.com/m_ctim)
- New web design leads every week: [Tidefeed](https://tidefeed.vercel.app/signals)
- Build notes and write-ups: [dev.to/timmkal01](https://dev.to/timmkal01)
- Building in public: [@TechTimmydcz](https://x.com/TechTimmydcz)

## How it fits together

```mermaid
flowchart LR
    subgraph SRC["Public sources"]
        GM["Google Maps and business websites"]
        YT["YouTube captions"]
        CAR["Company career pages"]
        GOV["SEC EDGAR and SAM.gov"]
    end

    subgraph ACT["Apify actors"]
        GF["No-Website Leads"]
        YTS["YouTube Transcripts"]
        ATS["ATS and Remote Jobs"]
        FD["Startup Funding, SEC and GovCon"]
    end

    subgraph OUT["What you get"]
        L["Leads with phone and a website audit"]
        T["Clean transcripts for AI and research"]
        H["Hiring signals by company"]
        F["Funding, filing and contract signals"]
    end

    GM --> GF --> L
    YT --> YTS --> T
    CAR --> ATS --> H
    GOV --> FD --> F

    OUT -.-> API["JSON, CSV or API in your own tools"]
    OUT -.-> MCP["AI agents over Apify MCP"]
    L -.-> TF["Tidefeed: only new leads, every week"]
```

## How I build them

- Official APIs and public data first. Google Maps, YouTube and Instagram are the exceptions: they turn away cloud servers, so Google Maps No-Website Leads and the YouTube and Instagram transcript scrapers go through Apify's residential proxies, and that cost is in the price. The TikTok scraper uses them only as a backup.
- No account logins or session cookies. The X actor runs on the official X API with your own key.
- Requests to official APIs say which tool sent them.
- Rows carry a `rowType`, so a script or an AI agent can tell data from notes and errors.
- An empty input runs a working example instead of failing.

## Actors

<!-- CATALOG:START -->

**Multiple actors** live on the Apify Store. Each link opens its Store page, where you can run it.

### Leads and websites

- [Google Maps No-Website Leads: Businesses Without Websites](https://apify.com/m_ctim/website-gap-finder) · [code](https://github.com/timmKal01/website-gap-finder)
- [Tech Stack Detector & Lead Finder: Wappalyzer Alternative](https://apify.com/m_ctim/tech-stack-lead-finder) · [code](https://github.com/timmKal01/tech-stack-lead-finder)
- [Company Buying Signals: Hiring, Tech & Contacts](https://apify.com/m_ctim/company-buying-signal-report) · [code](https://github.com/timmKal01/company-buying-signal-report)

### Events

- [Eventbrite, Meetup & Luma Events Scraper by City](https://apify.com/m_ctim/events-scraper) · [code](https://github.com/timmKal01/events-scraper)

### Video, audio and social media

- [YouTube Transcript & Subtitles Scraper | $0.65 per 1,000](https://apify.com/m_ctim/youtube-transcript-scraper) · [code](https://github.com/timmKal01/youtube-transcript-scraper)
- [YouTube Channel & Shorts Scraper: Views, Likes & Top Videos](https://apify.com/m_ctim/youtube-channel-shorts-scraper) · [code](https://github.com/timmKal01/youtube-channel-shorts-scraper)
- [TikTok Transcript & Captions Scraper | $0.90 per 1,000](https://apify.com/m_ctim/tiktok-transcript-scraper) · [code](https://github.com/timmKal01/tiktok-transcript-scraper)
- [Instagram Reels Transcript Scraper | $9 per 1,000](https://apify.com/m_ctim/instagram-reels-transcript-scraper) · [code](https://github.com/timmKal01/instagram-reels-transcript-scraper)
- [Audio to Text & Podcast Transcription | $0.36 per Hour](https://apify.com/m_ctim/audio-to-text-transcriber) · [code](https://github.com/timmKal01/audio-to-text-transcriber)
- [Viral Tweets Tracker: X (Twitter) Posts, Videos & Articles](https://apify.com/m_ctim/viral-tweets-tracker) · [code](https://github.com/timmKal01/viral-tweets-tracker)

### Jobs and hiring

- [ATS & Remote Jobs Scraper: Workday, Greenhouse, Lever, Ashby](https://apify.com/m_ctim/ats-jobs-aggregator) · [code](https://github.com/timmKal01/ats-jobs-aggregator)
- [HN Who's Hiring Scraper: Hacker News Jobs Parsed](https://apify.com/m_ctim/hn-whos-hiring-parser) · [code](https://github.com/timmKal01/hn-whos-hiring-parser)
- [Salary Data by Occupation: BLS Wages by State](https://apify.com/m_ctim/bls-occupation-wage-lookup) · [code](https://github.com/timmKal01/bls-occupation-wage-lookup)

### SEC filings and funding

- [Startup Funding Tracker: Recently Funded Companies (Form D)](https://apify.com/m_ctim/form-d-fundraising-tracker) · [code](https://github.com/timmKal01/form-d-fundraising-tracker)
- [SEC 8-K Tracker: M&A, Bankruptcy & Exec Changes](https://apify.com/m_ctim/sec-8k-material-event-tracker) · [code](https://github.com/timmKal01/sec-8k-material-event-tracker)
- [SEC Full-Text Search: Any Filing, Any Keyword](https://apify.com/m_ctim/sec-filing-full-text-search) · [code](https://github.com/timmKal01/sec-filing-full-text-search)
- [Reg A+ Offering Tracker: New SEC 1-A Filings](https://apify.com/m_ctim/sec-reg-a-offering-tracker) · [code](https://github.com/timmKal01/sec-reg-a-offering-tracker)

### US government data

- [SAM.gov Open Bids & Federal Contract Awards: GovCon Leads](https://apify.com/m_ctim/federal-contract-award-tracker) · [code](https://github.com/timmKal01/federal-contract-award-tracker)
- [Nonprofit 990 Lookup: Revenue & Expenses by EIN](https://apify.com/m_ctim/nonprofit-990-tracker) · [code](https://github.com/timmKal01/nonprofit-990-tracker)
- [NPI Lookup: Verify Healthcare Providers](https://apify.com/m_ctim/npi-registry-lookup) · [code](https://github.com/timmKal01/npi-registry-lookup)
- [GSA Per Diem Rates: Lodging & Meals by City](https://apify.com/m_ctim/gsa-per-diem-rate-lookup) · [code](https://github.com/timmKal01/gsa-per-diem-rate-lookup)
- [US Economic Calendar: CPI, NFP, GDP & FOMC Dates](https://apify.com/m_ctim/us-economic-calendar) · [code](https://github.com/timmKal01/us-economic-calendar)

### Monitoring and alerts

- [Hacker News Mention Tracker by Keyword](https://apify.com/m_ctim/hacker-news-keyword-tracker) · [code](https://github.com/timmKal01/hacker-news-keyword-tracker)
- [Blog & RSS Feed Monitor: New Post Alerts](https://apify.com/m_ctim/rss-feed-tracker) · [code](https://github.com/timmKal01/rss-feed-tracker)
- [SSL Certificate Monitor: New Certs & Subdomains](https://apify.com/m_ctim/certificate-transparency-monitor) · [code](https://github.com/timmKal01/certificate-transparency-monitor)

### Developer and research data

- [New GitHub Repos Finder by Topic & Language](https://apify.com/m_ctim/github-repo-discovery-tracker) · [code](https://github.com/timmKal01/github-repo-discovery-tracker)
- [PyPI Download Stats: Python Package Trends](https://apify.com/m_ctim/pypi-download-stats-tracker) · [code](https://github.com/timmKal01/pypi-download-stats-tracker)
- [arXiv Paper Tracker: New Preprints by Topic](https://apify.com/m_ctim/arxiv-preprint-tracker) · [code](https://github.com/timmKal01/arxiv-preprint-tracker)
- [PubMed Alert: New Papers by Keyword & Author](https://apify.com/m_ctim/pubmed-research-alert) · [code](https://github.com/timmKal01/pubmed-research-alert)

### Weather and hazards

- [US Weather Forecast & Alerts API (NWS)](https://apify.com/m_ctim/us-weather-tracker) · [code](https://github.com/timmKal01/us-weather-tracker)
- [Space Weather Alerts: Aurora & Radio Blackout](https://apify.com/m_ctim/space-weather-alert) · [code](https://github.com/timmKal01/space-weather-alert)
- [Tsunami Warning Tracker: Active NOAA Alerts](https://apify.com/m_ctim/noaa-tsunami-warning-tracker) · [code](https://github.com/timmKal01/noaa-tsunami-warning-tracker)

### Prediction markets

- [Kalshi Scraper: Top Movers, Live Odds & Trading Costs](https://apify.com/m_ctim/kalshi-market-intelligence) · [code](https://github.com/timmKal01/kalshi-market-intelligence)
- [Kalshi vs Polymarket Arbitrage: Net Profit After Fees](https://apify.com/m_ctim/kalshi-polymarket-arbitrage) · [code](https://github.com/timmKal01/kalshi-polymarket-arbitrage)

### Sports

- [Sports Betting Odds: Pinnacle, FanDuel & Bovada + Arbitrage](https://apify.com/m_ctim/sports-odds-comparison) · [code](https://github.com/timmKal01/sports-odds-comparison)

<!-- CATALOG:END -->
