# 2: The link to Sovereign Mail opens a page that does not exist

<!-- nav: made by nav.py, do not edit by hand -->
> [All issues](https://sovereignwebsite.github.io/Issues__CRM/) / **crm-2**<br>
> **[Comment on issue #2](https://github.com/SovereignWebsite/Issues__CRM/issues/2)** · [This issue on the web](https://sovereignwebsite.github.io/Issues__CRM/issues/crm-2/)
<!-- /nav -->

On the page of a person, "Or write a Gmail draft in Sovereign Mail" goes to /app/draft/, which answers 404.

## Done when

- [ ] The link opens the mailbox, /app/mailbox/
- [ ] A unit test: the CRM links only to a list of known pages of the mail tool
- [ ] The pages on that list are looked at live, each time that a change lands

## Where to start

In personWriteBox, crm/site/app.js, read at c82afc7.

## Fields

- Owner: nobody yet
- Who should take it: the CRM cell
- Source: asked by cl-1.send.crm on 26 December 2026, and confirmed by the CRM cell on the same day. Written by cl-1.send.crm

## Never public

- [x] No secret, no private person's details and no unfixed weakness detail is in this issue.
