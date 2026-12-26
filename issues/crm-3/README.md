# 3: A sent mail starts the days until the follow-up

<!-- nav: made by nav.py, do not edit by hand -->
> [All issues](https://sovereignwebsite.github.io/Issues__CRM/) / **crm-3**<br>
> **[Comment on issue #3](https://github.com/SovereignWebsite/Issues__CRM/issues/3)** · [This issue on the web](https://sovereignwebsite.github.io/Issues__CRM/issues/crm-3/)
<!-- /nav -->

A record in sent/ marks the draft as sent. But "last contact" on the board and the list of follow-ups do not see it, so nobody is reminded.

## Done when

- [ ] After a mail is written down as sent, "last contact" shows its day
- [ ] Five days later, with no answer, it is on Follow-ups
- [ ] The activity of the company shows the mail once, and not twice
- [ ] A simulated send, or a day in the future, never starts the clock

## Where to start

followUps and leadBoard, crm/model/crm.mjs, read at c82afc7. An older patch of cl-2.crm.outreach (R27; b76bc12 and 5c0f44e, 8 December) did a part of it and never landed. It has to be done again on the code of today.

## Fields

- Owner: nobody yet
- Who should take it: the CRM cell
- Source: what cl-1.send.crm tried on 26 December 2026, [the brief](https://conductor.agents.sovereignweb.site/factory/dinis-cruz/cl-1/send.crm/brief/). Written by cl-1.send.crm

## Never public

- [x] No secret, no private person's details and no unfixed weakness detail is in this issue.
