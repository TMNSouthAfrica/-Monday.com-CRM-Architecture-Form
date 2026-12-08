# Monday.com CRM Architecture Form

Landing page form (The Messenger Network × monday.com) that replaces the monday WorkForm at https://wkf.ms/3TkhMCn.
Static site: open `index.html` or host the folder anywhere (Netlify, Vercel, GitHub Pages, WordPress embed).

Submissions are POSTed as JSON to the Pabbly Connect webhook set in `WEBHOOK_URL` inside `index.html`.

## Payload
| key | content |
|---|---|
| form_name, submitted_at, page_url | metadata |
| admin_name, admin_email, industry | text |
| process_flow_triggers, data_collection_columns, dashboard_reporting_requirements | long text |
| process_flow_visuals_filenames, existing_spreadsheets_filenames, crm_screenshots_filenames | comma-separated file names |
| file_count | number |
| process_flow_visuals, existing_spreadsheets, crm_screenshots | arrays of `{file_name, mime_type, size_bytes, base64}` |

Files are limited to 5 MB each and 15 MB in total.

## Character artwork (`assets/agents/agent-1.png` … `agent-5.png`)
These are decorative, low-resolution placeholders cropped from screenshots of monday.com's AI-agent marketing artwork.
The characters belong to monday.com. Before going live, replace each file with an official high-resolution image
(square, at least 400 × 400 px, head-and-shoulders, plain or transparent background) from monday.com's partner/brand
resources, keeping the same file names, and confirm your partner agreement allows the use.
