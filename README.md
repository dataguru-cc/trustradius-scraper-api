# TrustRadius Scraper API

Scrape TrustRadius with a JSON API. This repo has working Python examples for DataGuru's TrustRadius scraper APIs: TrustRadius Software Details and TrustRadius Software Search.

[DataGuru](https://dataguru.cc) runs the scraping, proxies, retries and parsing, and returns clean JSON. You pay only for successful requests, from $0.0008 per request, out of a prepaid balance: no subscription. New accounts get $1.00 of free credit.

## TrustRadius APIs

| API | What it returns | Price | Page |
| --- | --- | --- | --- |
| [TrustRadius Software Details](#trustradius-software-details) | Get a software product's TrustRadius profile and reviews from its URL, including score, rating and review counts, star distribution, vendor, categories, review insights with pros and cons, reviewer breakdowns, installations by industry and a page of reviews with reviewer details. | $0.0008 | [https://dataguru.cc/apis/trustradius-software-details/](https://dataguru.cc/apis/trustradius-software-details/) |
| [TrustRadius Software Search](#trustradius-software-search) | Search TrustRadius by keyword and get matching business software with star scores, rating and review counts, Top Rated categories, primary category and a short description. | $0.012 | [https://dataguru.cc/apis/trustradius-software-search/](https://dataguru.cc/apis/trustradius-software-search/) |

## Quick start

1. Create a free account and an API key at [dashboard.dataguru.cc](https://dashboard.dataguru.cc).
2. Install and run:

```bash
git clone https://github.com/dataguru-cc/trustradius-scraper-api.git
cd trustradius-scraper-api
pip install -r requirements.txt
export DATAGURU_API_KEY="your key"
python examples/sdk_example.py trustradius-software-details
```

## Examples

Every example covers all 2 TrustRadius APIs. Pass an API name to run just one; with no name each script runs them all, and each call is billed at the price above.

| File | Style | Run |
| --- | --- | --- |
| [`examples/sdk_example.py`](examples/sdk_example.py) | [DataGuru Python SDK](https://github.com/dataguru-cc/dataguru-python) (`pip install dataguru-sdk`), one function per API, saves JSON to `output/` | `python examples/sdk_example.py` |
| [`examples/requests_example.py`](examples/requests_example.py) | Plain `requests`, synchronous | `python examples/requests_example.py` |
| [`examples/async_example.py`](examples/async_example.py) | `asyncio` + `httpx`, concurrent with a limit | `python examples/async_example.py` |
| [`examples/scrapy_spider.py`](examples/scrapy_spider.py) | Scrapy spider, items to JSON/CSV | `scrapy runspider examples/scrapy_spider.py -O trustradius.json` |

All requests use the header `Authorization: Api-Key YOUR_API_KEY`. Errors return `{"success": false, "error": {"code", "message", "request_id"}}`, with HTTP 402 when the balance runs out and 429 (with `Retry-After`) when rate limited. Failed requests are not charged.

## API reference

### TrustRadius Software Details

Get a software product's TrustRadius profile and reviews from its URL, including score, rating and review counts, star distribution, vendor, categories, review insights with pros and cons, reviewer breakdowns, installations by industry and a page of reviews with reviewer details.

- Endpoint: `POST https://api.dataguru.cc/api/v1/trustradius/software/details`
- Price: $0.0008 per successful request ($0.80 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/trustradius-software-details/
- Documentation: https://dataguru.cc/documentation/trustradius-software-details/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | no | Two-letter country code to fetch the page from (default US). |
| `page` | integer | no | Reviews page (10 reviews per page). Default: `1`. |
| `product_url` | string | yes | Full TrustRadius product URL (e.g. https://www.trustradius.com/products/hubspot-crm/reviews). |

**Response fields:** `product_id`, `name`, `slug`, `url`, `homepage`, `logo`, `vendor`, `categories`, `score`, `score_scale`, `ratings_count`, `review_count`, `star_distribution`, `review_insights`, `reviewer_company_sizes`, `reviewer_roles`, `reviewer_countries`, `installations`, `page`, `total_pages`, `reviews`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/trustradius/software/details" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_url": "https://www.trustradius.com/products/hubspot-crm/reviews"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "product_id": "552826bca2f0781500fa6c87",
  "name": "HubSpot CRM",
  "slug": "hubspot-crm",
  "url": "https://www.trustradius.com/products/hubspot-crm/reviews",
  "homepage": "https://www.hubspot.com/products/crm",
  "logo": "https://media.trustradius.com/product-logos/kG/MD/54OQMXSHX37V-180x180.PNG",
  "vendor": {
    "id": "5061d92eec3bbf02000000cb",
    "name": "HubSpot",
    "homepage": "https://www.hubspot.com",
    "logo": "https://media.trustradius.com/vendor-logos/ZJ/Zr/DR3HTSJJBX3N-180x180.PNG"
  },
  "categories": [
    {
      "name": "Customer Relationship Management (CRM)",
      "url": "https://www.trustradius.com/categories/crm"
    }
  ],
  "score": 8.5,
  "score_scale": 10,
  "ratings_count": 5576,
  "review_count": 1770,
  "star_distribution": {
    "5": 1219,
    "4": 491,
    "3": 43,
    "2": 10,
    "1": 7
  },
  "review_insights": {
    "title": "Insights from HubSpot CRM Reviewers",
    "based_on": "Based on 66 verified reviews published in the last 18 months",
    "summary": "HubSpot CRM is primarily utilized by organizations to manage and track customer interactions, leads, and sales processes, addressing business problems related to scattered information and inefficient workflows. It serves as a central hub for customer and lead data, fostering collaboration across sales, marketing, and support teams. In TrustRadius reviews, its robust capabilities for contact and…",
    "pros": [
      "Seamless integrations with various external applications",
      "Robust contact and customer data management",
      "Effective workflow automation for tasks and email sequences",
      "Significant time savings through process streamlining",
      "Simple and visual pipeline and deal management"
    ],
    "cons": [
      "High pricing model, particularly for advanced features and upgrades",
      "Limited flexibility and customization in reporting and analytics",
      "Clunky or limited integrations with specific third-party tools",
      "Platform navigation and overall complexity can be challenging",
      "Desire for more flexible and native automation options"
    ]
  },
  "reviewer_company_sizes": [
    {
      "value": "small",
      "count": 951
    },
    {
      "value": "medium",
      "count": 741
    },
    {
      "value": "large",
      "count": 78
    }
  ],
  "reviewer_roles": [
    {
      "value": "User",
      "count": 1736
    },
    {
      "value": "Support",
      "count": 559
    },
    {
      "value": "Manager",
      "count": 436
    }
  ],
  "reviewer_countries": [
    {
      "value": "USA",
      "count": 933
    },
    {
      "value": "CAN",
      "count": 158
    },
    {
      "value": "IND",
      "count": 110
    }
  ],
  "installations": {
    "total": 52985,
    "updated": "2026-12-15T12:41:23.372Z",
    "by_industry": [
      {
        "industry": "Professional, Scientific, and Technical Services",
        "naics_code": "54",
        "companies": 11290,
        "share_percent": 21.3
      },
      {
        "industry": "Information",
        "naics_code": "51",
        "companies": 6503,
        "share_percent": 12.3
      }
    ]
  },
  "page": 1,
  "total_pages": 177,
  "reviews": [
    {
      "id": "hubspot-crm-2026-12-02-13-09-31-306",
      "url": "https://www.trustradius.com/reviews/hubspot-crm-2026-12-02-13-09-31-306",
      "title": "HubSpot CRM - good and also needs work",
      "rating": 8.0,
      "date": "2026-12-14T18:57:43.398Z",
      "source": "Incentivized",
      "verification": "Vetted Review",
      "use_cases": "We use HubSpot CRM to organize our clients, their needs, our outreach & communication, as well as our marketing planning/campaigns. The product addresses the fact that we previously had at least 5-10 platforms to go to & through in order to get a complete picture of our clients, their needs, their current products, our marketing initiatives, etc.",
      "pros": [
        "Marketing Studio gives a full, actionable, trackable view of marketing campaigns",
        "Segmentation/lists & workflows help us to automate the things we know are coming so that we can focus on the day-to-day",
        "Breeze/their AI assistant is helpful for new team members, as well as on-the-fly questions around the screen you're on & the best practices for actions we could take.",
        "Agents are easy to build & deploy",
        "My support team has always been easy to connect with and helpful in finding answers."
      ],
      "cons": [
        "Agents are great but the credit model Definitely needs work",
        "Breeze is very helpful but can also tell you it \"can do\" things it can't do",
        "I sign up for a Lot of their Betas, which are amazing but also, it sometimes feels like departments are building too separate from one another to give a cohesive feel across the platform"
      ],
      "likelihood_to_recommend": "I think HubSpot CRM is well suited for a business willing to put in some time upfront to learn ALL that they have to offer. It's a lot but it's worth it for the right company looking to do all things from one platform with a well-built AI assistant built in. It offers a good amount of customization opportunity. That can also be a detriment to those looking to just plug & play, as folks can get…",
      "other_answers": {},
      "reviewer": {
        "name": "Tracy Siri",
        "job_title": "CMO+",
        "job_type": "C-Level Executive",
        "department": "Finance and Accounting",
        "company": "concierge wealth management",
        "company_size": "1-10 employees",
        "industry": null,
        "headline": "CMO+ in Finance and Accounting at concierge wealth management (1-10 employees)",
        "years_experience": 5,
        "profile_url": "https://www.trustradius.com/users/6b106c7d6f61c3dac4b5944a"
      }
    },
    {
      "id": "hubspot-crm-2026-11-17-14-45-43-538",
      "url": "https://www.trustradius.com/reviews/hubspot-crm-2026-11-17-14-45-43-538",
      "title": "Best in class",
      "rating": 10.0,
      "date": "2026-12-08T18:29:12.815Z",
      "source": "Incentivized",
      "verification": "Vetted Review",
      "use_cases": "I work in Marketing and use HubSpot CRM as the backbone of our Marketing operations. We use the HubSpot CRM to track both customers and prospects down the funnel, build targeted lists, see touchpoint activity to understand what marketing activities are making an impact etc.",
      "pros": [
        "User friendly interfact",
        "Centralized tracking so Marketing & Sales work on the same data",
        "Integrated with our other tools"
      ],
      "cons": [
        "Nothing major - it's best in class",
        "Sometimes it's tricky to build the reports I want to see, but I use the Hubspot MCP with Claude and view it there",
        "Mismatch between contact & company properties"
      ],
      "likelihood_to_recommend": "I think it's well suited to all enterprise teams and wouldn't point out any specific scenarios to not use it.",
      "other_answers": {},
      "reviewer": {
        "name": "Roxy Kaye",
        "job_title": "Director of Integrated Marketing",
        "job_type": "Employee",
        "department": "Marketing",
        "company": "Agora",
        "company_size": "51-200 employees",
        "industry": null,
        "headline": "Director of Integrated Marketing in Marketing at Agora (51-200 employees)",
        "years_experience": 5,
        "profile_url": "https://www.trustradius.com/users/6afaeea718be3ab85ee7d71d"
      }
    },
    {
      "id": "hubspot-crm-2026-11-05-09-14-34-107",
      "url": "https://www.trustradius.com/reviews/hubspot-crm-2026-11-05-09-14-34-107",
      "title": "HubSpot CRM Overview",
      "rating": 8.0,
      "date": "2026-11-09T18:53:00.990Z",
      "source": "Incentivized",
      "verification": "Vetted Review",
      "use_cases": "We mostly used HubSpot CRM as an email automation tool for customer specific campaigns. We used it because of it's analytics and it proposed 'high deliverability' usecase. It also had feedback or form (cannot specifically recall) option and that was very useful for getting customer NPS survey campaigns as it allowed our customers to select the number inside the campaign itself.",
      "pros": [
        "Email Analytics (geography, digital footprints, age)",
        "Email Automation",
        "Easy form and Survey building capabilities"
      ],
      "cons": [
        "Inbuilt email/domain warmup setting",
        "Enhanced Email activity based CRM",
        "Email sentiment analysis (AI-feature)"
      ],
      "likelihood_to_recommend": "I don't want to compare, but have to say, HubSpot CRM looks like Salesforce's younger brother, who dresses well (the UI is polished) and tries to be like his elder brother(UX and Capabilites of SFDC are unmatched).\nThen again, both are two different CRMs and that's just what I think. Salesforce is for when you're unable to handle the pace at which you're scaling whereas HubSpot CRM is for an…",
      "other_answers": {},
      "reviewer": {
        "name": "Anshul Kumar",
        "job_title": "Senior Analyst - ABM Outbound",
        "job_type": "Strategist",
        "department": "Marketing",
        "company": "HighRadius",
        "company_size": "1001-5000 employees",
        "industry": null,
        "headline": "Senior Analyst - ABM Outbound in Marketing at HighRadius (1001-5000 employees)",
        "years_experience": 2,
        "profile_url": "https://www.trustradius.com/users/6ae094cf8bf3dab4bd2a94d7"
      }
    }
  ],
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "TrustRadius Software Details",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### TrustRadius Software Search

Search TrustRadius by keyword and get matching business software with star scores, rating and review counts, Top Rated categories, primary category and a short description.

- Endpoint: `POST https://api.dataguru.cc/api/v1/trustradius/software/search`
- Price: $0.012 per successful request ($12.00 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/trustradius-software-search/
- Documentation: https://dataguru.cc/documentation/trustradius-software-search/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | integer | no | Maximum number of products to return (1-25). Default: `25`. |
| `location` | string | no | Two-letter country code to search from (default US). |
| `page` | integer | no | Results page (25 products per page). Default: `1`. |
| `query` | string | yes | Software keywords or a product name, e.g. "crm" or "project management". |
| `sort` | string | no | Sort order - relevant, reviews (most reviewed), positive (highest rated), critical (lowest rated) or alpha (name). Default: `relevant`. Allowed: `relevant`, `reviews`, `positive`, `critical`, `alpha`. |

**Response fields:** `query`, `sort`, `page`, `search_url`, `total_results`, `result_count`, `results`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/trustradius/software/search" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "crm"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "query": "hubspot",
  "sort": "relevant",
  "page": 1,
  "search_url": "https://www.trustradius.com/search?t=product&q=hubspot",
  "total_results": 304,
  "result_count": 24,
  "results": [
    {
      "position": 1,
      "name": "HubSpot Academy",
      "slug": "hubspot-academy",
      "url": "https://www.trustradius.com/products/hubspot-academy/reviews",
      "logo": "https://media.trustradius.com/product-logos/sN/3J/I810AKO1I1H4-180x180.JPEG",
      "star_rating": 4.5,
      "ratings_count": 112,
      "review_count": 8,
      "has_score": true,
      "customer_verified": false,
      "top_rated_in": [],
      "primary_category": {
        "name": "eLearning Content Providers",
        "url": "https://www.trustradius.com/elearning-content"
      },
      "alternatives_url": "https://www.trustradius.com/products/hubspot-academy/competitors",
      "description": "HubSpot Academy is a free online training for inbound marketing, sales, and customer service professionals. This eLearning platform, that is available"
    },
    {
      "position": 2,
      "name": "HubSpot CRM",
      "slug": "hubspot-crm",
      "url": "https://www.trustradius.com/products/hubspot-crm/reviews",
      "logo": "https://media.trustradius.com/product-logos/kG/MD/54OQMXSHX37V-180x180.PNG",
      "star_rating": 4.5,
      "ratings_count": 5576,
      "review_count": 1780,
      "has_score": true,
      "customer_verified": true,
      "top_rated_in": [
        "Customer Relationship Management (CRM)",
        "Contact Management",
        "Lead Management",
        "Quote to Cash"
      ],
      "primary_category": {
        "name": "Customer Relationship Management (CRM)",
        "url": "https://www.trustradius.com/crm"
      },
      "alternatives_url": "https://www.trustradius.com/products/hubspot-crm/competitors",
      "description": "HubSpot’s CRM enables growth-minded businesses to optimize their relationships with leads and customers. Through harnessing the power of carefully crafted"
    },
    {
      "position": 4,
      "name": "HubSpot Service Hub",
      "slug": "hubspot-service-hub",
      "url": "https://www.trustradius.com/products/hubspot-service-hub/reviews",
      "logo": "https://media.trustradius.com/product-logos/GP/rr/STBNKNXHND81-180x180.PNG",
      "star_rating": 4.0,
      "ratings_count": 60,
      "review_count": 18,
      "has_score": true,
      "customer_verified": false,
      "top_rated_in": [],
      "primary_category": {
        "name": "Help Desk",
        "url": "https://www.trustradius.com/help-desk"
      },
      "alternatives_url": "https://www.trustradius.com/products/hubspot-service-hub/competitors",
      "description": "HubSpot Service Hub aims to bring customer service data and channels together in one place, and helps scale support through automation and self-service … Feedback collection by providing these capabilities within the unified HubSpot environment. Who Should Use Service Hub:Service Hub is desig"
    }
  ],
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "TrustRadius Software Search",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

## More

- Python SDK and examples for all DataGuru APIs: [github.com/dataguru-cc/dataguru-python](https://github.com/dataguru-cc/dataguru-python) ([docs](https://dataguru-python.readthedocs.io/))
- Every API, with a live playground: [https://dataguru.cc/apis/](https://dataguru.cc/apis/)
- Use DataGuru from Claude, ChatGPT or Cursor through the MCP server: [https://dataguru.cc/mcp/](https://dataguru.cc/mcp/)
- Run thousands of inputs from a CSV at half price with batch jobs: [https://dataguru.cc/documentation/](https://dataguru.cc/documentation/)
- Other scraper APIs: [1688](https://github.com/dataguru-cc/1688-scraper-api), [Airbnb](https://github.com/dataguru-cc/airbnb-scraper-api), [Alibaba](https://github.com/dataguru-cc/alibaba-scraper-api), [AliExpress](https://github.com/dataguru-cc/aliexpress-scraper-api), [Amazon](https://github.com/dataguru-cc/amazon-scraper-api), [Apple App Store](https://github.com/dataguru-cc/apple-app-store-scraper-api), [arXiv](https://github.com/dataguru-cc/arxiv-scraper-api), [ASOS](https://github.com/dataguru-cc/asos-scraper-api), [Best Buy](https://github.com/dataguru-cc/best-buy-scraper-api), [Booking.com](https://github.com/dataguru-cc/booking-scraper-api), [Brave Search](https://github.com/dataguru-cc/brave-search-scraper-api), [CA State Bar](https://github.com/dataguru-cc/california-state-bar-scraper-api), [Capterra](https://github.com/dataguru-cc/capterra-scraper-api), [CoinGecko](https://github.com/dataguru-cc/coingecko-scraper-api), [CoinMarketCap](https://github.com/dataguru-cc/coinmarketcap-scraper-api), [Companies House](https://github.com/dataguru-cc/companies-house-scraper-api), [Costco](https://github.com/dataguru-cc/costco-scraper-api), [CourtListener](https://github.com/dataguru-cc/courtlistener-scraper-api), [Crunchbase](https://github.com/dataguru-cc/crunchbase-scraper-api), [Direct Macro](https://github.com/dataguru-cc/direct-macro-scraper-api), [Discord](https://github.com/dataguru-cc/discord-scraper-api), [DoorDash](https://github.com/dataguru-cc/doordash-scraper-api), [eBay](https://github.com/dataguru-cc/ebay-scraper-api), [Etsy](https://github.com/dataguru-cc/etsy-scraper-api), [Expedia](https://github.com/dataguru-cc/expedia-scraper-api), [Fiverr](https://github.com/dataguru-cc/fiverr-scraper-api), [FL Attorneys](https://github.com/dataguru-cc/florida-attorneys-scraper-api), [Flipkart](https://github.com/dataguru-cc/flipkart-scraper-api), [GitHub](https://github.com/dataguru-cc/github-scraper-api), [Glassdoor](https://github.com/dataguru-cc/glassdoor-scraper-api), [Google Flights](https://github.com/dataguru-cc/google-flights-scraper-api), [Google Patents](https://github.com/dataguru-cc/google-patents-scraper-api), [Google Play](https://github.com/dataguru-cc/google-play-scraper-api), [Google Scholar](https://github.com/dataguru-cc/google-scholar-scraper-api), [Google Search](https://github.com/dataguru-cc/google-search-scraper-api), [Grubhub](https://github.com/dataguru-cc/grubhub-scraper-api), [Home Depot](https://github.com/dataguru-cc/home-depot-scraper-api), [Hotels.com](https://github.com/dataguru-cc/hotels-com-scraper-api), [Instagram](https://github.com/dataguru-cc/instagram-scraper-api), [Investing.com](https://github.com/dataguru-cc/investing-com-scraper-api), [Justia](https://github.com/dataguru-cc/justia-scraper-api), [Kayak](https://github.com/dataguru-cc/kayak-scraper-api), [Kick](https://github.com/dataguru-cc/kick-scraper-api), [Lazada](https://github.com/dataguru-cc/lazada-scraper-api), [LinkedIn](https://github.com/dataguru-cc/linkedin-scraper-api), [MarketWatch](https://github.com/dataguru-cc/marketwatch-scraper-api), [Mercado Libre](https://github.com/dataguru-cc/mercado-libre-scraper-api), [Monster](https://github.com/dataguru-cc/monster-scraper-api), [NY Attorneys](https://github.com/dataguru-cc/new-york-attorneys-scraper-api), [OpenCorporates](https://github.com/dataguru-cc/opencorporates-scraper-api), [OpenTable](https://github.com/dataguru-cc/opentable-scraper-api), [PACER](https://github.com/dataguru-cc/pacer-scraper-api), [Pennsylvania Attorneys](https://github.com/dataguru-cc/pennsylvania-attorneys-scraper-api), [PitchBook](https://github.com/dataguru-cc/pitchbook-scraper-api), [Product Hunt](https://github.com/dataguru-cc/product-hunt-scraper-api), [PubMed](https://github.com/dataguru-cc/pubmed-scraper-api), [Reddit](https://github.com/dataguru-cc/reddit-scraper-api), [Redfin](https://github.com/dataguru-cc/redfin-scraper-api), [Resy](https://github.com/dataguru-cc/resy-scraper-api), [Rightmove](https://github.com/dataguru-cc/rightmove-scraper-api), [SEC EDGAR](https://github.com/dataguru-cc/sec-edgar-scraper-api), [Seeking Alpha](https://github.com/dataguru-cc/seeking-alpha-scraper-api), [SHEIN](https://github.com/dataguru-cc/shein-scraper-api), [Shopee](https://github.com/dataguru-cc/shopee-scraper-api), [Skyscanner](https://github.com/dataguru-cc/skyscanner-scraper-api), [Stack Overflow](https://github.com/dataguru-cc/stack-overflow-scraper-api), [State Bar of Texas](https://github.com/dataguru-cc/state-bar-of-texas-scraper-api), [Taobao](https://github.com/dataguru-cc/taobao-scraper-api), [Target](https://github.com/dataguru-cc/target-scraper-api), [TikTok](https://github.com/dataguru-cc/tiktok-scraper-api), [TradingView](https://github.com/dataguru-cc/tradingview-scraper-api), [TripAdvisor](https://github.com/dataguru-cc/tripadvisor-scraper-api), [Trulia](https://github.com/dataguru-cc/trulia-scraper-api), [Twitch](https://github.com/dataguru-cc/twitch-scraper-api), [Uber Eats](https://github.com/dataguru-cc/uber-eats-scraper-api), [Upwork](https://github.com/dataguru-cc/upwork-scraper-api), [USPTO](https://github.com/dataguru-cc/uspto-scraper-api), [Vrbo](https://github.com/dataguru-cc/vrbo-scraper-api), [Walmart](https://github.com/dataguru-cc/walmart-scraper-api), [Wayfair](https://github.com/dataguru-cc/wayfair-scraper-api), [WIPO](https://github.com/dataguru-cc/wipo-scraper-api), [X (Twitter)](https://github.com/dataguru-cc/twitter-scraper-api), [Yahoo Finance](https://github.com/dataguru-cc/yahoo-finance-scraper-api), [Yelp](https://github.com/dataguru-cc/yelp-scraper-api), [YouTube](https://github.com/dataguru-cc/youtube-scraper-api), [Zillow](https://github.com/dataguru-cc/zillow-scraper-api), [ZoomInfo](https://github.com/dataguru-cc/zoominfo-scraper-api), [Zoopla](https://github.com/dataguru-cc/zoopla-scraper-api)

## License

The example code is MIT licensed. Use of the DataGuru API is subject to the [terms of service](https://dataguru.cc/terms/).
