# n8n Lead Finder Automation

Automated lead generation workflow built with **n8n** that searches for remote freelance data entry jobs every day and saves them directly to Google Sheets.

## How It Works
1. **Schedule Trigger:** Runs automatically every day at **12:00 PM (Noon)**.
2. **HTTP Request (Serper API):** Searches Google for `"freelance data entry remote"` leads.
3. **Split Out:** Splits the `organic` search results into individual items.
4. **Google Sheets (Append Row):** Saves each lead's Title, Link, Snippet, and `Status = New` into the **Auto Follow-Up Leads** sheet (`Sheet1`).

## Setup Instructions
1. Import `lead-finder-workflow.json` into your **n8n** instance.
2. Open the **HTTP Request** node and replace `YOUR_SERPER_API_KEY` with your own API key from [serper.dev](https://serper.dev).
3. Open the **Append row in sheet** node, connect your Google Sheets account, and select your own spreadsheet (`YOUR_GOOGLE_SHEET_ID`).
4. Click **Publish** / **Active** to start the daily schedule.
