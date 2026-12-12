# AIHOT Discord daily

Posts a concise English digest of the [AIHOT](https://aihot.news) daily report to a Discord channel each day. It runs on GitHub Actions and has no dependencies beyond Python.

The report is posted at 7:00 a.m. Eastern sharp. AIHOT publishes it at 00:00 UTC, the previous evening in Eastern time.

GitHub starts scheduled runs hours late or drops most of them, so the workflow does not rely on a run at 7:00. It checks every five minutes from 00:00 to 16:59 UTC (evening through late morning Eastern) and hourly through the afternoon. A run that starts before 7:00 builds the report at once and holds the workflow open until 7:00; a run that starts after 7 posts immediately, as a late catch-up. Later runs that day do nothing. If a report is published early, in the evening Eastern, it waits for the next morning.

A run can wait a long time, so the wait is split across two jobs: the first holds up to five hours and the second, which builds and posts, holds the rest. Both stay under GitHub's six-hour job limit. If GitHub drops every run for the whole evening and morning, the post is late or missing that day; GitHub's scheduler gives no stronger guarantee.

## Setup

1. In Discord, go to Channel Settings → Integrations → Webhooks and create a webhook.
2. Save its URL as a secret, then paste it when prompted:

   ```
   gh secret set DISCORD_WEBHOOK_URL -R Kevin09sun/aihot-discord-daily
   ```

Translation needs no key or account. It uses Google Translate's free web endpoint, sending the report in batches to keep requests low. That endpoint is unofficial and can refuse requests, so the free MyMemory API (about 5,000 characters a day) takes over when it does. If both refuse, the run fails rather than posting untranslated text, and GitHub emails you about the failed run.

## What gets posted

One compact message:

- The top story as a linked headline, with no separate summary that repeats it
- One-line headlines grouped by topic, with long headlines cut to their main clause. Each story appears only once, and quick hits that repeat an already-listed headline are dropped.
- Up to 5 quick hits (`MAX_QUICK_HITS`)
- On a quiet day AIHOT may send only a lead, with no sections or quick hits; that lead is posted on its own

The message is only split when a very long report needs more room. There are no images: preview images from source pages were usually irrelevant and made the post much longer.

All links go to the original source, never to AIHOT, and the posted report doesn't mention AIHOT by name.

## Running it manually

Under Actions → Daily AI report → Run workflow:

- **dry_run**, on by default, prints the report in the log and posts nothing.
- **force** posts again even if that report has already been posted.

## Configuration

- **Time:** `POST_HOUR`, `EASTERN`, `BUILD_LEAD_SECONDS` and the hold limits in `aihot_daily.py` set 7 a.m. Eastern and how early the report is built; the `cron` lines in `.github/workflows/daily.yml` control how often a run is started.
- **Duplicates:** the last posted date is stored in `state/last_posted.txt`.

AIHOT only serves compressed responses, so the script asks for gzip and decompresses what it receives.

## Tests

```
python -m unittest -v
```

## Usage terms

AIHOT's [public use rules](https://aihot.news/terms) allow free personal, non-commercial use. They require written permission for commercial or public redistribution, so this setup is intended for a private server only.
