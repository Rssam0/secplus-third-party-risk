# Questions to ask a vendor before you sign

Security+ (SY0-701) notes, day 35. Third-party and supply chain risk, written as the questions I would actually put in a vendor review, with what a bad answer tells you. The vendor, the contract terms and the numbers here are made up.

## First, tier the vendor

Not every supplier gets the same questionnaire, or you will spend a month reviewing a stationery order.

- Tier 1: can see or hold your data, or sits in your login path. Full review before signing, then every year.
- Tier 2: limited access, internal-only data. Lighter review, every two years.
- Tier 3: no data access at all. Contract, plus a check that the company actually exists.

The tier decides the questions. The size of the invoice does not.

## The questions

1. What data will you hold, where will it sit, and who can see it? If the answer is "our cloud" with no region, you cannot answer your own regulator.
2. How is it encrypted in transit and at rest, and who holds the keys?
3. What happens to our data when we leave: export format, deletion, and how long that takes?
4. Who are your subcontractors? Their cloud provider and their support contractor are in your chain too.
5. How fast do you patch a critical vulnerability? Ask for a number of days, not "promptly".
6. Have you had a breach, and how would you tell us? Who calls whom, and inside what window?
7. Can we audit you, or will you give us a recent independent report? A refusal with no alternative is an answer.
8. What uptime do you commit to, and what happens if you miss it?
9. Who at your company can approve a change to our environment, and how is that logged?
10. How do your own staff get access to our data, and what happens the day one of them leaves?

## The agreements, and what each is actually for

- NDA: what the two of you may not say about each other. Signed first, before the details are shared.
- MSA: the master terms covering every order between you. Signed once.
- SOW: the specific work, dates, deliverables and price. One per engagement.
- SLA: the service levels and the remedy when they are missed. Often lives inside the MSA or the SOW.
- MOA and BPA: who is responsible for what, common in healthcare and in partner arrangements.

The exam version: the MSA is the umbrella, the SOW is the job, the SLA is the promise with a penalty attached.

## Supply chain, the part that is not a contract

- A compromised update: the vendor's build pipeline becomes the attack path, which is why code signing and reproducible builds matter.
- A malicious package: dependency confusion, typosquatting, or a maintainer account taken over. Pin versions, read the lockfile, scan dependencies.
- A vendor breach that becomes yours: their support tool holds a token into your tenant. Ask what access they have, and remove it when it is not needed.
- Fourth parties: your vendor's vendor. You inherit their outage whether or not you have ever heard of them.

## Monitoring, review and offboarding

- Annual review with the tier, the evidence and the open items in writing.
- Watch the silent changes: a new subcontractor, a new data region, a new owner after an acquisition.
- Offboarding: revoke the integration tokens and API keys, confirm the deletion, keep the evidence, and close the contract in writing.

## When a vendor refuses

There are three honest options: accept with a compensating control and a named risk owner, negotiate the clause, or walk away. What you cannot do is pretend the gap is not there. The audit will find it, and the incident will not care whose fault it was.

## The exam angle

- Due diligence, risk tiering and a right-to-audit clause are the standard answers.
- SLA is service levels, MSA is the master agreement, SOW is the scope of work.
- A supply chain attack targets the trust in the supplier, not your systems directly.
- Fourth-party risk is exam language now, so expect it.

---

The vendor, the clauses, the review scores and the timings above are made up. The agreement types, the tiering idea and the supply chain failure modes are the real ones.
