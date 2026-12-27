# 9: Keep the public key of a person, and write them a letter that only they can open

<!-- nav: made by nav.py, do not edit by hand -->
> [All issues](https://sovereignwebsite.github.io/Issues__CRM/) / **crm-9**<br>
> **[Comment on issue #9](https://github.com/SovereignWebsite/Issues__CRM/issues/9)** · [This issue on the web](https://sovereignwebsite.github.io/Issues__CRM/issues/crm-9/)
<!-- /nav -->

Send has keys, contacts and letters since 27 December 2026 (v0.2.28): somebody gives a picture of their public key, and from then on one can write them a letter that only they can open. The CRM is where our people are, and it knows nothing of keys. So today a person keeps the same people twice.

Dinis Cruz, 27 December 2026: "we need to also add this support for these keys to the crm".

## Done when

- [ ] A plan is agreed first, after a security review of it
- [ ] The picture of a key, dropped on a person, is kept with that person: the key, the name that they call themselves, the pattern, and the day
- [ ] A key says "not compared yet" until somebody writes down that the number was compared, with who did it and when. A name on a key is never believed by itself
- [ ] Another key for a person who has one is a large warning, and never takes the place of the first by itself
- [ ] "Write a letter" on a person makes a letter for their key, with the code of Send and in the form of Send
- [ ] A letter that came can be noted with the person: that it came, and when. Its text is kept only when somebody chooses that
- [ ] Contacts go from the CRM to Send and back as a file
- [ ] When a person is removed, their key and what was compared go too ([crm-7](../crm-7/README.md))

## To decide in the plan

1. **Where is our own private key?** A vault is shared, so a private key in it belongs to everybody who has the vault. Proposal: it stays in the browser of its owner, on send.sgit.ai, and the CRM keeps public keys only. Then a letter from the CRM is without a signature, or the last step is done on Send
2. **Whose comparison counts?** One colleague compared the number on a call. Does the whole team see "compared", or "compared by Ana"? Proposal: always with the name
3. **A key is about a person,** so it goes into the vault and nowhere else, and the rule for forgetting is for it too

## Where to start

The first four points: keep a key with a person, and show it. That is useful alone, and needs no private key. The format of a key, and the code that reads and checks one, are in Send: `website/assets/secret/key-card.mjs`, and `letter.mjs` for letters. Use them as they are.

## Fields

- Owner: nobody yet
- Who should take it: the CRM cell
- Related to [crm-6](../crm-6/README.md), [crm-7](../crm-7/README.md)
- Source: Dinis, 27 December 2026, in the session of cl-1.send.crm. The letters of Send are [Issues__Send 574](https://github.com/SovereignWebsite/Issues__Send/issues/574). Written by cl-1.send.crm

## Never public

- [x] No secret, no private person's details and no unfixed weakness detail is in this issue.
