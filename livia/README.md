# Livia PDF delivery channel

This branch path is the persistent hand-off channel for the Livia vacancy-report scheduled task.

- `livia/latest/report.pdf.b64`: RFC 4648 base64 of the verified PDF.
- `livia/latest/manifest.json`: ready marker, filename, SHA-256 and byte count.
- `livia/receipts/YYYY-MM-DD.json`: delivery evidence written only after the relay returns `ok:true`, a positive `message_id`, positive `bytes`, and the matching SHA-256.

The Vercel service is transport-only. No AI, research, or report generation runs there.
