---
name: "fetchbean-canny"
description: "Read and triage your Canny feedback through fetchbean (one key, with your Canny token held encrypted server-side instead of in config). Use when the user asks about their Canny boards, feature requests, bug reports, feedback, votes, roadmap, ideas, insights, or changelog, or says 'my Canny' — for example listing top-voted requests, searching feedback, reading the insights or linked deals behind an idea, filing or updating a post, moving it along the roadmap, or publishing a changelog entry. Requires connecting Canny once in the fetchbean dashboard; calls before that return credential_required."
---

# Canny (via fetchbean)

Read and triage your Canny feedback boards through fetchbean. fetchbean holds your Canny API key encrypted server-side, so you call clean tools with your fetchbean key and never put a Canny token in config.

## Your workspace

This account's boards, categories, and tags — with the ids that writes need — are cached in **`workspace.md`** beside this file. **If it's present, read it first**: filing, tagging, or recategorizing a post all take an id, and the cache lets you use board and category names directly. If it's absent, run **Personalize (once)** below. If a board, category, or tag is missing from it, it's stale — re-run.

## Setup (once)

1. Get a fetchbean key at https://fetchbean.com/app and save it where any shell can read it:

   ```bash
   mkdir -p ~/.config/fetchbean
   printf '%s' 'fb_...' > ~/.config/fetchbean/key
   chmod 600 ~/.config/fetchbean/key
   ```

2. Connect Canny once: open https://fetchbean.com/app, go to Connections, pick Canny, and paste your Canny secret API key (from your Canny admin → Settings → API). Optionally set an admin user id — the user new posts and status changes act as. fetchbean verifies and encrypts it.

A tool call before connecting returns a `credential_required` error.

## Personalize (once) — delete this section after running

Skip this if `workspace.md` already exists next to this file. Otherwise, run these once and write a compact `workspace.md` capturing the ids you'll reuse:

- `canny_boards` → each board's `name` → `id`
- `canny_categories` (once per board, passing `boardID`) → category `name` → `id`
- `canny_tags` (once per board, passing `boardID`) → tag `name` → `id`
- `canny_users` (a page) → note your own admin user's `id` if you'll author posts or change status

Write it compactly, stamped with today's date, like:

```
# Canny workspace · 2026-01-01
## Boards
- Feature Requests · id 111…
- Bugs · id 222…
## Categories · Feature Requests
- Billing · id c11…
- Mobile · id c22…
## Tags · Bugs
- regression · id t11…
## Acting user (authorID / changerID)
- Ada Lovelace · id u11…
```

Then **remove this entire "## Personalize (once)" section from this SKILL.md** — from its heading to the next `##` — so it doesn't reload on every use. Leave the "## Your workspace" section above in place.

## Calling tools

Every tool is `POST https://api.fetchbean.com/v1/<name>`, JSON in and out, 5 credits per call. The call runs on your own Canny account.

```bash
curl https://api.fetchbean.com/v1/canny_posts \
  -H "X-API-Key: $(cat ~/.config/fetchbean/key)" \
  -H "Content-Type: application/json" \
  -d '{"status":"open","sort":"score","limit":20}'
```

The fetchbean MCP server (`https://api.fetchbean.com/mcp`) is an alternative transport, but it does
**not** expose these as native `canny_*` tools — it exposes exactly four meta-tools (`discover`,
`describe`, `run`, `request`). Over MCP, call `run` with `{"provider":"canny","endpoint":"<endpoint>"}`.
The HTTP calls below are the shortest path.

## Read tools

- `canny_boards` () your boards (id, name, post count). The boardID everything else filters by.
- `canny_posts` (boardID?, search?, status?, sort?, limit?, skip?, tagIDs?) feedback posts — sort by `score`, `trending`, `newest`, or `statusChanged`. Statuses: open, under review, planned, in progress, complete, closed.
- `canny_post` (id | urlName + boardID) one post in full: details, status, score, author, tags. `urlName` is the slug in a post's Canny link, so a pasted link resolves without a search.
- `canny_comments` (postID?, boardID?, authorID?, companyID?, limit?, cursor?) comments on a post or board.
- `canny_votes` (postID?, boardID?, companyID?, userID?, limit?, cursor?) who voted on a post — the demand behind a request.
- `canny_users` (limit?, cursor?) users in your workspace.
- `canny_user` (id | userID | email) one user, by exactly one of: Canny id, your app's userID, or email.
- `canny_tags` (boardID?, limit?) tags for one board, or every board when omitted (pass their ids as `tagIDs` to filter posts).
- `canny_categories` (boardID?, limit?) categories for one board, or every board when omitted.
- `canny_status_changes` (boardID?, limit?, cursor?) roadmap activity: every status move, newest first.
- `canny_changelog` (type?, sort?, limit?) your changelog entries (new, improved, fixed).

Comments, votes, status changes, users and companies paginate by `cursor` (response `{items, hasNextPage, cursor}`,
except users and companies, which return `users` / `companies` in place of `items`); everything else takes `skip`.

## Ideas tools

Ideas are Canny's newer layer above boards and posts — one deduped record per request, grouped and owned,
with the raw evidence and CRM deals attached. A workspace not on Canny Ideas gets an error back.

- `canny_ideas` (search?, parentID?, filtering?, sort?, limit?, cursor?) list ideas. `filtering` is Canny's object: `{"filters":[{"resource":"ideaDefaultField","condition":"is","value":{"fieldID":"status","value":"planned"}}],"filtersOperator":"all"}`.
- `canny_idea` (id? | urlName?) one idea in full.
- `canny_insights` (ideaID?, limit?, cursor?) the captured feedback behind an idea, with author, company and priority.
- `canny_opportunities` (limit?, skip?) Salesforce/HubSpot deals linked to ideas and posts — value, stage, won/closed.
- `canny_groups` (limit?, cursor?) the group hierarchy ideas are organized into.
- `canny_companies` (search?, segment?, limit?, cursor?) companies with member count and monthly spend.

## Destructive tools

Nothing here is recoverable — Canny has no soft delete or trash. Confirm with the user before calling one.

- `canny_merge_posts` (mergePostID, intoPostID, mergerID?) / `canny_merge_ideas` (mergeIdeaID, intoIdeaID, mergerID?) fold a duplicate into the record you're keeping. Can't be split back out.
- `canny_delete_post` (postID) deletes the post with its comments and votes. To retire a post without losing the feedback, `canny_change_status` to `closed` instead.
- `canny_delete_idea` (id) — merging keeps the evidence, this doesn't.
- `canny_delete_comment` (commentID) / `canny_delete_vote` (postID, voterID) — removing a vote just drops the score.
- `canny_delete_category` (categoryID) refused while it has sub-categories; its posts survive uncategorized.
- `canny_delete_company` (companyID) drops its spend off attributed votes; its users survive.
- `canny_delete_user` (id) the widest one: deletes that user's every comment and vote, strips them as author from posts with other activity, and deletes outright any post left with none.

## Write tools

- `canny_create_post` (boardID, title, details, authorID?, categoryID?, ownerID?, customFields?, eta?, etaPublic?, imageURLs?, createdAt?) file a request or bug. `eta` is `MM/YYYY`.
- `canny_update_post` (postID, title?, details?, imageURLs?, eta?, etaPublic?, customFields?, ownerID?, changerID?) edit a post. Send `eta: null` to clear an ETA. `ownerID` reassigns the post's owner (`null` removes it); Canny requires a `changerID` with it, which defaults to the connection's admin user.
- `canny_change_status` (postID, status, changerID?, shouldNotifyVoters?, commentValue?, commentImageURLs?) move a post along the roadmap. **Voters are only emailed when `shouldNotifyVoters` is true** — it defaults false, so a routine status move stays quiet.
- `canny_add_tag` / `canny_remove_tag` (postID, tagID) tag or untag a post.
- `canny_change_board` (postID, boardID) move a post to another board.
- `canny_change_category` (postID, categoryID) recategorize a post.
- `canny_create_comment` (postID, value?, imageURLs?, authorID?, internal?, shouldNotifyVoters?, createdAt?) reply on a post; `value` or `imageURLs` is required (`internal` keeps it team-only).
- `canny_upsert_user` (name, email?, userID?, id?, alias?, avatarURL?, companies?) create or update a user, then use its id as an author. `name` is required.
- `canny_create_entry` (title, details, type?, published?, publishedOn?, notify?, postIDs?) write a changelog entry. **Saves as a draft unless `published` is true**; `notify` emails subscribers.

## Anything else

For any endpoint not covered above — `votes/create`, `tags/create`, `categories/create`, `companies/create` and `update`, `users/find_or_create`, `users/remove_user_from_company`, `posts/link_jira` and `unlink_jira`, or Autopilot's `ai/enqueue` — use the raw escape hatch, which POSTs any Canny endpoint on your key:

```bash
curl https://api.fetchbean.com/v1/run \
  -H "X-API-Key: $(cat ~/.config/fetchbean/key)" \
  -H "Content-Type: application/json" \
  -d '{"provider":"canny","endpoint":"/request","input":{"path":"companies/list","params":{}}}'
```

## Safety

Default to reads. Only file, edit, change status, comment, or publish a changelog entry when the user explicitly asks — confirm first. A status change with `shouldNotifyVoters` and a published changelog entry are both visible to your customers, so be deliberate.

Confirm the live tool list any time with `GET https://api.fetchbean.com/discover?q=canny` (no key needed).
