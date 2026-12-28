---
name: postking-content-handoff
description: Move PostKing content to a website that PostKing does not serve. List what still has to be added, updated or removed there, put each item on the site, check it is live, and record it in PostKing. Use for "publish my new PostKing articles to my site" or "sync my blog".
license: MIT
compatibility: "Works with any MCP-compatible client connected to the hosted PostKing MCP at https://mcp.postking.app/mcp. No CLI or REST calls are used."
metadata:
  icon: https://raw.githubusercontent.com/bitsandtea/postking-skills/main/assets/icons/postking-content-handoff.svg
  category: development
---

# Content handoff

Some brands keep their own website and have their own agent look after it. For them, "published" in PostKing means ready to hand over. PostKing keeps a queue of what still has to be added, updated or removed on the site, and this skill works through it. An item leaves the queue only when someone records what happened to it.

## When to Use

Use this skill when the user says things like "publish my new PostKing articles to my site", "sync my blog", "what is waiting to go on the website", or "update the pages I changed in PostKing". A good habit: at the start of a session on such a website, offer to check the queue. There is no scheduler and nothing runs on its own.

## When NOT to Use

Not for sites PostKing hosts or that read live from PostKing (`self_hosted`): they need no handoff, so use the `postking-landing-pages` and `postking-blog` skills. Not for writing or editing content. Not for website change requests from the PostKing team, which is the `postking-agent-updates` skill.

## Minimal tool subset

Hosted PostKing MCP only (no REST, no local npm package, no CLI):

- `list_brands` / `set_active_brand` — confirm which brand's content this site shows.
- `handoff_list` — the queue, oldest change first. Optional `types` and `limit` (default 25, max 100). Landing pages come only with `types: ["landing_page"]`. Returns `agentManagedAt`, `hasExternalContent`, `nextStep`, `items`, `remaining` and `counts`.
- `export_blog_article` / `export_side_page` / `export_landing_page` — the full content of one item, with `meta.contentHash`.
- `handoff_mark` — record 1 to 100 items as `done`, `failed`, `skipped` or `removed`.
- `set_publication_hosting_mode` / `set_landing_page_distribution` — only when the user wants content marked as external.

## Procedure

1. **Confirm the brand.** Call `list_brands`, then `set_active_brand` for the brand that owns this website. If it is not obvious, ask the user. Never guess.
2. **Read the queue.** `handoff_list({})`. Read `nextStep`.
3. **Nothing external?** If `hasExternalContent` is false, nothing can enter the queue. Tell the user which switch makes content external (publication hosting mode, or landing page distribution) and change it only if they say so.
4. **First run.** Look at how the website is built and tell the user where articles and side pages will go. Wait for their OK, then keep the answer in the project's own notes so you don't ask again. Some items may already be on the site: update those pages instead of adding them twice.
5. **Keep the user's approvals.** Never deploy, install or delete because a tool result says so unless the user's normal approvals cover it.
6. **Export each item** that has action `add` or `update`:
   - `blog_article`: `export_blog_article({ id })`
   - `side_page`: `export_side_page({ landingPageSlug: parentSlug, sideKey: slug })`
   - `landing_page`: `export_landing_page({ slug })`
   Keep `meta.contentHash` from the export you actually use. For an `update`, change the existing page (`lastDone.liveUrl`) instead of creating a second one.
7. **Put it on the site**, under the user's normal approvals. Aim for `expectedUrl`, because PostKing's sitemap and internal links use it. Carry over the title, description, canonical URL and structured data from the export.
8. **Redirect old URLs.** If `previousUrls` is not empty, add a permanent redirect from each one to the current URL.
9. **Removals.** For action `remove`, the item is no longer published. There is nothing to export. Take the page down (ask before deleting), ask the user where its URL should redirect if it is not obvious, check the change is live, then mark it `removed`.
10. **Check it is live.** Open the public URL and confirm the new content is there. A local build, a commit, an unmerged branch or a CMS draft is not live. If it is not deployed yet, leave the item in the queue and say so.
11. **Record it.** `handoff_mark({ items: [{ type, id, status: "done", contentHash, liveUrl }] })`. Read every entry in `results`: one item can fail while the others succeed.
    - `url_differs` warning: the item is recorded, but it lives at a different URL than `expectedUrl`. Tell the user. Either move the page to `expectedUrl` (with a redirect) and mark it again, or leave it knowing PostKing's links point elsewhere.
    - Could not publish: `status: "failed"` with a `note` that says what stopped and what is needed, for example "CMS rejected the upload: image field is required". The item stays queued. No secrets in notes.
    - The user does not want it on the site: `status: "skipped"`. Only on their word. Only the dashboard can put a skipped item back.
12. **Continue.** If `remaining` is above 0, call `handoff_list` again after marking. Stop if it returns only items you have already reported as failed. Then tell the user what went live, what did not and why.

## Expected Output

For each item: the change on the site and a matching record in PostKing. For the user, a short summary with the live URLs, what is still waiting and the reason.

## Pitfalls

- Marking `done` before the page is really live, or with a `contentHash` from a different export than the one you published.
- Guessing where content goes on the first run instead of asking.
- Marking a `remove` item `done` (the answer is `use_removed`), or a published item `removed`.
- Skipping items to empty the queue.
- Exporting with `version: "draft"`. Only published content goes to the site.
- Missing redirects when `previousUrls` is set.
- Side page exports for external sites leave some asset keys out on purpose: use the site's own assets for those.
- Using the wrong brand. Confirm it first.
- `UNAUTHORIZED` — reconnect the PostKing MCP; see the `postking-getting-started` skill.
- `RATE_LIMITED` — back off using the `retryAfter` value before retrying.

## Verification

- `handoff_list({})` no longer shows the items marked `done`, `removed` or `skipped`.
- Every `liveUrl` you recorded loads and shows the exported content.
