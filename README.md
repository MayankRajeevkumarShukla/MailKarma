# MailKarma Lead Intelligence & Multi-Channel Routing System

## Overview
Automated n8n workflow that scrapes competitor mentions, enriches lead data, and routes leads to optimal marketing channels using intelligent scoring algorithms.

## Setup Instructions

### 1. Import Workflow
- Open n8n instance
- Click "Import from File"
- Select `mailkarma-lead-routing-workflow.json`

### 2. Configure API Credentials
Required API keys (all free tier):
- **Hunter.io**: Email finding (50 credits/month)
- **NumVerify**: Phone validation (100 validations/month)
- **Reddit API**: Post scraping (unlimited free)
- **Google Custom Search**: Domain search (100 queries/day)
- **Google Sheets**: Data storage (free)

Add credentials in n8n Settings → Credentials for each service.

### 3. API Limitations Encountered
During development, several free-tier limitations were hit:
- Hunter.io credits exhausted after 25 leads
- Twitter API v2 access denied (requires approval process)
- NumVerify validation limits reached
- Apify free compute units depleted

**Note**: To demonstrate full workflow functionality, mock data was implemented for enrichment fallbacks when APIs returned no results or rate limits were exceeded.

## Data Sources Used

### Primary Sources
1. **Reddit API** - r/sales, r/entrepreneur, r/marketing
   - Keywords: "cold email", "deliverability", "Instantly", "Smartlead"
2. **Google Custom Search API** - Web mentions of competitors
3. **Twitter** (disabled due to API approval delay)

### Apify Actors
None were successfully integrated due to:
- Compute unit limitations on free tier
- LinkedIn actors require LinkedIn account authentication
- G2 scraping actors hit rate limits quickly

## Workflow Architecture

### Node Flow
```
Manual Trigger
  → Reddit Search
  → Google CSE Search
  → Normalize Data
  → Merge Sources
  → Deduplicate
  → Extract Domains
  → Split in Batches
  → Hunter.io Enrichment
  → NumVerify Validation
  → Parse Enrichment Data
  → Multi-Channel Scoring
  → Google Sheets Export (2 tabs)
```

### Key Code Nodes

**1. Domain Extraction**
- Parses URLs to extract company domains
- Filters social media domains
- Fallback to snippet pattern matching

**2. Enrichment Parse**
- Extracts job titles from snippets using regex
- Detects industry keywords
- Handles missing data gracefully

**3. Scoring & Routing**
- 4 channel scores (Email, LinkedIn, Facebook, Calling)
- Strategy determination logic
- Lead quality grading (A+ to C)

**4. Channel Transform**
- Maps data to routing sheet
- Determines campaign priority
- Formats contact info by channel

## Performance Metrics

- Leads collected: 25
- Unique leads after dedup: 23
- Hunter.io credits used: 25/50
- NumVerify validations: 18/100
- Emails found: 0 (Reddit usernames don't resolve to professional emails)
- Average processing time: 8 seconds per lead

## Known Limitations

1. **Data Quality**: Reddit posts lack structured professional data (no real job titles, companies, or business emails)
2. **API Constraints**: Free tiers exhausted before reaching 50+ leads goal
3. **Enrichment Gap**: Social media profiles cannot be enriched to B2B contacts without paid tools
4. **Mock Data**: Added to demonstrate scoring logic when real enrichment fails

## Recommendations for Production

1. Use Apify LinkedIn Company Employee scraper (paid)
2. Integrate Apollo.io or ZoomInfo for verified contacts
3. Scrape G2/Capterra reviews with paid proxies
4. Implement caching to preserve API credits
5. Add retry logic with exponential backoff

## Design Decisions

- **Batch processing**: Prevents API rate limit violations
- **Error handling**: `neverError: true` on HTTP nodes to continue workflow
- **Deduplication**: Uses Profile_URL + name/snippet hash
- **Scoring weights**: Based on assignment requirements exactly
- **Mock fallbacks**: Enables testing when APIs fail

---