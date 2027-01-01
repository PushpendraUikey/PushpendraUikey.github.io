---
title: "India's Financial Plumbing Just Got a Price Tag"
date: 2026-11-30
permalink: /blog/2026/12/indias-financial-plumbing-gets-a-price-tag/
tags: [fintech, RBI, Account Aggregator, NBFCs, interest rates, digital public infrastructure]
description: "On December 1, lenders started paying a fee every time they pull a borrower's bank data. Three days later, the RBI raised rates by twice what most people expected. Small-ticket digital lending took both hits in the same week."
---

On December 1, lenders started paying a fee every time they pull a borrower's bank data through India's Account Aggregator network. Three days later, the RBI raised its policy rate by 50 basis points, twice what most forecasters expected. Each change is small taken alone. Together, they land on the same business: small digital loans.

I think this week marks the point where India's financial infrastructure stops being free and starts being priced. In the long run that is probably healthy. In the short run, someone has to pay, and I don't think it will be the big banks.

## First, what is an Account Aggregator?

When you apply for a loan online, the lender wants to see your bank statements. In the old days you uploaded PDFs, or worse, handed over your net-banking password to a "statement reader".

The Account Aggregator (AA) network replaced that. You approve a consent request in an app, your bank (the *Financial Information Provider*, or FIP) sends the data in encrypted form, and the lender (the *Financial Information User*, or FIU) receives it. The aggregator in the middle carries the data but can't read it. Sahamati, the industry body the RBI recognises as a self-regulatory organisation, runs the network's rules.

Until now, banks supplied this data without a standard fee. That ended on December 1.

## What changed on December 1

There is now a standard rate card. Every time a lender successfully fetches data, it pays one bill to the aggregator, which keeps its share and passes the rest to the bank and Sahamati:

- **7-month bank statement:** ₹5.88 to ₹6.55 per fetch, before GST. Of that, roughly ₹2.80 goes to the bank and ₹0.40 to Sahamati.
- **13-month bank statement:** ₹8.64 to ₹9.60 per account, before GST.
- **Investment history:** up to ₹96 per account for 20 years of data, because depositories share two years per fetch.

Borrowers don't pay anything directly. The rollout was supposed to start on November 1 but was pushed back a month after the industry asked for more time. Sahamati has said it will review the pricing six months after launch.

## The case for charging

My first reaction was that this felt like a step backwards. Isn't the whole point of India's digital public infrastructure that it is cheap?

But think about the bank's side. It pays to build, run and secure the systems that answer every data request, and until now it got nothing back. A business that bears the cost and earns nothing has little reason to make the service fast or reliable.

Europe made the opposite choice. Under its PSD2 rules, banks must give regulated third parties access to certain account data *without* charging for it. India is choosing to spread the cost among the institutions that actually use the data. I find that defensible. Free infrastructure that nobody wants to maintain doesn't stay good for long.

## The ₹9.60 problem

Here is where it gets uncomfortable. A fee of ₹9.60 means nothing on a ₹20 lakh home loan. It means a lot on a ₹20,000 personal loan.

Small-ticket lenders, the ones giving loans of ₹10,000 to ₹50,000, have already pushed back. Let me work through a rough example to see why. **These numbers are my own illustrative assumptions, not industry data.**

- A lender pulls 13 months of statements at the top of the range: ₹9.60 + 18% GST ≈ **₹11.33 per account**.
- The applicant has two bank accounts: ≈ **₹22.66 per applicant**.
- Suppose the lender approves 1 in 4 applicants. It still pays for the data of the three it rejects. So the data cost per loan actually disbursed is about ₹22.66 × 4 ≈ **₹91**.

Now compare that with the rate hike. If the lender's funding cost rises by the full 0.50 percentage points, the extra interest on ₹20,000 for six months is ₹20,000 × 0.5% × ½ = **₹50**.

So in this example, **the new data fee costs a small lender almost twice as much per loan as the rate hike does.** The headline news was the RBI. For the smallest loans, the bigger change may be the rate card that almost nobody outside fintech noticed.

That doesn't make the fee wrong. But a flat per-fetch price hits a ₹20,000 loan and a ₹20 lakh loan equally, so in proportion it falls hardest on the poorest borrowers. People in the industry have already suggested fixes: a lower rate for small loans (the way merchant fees differ for small merchants), charging wealth and insurance uses more than credit, or one price per applicant regardless of how many accounts they have. I'd watch whether the six-month review adopts any of these.

## Then came the RBI

On December 4, the Monetary Policy Committee raised the repo rate from 5.50% to 6.00%. Most analysts had expected 25 basis points. The vote was 5–1, and the one dissenting member wanted the smaller hike. Retail inflation had hit 6.1% in October, above the RBI's upper tolerance limit of 6%. Together with October's hike, that is 75 basis points of tightening in about two months.

The reason this matters for fintech lending is *where NBFCs get their money*. Bank loans made up about 40% of NBFC borrowings at the end of March 2026, up from 35.3% in 2022. Bank loans reprice quickly when rates rise. So the question for each lender is simple: when its own borrowing gets more expensive, can it raise what it charges borrowers just as quickly?

- **Lenders with floating-rate loans**, like housing finance companies, can pass the increase on.
- **Lenders with fixed-rate loans and bank-heavy borrowing**, like microfinance and vehicle financiers, get squeezed. JM Financial described this combination as producing the widest negative spread of any NBFC group.

Small-ticket digital lenders sit closer to the second group. Their loans are short, often fixed-rate, and their customers are price-sensitive. In the same week, they got a new per-loan data cost *and* a higher cost of money.

## A quieter change in the same week

On November 27 the RBI also folded 25 separate card-payment circulars, issued between 2011 and 2024, into one set of directions. It is mostly a cleanup, not new policy. Contactless card payments up to ₹5,000 still skip the extra authentication step, and credit card issuers have to offer customers a choice of card network.

I mention it because it fits the same theme. The RBI is treating payments and lending infrastructure as a mature system: organised, rule-bound and priced. The early phase, focused on growth at almost any cost, is ending.

## What would change my mind

I'd call the AA pricing a mistake if I saw:

1. **AA lending volumes falling after December**, especially for loans under ₹50,000, while lenders go back to PDFs and screen-scraping.
2. **Sahamati's six-month review keeping one flat rate** despite clear evidence that it hurts small-ticket credit.
3. **Banks pocketing the fee without the service improving.** The whole argument for charging is that banks now have a reason to make data sharing faster and more reliable. If they don't, the fee is just a toll.

And I'd call it a success if, by mid-2027, consent success rates and response times improve and small loans have a cheaper tier.

The next checkpoints are close. The RBI meets again on February 3 to 5, 2027, and the December-quarter results from listed NBFCs will show how much of the higher funding cost they managed to pass on.

*This post is my personal commentary and analysis. Nothing here is investment advice or a recommendation to buy or sell any security. The loan example uses illustrative assumptions, not real lender data.*

## Sources

- [Elets BFSI: Sahamati defends Account Aggregator fees as lenders push back](https://bfsi.eletsonline.com/sahamati-account-aggregator-fees/)
- [Elets BFSI: Sahamati defers AA pricing to December 1](https://bfsi.eletsonline.com/sahamati-defers-account-aggregator-pricing-model-december-1-fiu-fip-fees/)
- [Sharat Chandra: The ₹6 question, what AA pricing means for small-ticket credit](https://sharatchandra.substack.com/p/the-6-question-what-account-aggregator)
- [NationPress: AA fee-sharing rules take effect from December 1](https://www.nationpress.com/business/account-aggregator-fee-sharing-rules-kick-in)
- [CASParser: AA pricing 2026, rate card and real costs](https://casparser.in/blog/account-aggregator-pricing-2026/)
- [Behind Fintech: India introduces a pricing model for open banking (PSD2 comparison)](https://behindfintech.substack.com/p/behind-fintech-daily-27-november)
- [RBI: Monetary Policy Statement, December 2 to 4, 2026](https://rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=64116)
- [Moneylife: RBI raises repo rate by 50 bps to 6%](https://www.moneylife.in/article/rbi-raises-repo-rate-by-50bps-to-6-percentage-retains-calibrated-tightening-stance/82355.html)
- [Business Today: NBFCs brace for higher borrowing costs](https://www.businesstoday.in/latest/corporate/story/nbfcs-brace-for-tough-time-as-repo-rate-hike-to-push-borrowing-costs-upwards-571384-2026-12-04)
- [Vinod Kothari Consultants: The repo effect, who feels the heat?](https://vinodkothari.com/2026/12/the-repo-effect-who-feels-the-heat/)
- [Asianet Newsable: JM Financial on which NBFCs a rate hike hits hardest](https://newsable.asianetnews.com/business/rate-hike-may-hit-nbfcs-like-vehicle-microfinance-lenders-report-articleshow-hani0hh)
- [Inc42: RBI clubs 25 card payment circulars into a single framework](https://inc42.com/buzz/rbi-clubs-25-card-payment-circulars-into-a-single-framework/)
- [Global Law Experts: What the consolidated card directions change](https://globallawexperts.com/news/rbi-consolidates-25-card-payment-circulars)
