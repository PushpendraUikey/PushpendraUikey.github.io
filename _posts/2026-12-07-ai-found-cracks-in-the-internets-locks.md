---
layout: post
title: "AI Just Found Cracks in the Internet's Locks. Who's Checking UPI's?"
date: 2026-12-07
tags: [AI, cryptography, cybersecurity, post-quantum, UPI, RBI, fintech]
---

For years, the plan for replacing the internet's encryption assumed the danger would come from quantum computers. This week we learned that AI got there first.

On Saturday, OpenAI and Anthropic put out a rare joint statement. While testing models they haven't released yet, researchers at both companies separately found weaknesses in "some of the cryptography that protects the internet." They told the US government first. Their own systems will now move to new standards by the first half of 2027, instead of "several years out."

This was the biggest tech story of the week, and most of the coverage I've seen in India treats it as a US story. I don't think it is.

## What actually happened

The order of events matters here:

- **December 2:** The NSA advised national security systems to move to post-quantum cryptography immediately. On the same day, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle signed a joint statement urging organisations to "accelerate the migration as soon as possible."
- **December 2:** Cloudflare's CEO Matthew Prince posted: "Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet." He told organisations to assume anything using RSA or elliptic-curve cryptography could be at risk.
- **December 5:** OpenAI and Anthropic explained what the briefing was about. AI models had found the weaknesses, and the two companies are keeping their methods and discovery timelines private.

The statement is careful about what it isn't saying. The weaknesses "have always existed" in the underlying maths. They "aren't an immediate threat to the public." And they don't affect NIST's new post-quantum standards, which rest on different mathematical problems.

So your bank account is not about to be emptied. But "not immediate" isn't the same as "nothing to do."

## The two-minute crypto explainer

Every time you open a UPI app, your phone and a server have to agree on a secret key over a network anyone could be listening to. They do it with public-key cryptography. RSA and elliptic-curve cryptography (ECC) are the two systems doing most of that work today, in HTTPS, in card payments, and in the digital signatures that let one system prove a message came from another.

They're safe because of maths that is easy in one direction and very hard in reverse. Multiplying two huge prime numbers is easy. Recovering those primes from the product is what breaks RSA, and that is supposed to take longer than the age of the universe. ECC relies on a similar one-way problem on curves.

Post-quantum cryptography (PQC) replaces those hard problems with different ones, mostly built on lattices, that nobody knows how to reverse quickly, even with a quantum computer. NIST finalised the first of these standards in 2024. The world was already migrating, just slowly, because the quantum threat always seemed about ten years away.

This week's news is that the "hard" problems under RSA and ECC may be less hard than we assumed, and the thing that found out wasn't a quantum computer. As Prince put it, the new standards might be better called "post-AI."

## Why I think India should be paying attention

**Almost all of our money moves over this plumbing.** According to RBI data released this week, digital payments made up 99.8% of India's payment transaction volume in the first half of 2026, and UPI dominates that. Very few countries have bet this much of daily life on digital rails. That's a huge achievement. It also means very few countries have this much exposed if the cryptography under those rails gets weaker.

**The data being stolen today is tomorrow's problem.** Security people call it "harvest now, decrypt later." An attacker records encrypted traffic today and waits for a way to read it. Payment data goes stale fast. KYC records, Aadhaar-linked data and years of financial history don't. This is why the migration has a deadline even when there's "no immediate threat."

**Migration is slow and unglamorous.** Changing algorithms isn't one software update. It means finding every place a bank, payment app, aggregator and vendor uses RSA or ECC, including old systems nobody has touched in years, and replacing it without breaking payments for hundreds of millions of people. The RBI set up an expert committee on quantum-safe finance (Q-SAFE) in May, which is a good sign. But its framing, like everyone's, was built around quantum computers on a comfortable timeline. The people who know the most just said that timeline has moved up.

## The part that bothers me

I'm a computer science student, and what stays with me is who knows what.

The two companies have "restricted access to these findings" and aren't publishing their methods. I understand why. Publishing an attack before the fix is in place is how you get hurt. But it means the rest of the world, Indian banks and regulators included, is being asked to move fast based on a problem it can't see.

The statement also says something important: "American labs are not the only research labs." If two labs found these weaknesses with unreleased models, it's reasonable to assume someone else could too, and that they wouldn't call the NSA first. Turing Award winner Shafi Goldwasser made the same point this week: slowing down legitimate research won't stop adversaries from making similar discoveries.

So India's choice isn't whether to trust OpenAI and Anthropic. It's whether to wait for details that may never be made public, or to start migrating now on the assumption that the warning is real.

I'd start now. Moving to standards that are already published and reviewed costs money and effort. Being late costs trust, and in payments, trust is the whole product.

## What I'll be watching

1. **Whether RBI, NPCI and CERT-In react to this week specifically.** Any updated timeline or guidance would show they read "post-AI" as more than a catchy phrase.
2. **Whether banks and payment companies start talking about a cryptography inventory.** You can't replace what you haven't found, and in most organisations that list doesn't exist yet.
3. **Whether anyone in the Indian AI ecosystem tests models this way.** If finding weaknesses in cryptography is now something AI can do, I'd rather an Indian lab did it responsibly than nobody did.

None of this means panic. The statement really does say there's no immediate threat to the public, and I believe that. But a week when the companies building the most powerful AI tell the world to change its locks early is a week worth writing down.

## Sources

- [OpenAI: Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- [Fortune: Anthropic and OpenAI speed up plans for new security to 2027](https://fortune.com/2026/12/05/anthropic-openai-post-quantum-cryptography-security-2027-nsa-cryptographic-research/)
- [NSA: NSA advises immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [PYMNTS: AI giants pledge faster shift to new encryption standards](https://www.pymnts.com/cybersecurity/2026/ai-giants-pledge-faster-shift-to-new-encryption-standards/)
- [Axios: AI leaders plead for limits](https://www.axios.com/2026/12/02/anthropic-openai-google-ai-regulation-plea)
- [Zee Business: India's digital payments grew over 4x, key takeaways from RBI data](https://www.zeebiz.com/india/news-fy27-digital-payment-volumes-grow-over-fourfold-between-2021-and-2025-RBI-406196)
- [Angel One: RBI sets up Q-SAFE committee for quantum security in banking](https://www.angelone.in/news/economy/rbi-sets-up-q-safe-committee-for-quantum-security-in-banking-system)
