# CAMX GTM Lead Automation

This project was built for a GTM Engineering Internship assignment for Precise Leads.

## Goal

Build a lightweight automation workflow that:

1. Scrapes CAMX exhibitor data
2. Enriches each company using public exhibitor profile pages
3. Generates personalized cold email first lines using an AI prompt
4. Exports the final output into Google Sheets

## Tools Used

- Google Colab
- Python
- Playwright
- BeautifulSoup
- pandas
- Google Sheets / gspread
- ChatGPT Plus for AI-assisted first-line generation

## Workflow Summary

1. Mounted Google Drive and created reusable CSV output paths.
2. Tested the assignment-provided CAMX 2025 exhibitor URL.
3. Found that the original 2025 URL redirected to the main CAMX website during implementation.
4. Used the active MapYourShow exhibitor gallery linked from the CAMX site as a documented fallback.
5. Scraped exhibitor profile links, company names, booth numbers, descriptions, and source URLs.
6. Visited exhibitor profile pages to enrich each company with website, improved description, category, and signal used.
7. Selected 15 companies with enough data for high-quality personalization.
8. Used a structured AI prompt to generate personalized first lines.
9. Exported the final output into a Google Sheet.

## Final Google Sheet Structure

The final Google Sheet contains three tabs:

1. **Final 15 Personalized Leads**
   - Final selected companies with AI-generated first lines

2. **Enriched Data**
   - Broader enriched dataset used before selecting the final 15

3. **Prompt Used**
   - Prompt, workflow explanation, tools used, and limitations

## Columns Included

- Company name
- Booth number
- Category
- Description
- Website
- LinkedIn search URL
- Signal used
- AI first line
- CAMX profile URL
- Source event
- Source URL

## Prompt Design

The prompt takes the following company data as input:

- company_name
- category
- signal_used
- description

It generates one personalized cold email first line using one clear signal.

Rules used in the prompt:

- Use one clear company-specific signal
- Avoid fake praise
- Avoid generic compliments
- Keep the first line under 30 words
- Make it relevant to a cold outreach context
- Output only the company name and first line

## LinkedIn Enrichment Note

I avoided guessing LinkedIn company-page URLs because that can create inaccurate enrichment.

Where direct LinkedIn URLs were not available from the exhibitor profile pages, I added LinkedIn search URLs as a reliable fallback.

In a production workflow, this could be replaced with verified enrichment tools such as Apollo, Clay, Clearbit, or another enrichment API.

## CAMX URL Note

The assignment referenced the CAMX 2025 MapYourShow exhibitor URL.

During implementation, that URL redirected to the main CAMX website. From the CAMX site navigation, the active exhibitor-list link pointed to the current MapYourShow exhibitor gallery, so I used that live exhibitor source and documented the fallback.

## Production Improvements

If productionized, I would add:

- Verified company enrichment APIs
- Contact-level enrichment
- Email verification
- Deduplication
- Scheduled refreshes
- Error monitoring
- Better source-ranking for LinkedIn/company URLs

## Files

- `precise_leads_camx_scraper.ipynb` — Colab notebook with scraping, enrichment, personalization mapping, and Google Sheets export logic
- `camx_final_sample.csv` — sample final output
- `prompt_used.txt` — prompt and workflow notes
