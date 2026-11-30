# LinkedIn Jobs Scraper

Search public LinkedIn listings by keyword, location, and posting date through the hosted Actor. The Python, Node.js, curl, n8n, and MCP examples call [`deepmine/linkedin-jobs-search`](https://apify.com/deepmine/linkedin-jobs-search) on Apify.

**GitHub topics:** `linkedin-jobs-scraper` `linkedin-scraper` `job-scraper` `recruiting-automation` `mcp-server` `n8n-workflow` `apify-actor` `hiring-intelligence`

## How it works

The example collects search cards for software engineering jobs near Seattle and turns job and company details off. Enable job details when you need pay ranges or descriptions. Apify bills those details separately when delivered.

The three command line examples run the Actor and print its default dataset as a JSON array. Apify stores the results under your account, so you can inspect the dataset later or pass the JSON to another program.

## Quick start

Set `APIFY_TOKEN` in your shell using a token from [Apify integrations](https://console.apify.com/settings/integrations). Run one command from the repository root. Each command starts a separate run.

| Client | Requirement | Command |
| --- | --- | --- |
| [Python](examples/python/run.py) | Python 3.10+ | `python3 examples/python/run.py` |
| [Node.js](examples/node/run.mjs) | Node.js 20+ | `node examples/node/run.mjs` |
| [curl](examples/curl/run.sh) | Bash and curl 7.55+ | `bash examples/curl/run.sh` |

Append `--dry-run` to print the input without a token or API call, or pass the path to your JSON input. For long jobs, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the completed run's dataset. The synchronous endpoint waits up to 300 seconds.

## Actor input

The commands and n8n workflow use this [example input](examples/input.json):

```json
{
  "keywords": "software engineer",
  "location": "Seattle, Washington, United States",
  "postedWithin": "pastWeek",
  "maxResults": 10,
  "includeDetails": false,
  "includeCompanyDetails": false
}
```

Find more options in the [hosted input form](https://apify.com/deepmine/linkedin-jobs-search/input-schema). Set a small result limit while testing. Runs are billed under your Apify account.

## MCP for Claude Desktop and Cursor

These snippets launch the official [Apify MCP server](https://docs.apify.com/mcp) with `npx` and select this Actor as a tool. The MCP server requires Node.js 22 or later. Merge the `mcpServers` entry into the configuration for [Claude Desktop](mcp/claude_desktop_config.json) or [Cursor](mcp/cursor_mcp.json). Replace `YOUR_APIFY_TOKEN` in your local copy and restart the client.

Example prompt:

> Find up to 10 software engineering jobs near Seattle from the past week. Return search-card fields, with job and company details disabled.

## n8n workflow

Import [workflow.json](n8n/workflow.json) in n8n. In the **Run Actor** HTTP Request node, create or select a **Header Auth** credential with name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your actual token. Run **Manual Trigger** to fetch the default dataset. Edit the JSON body to change the search.

## Output fields

This is a real item from the November 27, 2026 benchmark with `includeDetails` enabled. The base price quick start does not request salary details. Values vary by result.

```json
{
  "title": "Software Development Engineer II, TopHat",
  "company": "Amazon",
  "location": "Bellevue, WA",
  "salary": "$143,700 - $194,400 per year",
  "salaryMin": 143700,
  "salaryMax": 194400,
  "salaryCurrency": "USD",
  "employmentType": "Full-time",
  "workplaceType": "On-site",
  "jobUrl": "https://www.linkedin.com/jobs/view/software-development-engineer-ii-tophat-at-amazon-4493227688"
}
```

| Field | Meaning |
| --- | --- |
| `title` | Job title as published. |
| `company` | Hiring company shown in the listing. |
| `location` | Location shown in the listing. |
| `salary` | Display pay range when available with details. |
| `salaryMin` | Lower end of the pay range. |
| `salaryMax` | Upper end of the pay range. |
| `salaryCurrency` | Pay currency. |
| `employmentType` | Employment type when available. |
| `workplaceType` | Workplace classification when available. |
| `jobUrl` | Public listing URL. |

See the [Actor page](https://apify.com/deepmine/linkedin-jobs-search) for more fields. Apify datasets can also be exported as CSV or XLSX.

## Pricing

USD per 1,000 results or events, checked against [Apify pricing](https://apify.com/deepmine/linkedin-jobs-search/pricing) on November 30, 2026 (UTC). The table uses the API's tier names. Your Apify account tier determines the rate.

| Event | FREE | BRONZE | SILVER | GOLD |
| --- | ---: | ---: | ---: | ---: |
| Base (jobs) | $0.39 | $0.29 | $0.25 | $0.22 |
| Job details (additional) | $0.20 | $0.20 | $0.20 | $0.20 |
| Company details (additional) | $0.29 | $0.29 | $0.29 | $0.29 |

Both detail events are optional. The quick start disables them. If you omit `includeDetails`, it defaults to `true`. See the Store page for current rates.

## Benchmark

Historical Apify cloud measurements, November 27, 2026. Seattle software engineers and remote US data analysts. Both enabled job details and left company details off. The suite targeted 10 rows per case. Times are means for reported runs; field fill is the share of selected fields that had values. N/A means there was no measurement.

| Actor | Mean time | Field fill | Complete cases |
| --- | ---: | ---: | ---: |
| `deepmine/linkedin-jobs-search` | 12.97 s | 92.1% | 2/2 |
| `curious_coder/linkedin-jobs-scraper` | 34.20 s | 80.0% | 2/2 |
| `valig/linkedin-jobs-scraper` | 6.60 s | 80.0% | 2/2 |

Inspect the [historical inputs](bench/cases.json) with `python3 bench/reproduce.py --dry-run`. Run `python3 bench/reproduce.py` to replay both inputs on the current build and measure wall time and row count. Replay starts two billable runs. Times and results can change as sources update.

## FAQ

### Do I need a LinkedIn login or cookies?

No. The examples send your Apify API token and search public listings.

### How do I limit the search to recent jobs?

Set `postedWithin` to `past24Hours` or `pastWeek`. Use `keywords` and `location` to narrow the search.

### Can I get salary ranges and descriptions?

Enable `includeDetails`. The salary fields can be null when listings omit pay. Job details have a separate charge.

### How much do 50,000 listings cost?

Base job events cost $14.50 on BRONZE or $11.00 on GOLD. If all 50,000 include job details, add $10.00. If all also include company details, add another $14.50.

### What is the difference between job and company details?

`includeDetails` opens job pages. `includeCompanyDetails` requests company information such as industry and website. Each has its own event rate.

## Local checks

Install `pytest` and `jsonschema`, then run `python3 -m pytest -q` with Node.js and Bash on your path. The tests use captured schema constraints and do not run the Actor. Set `COMPANION_CHECK_LIVE=1` to also compare the examples and pricing snapshot with public Apify metadata.

The companion code is available under the [MIT License](LICENSE).
