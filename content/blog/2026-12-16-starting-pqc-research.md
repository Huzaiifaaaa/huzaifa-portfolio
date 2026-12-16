---
title: Starting research on post-quantum cryptography security
date: 2026-12-16
summary: Why post-quantum cryptography matters now, what the BLimPQC project is, and why I'm testing the code that implements it rather than the maths behind it.
tags: [post-quantum-cryptography, security, research, oulu]
---

In November 2026 I started a new role as a research assistant in OUSPG, the Oulu University Secure Programming Group, on a project called [BLimPQC](https://www.oulu.fi/en/projects/beyond-limits-post-quantum-cryptography) (Beyond Limits: Post-Quantum Cryptography). My job is security testing of open-source post-quantum cryptography libraries, looking for vulnerabilities, and it's also the subject of my master's thesis. This post is about why that work matters and what it actually involves.

## Why post-quantum, and why now

Most of the public-key cryptography on the internet today, RSA and elliptic curves, rests on maths problems that a large enough quantum computer could solve. That computer doesn't exist yet, and nobody can say exactly when it will. So why the rush?

Because of a threat usually called **harvest now, decrypt later**. An attacker can record encrypted traffic today and simply wait. If the data is still valuable in ten or fifteen years, such as medical records, state secrets, long-lived keys or intellectual property, then breaking it later is as good as breaking it now. For that kind of data, the migration deadline isn't the day a quantum computer arrives. It's today, minus however long the data needs to stay secret.

That's why the move is already happening. NIST published its first post-quantum standards in August 2024, browsers and large CDNs have started using hybrid key exchange that combines a classical and a post-quantum algorithm, and messaging apps like Signal and iMessage have added post-quantum protection to their protocols. Governments are publishing migration timelines. The new algorithms are leaving the papers and entering production.

## The algorithm is not the implementation

This is the part I find most interesting, and it's what my work focuses on.

A cryptographic algorithm can be mathematically sound and still be broken in practice, because what actually runs is code. And code can:

- **leak secrets through timing or other side channels**, when how long an operation takes depends on secret data,
- **mishandle edge cases**, such as malformed inputs, unexpected lengths or failures that are reported in a way an attacker can learn from,
- **have ordinary memory-safety bugs**, since a lot of cryptographic code is written in C for speed,
- **use randomness badly**, where weak or reused randomness quietly undoes the security proof,
- **drift from the specification**, in small ways that tests never catch.

None of this is theoretical. Shortly before the standards were finalised, researchers found that many implementations of the leading post-quantum key-exchange scheme had a timing leak from a single division on secret-dependent data ("KyberSlash"), including widely copied code. The maths was fine; the code wasn't. Classical cryptography has decades of experience with bugs like this. Post-quantum libraries are much younger and have had far less of that hard-won scrutiny, and they are being adopted quickly.

## What BLimPQC is

BLimPQC is a Business Finland-funded project that brings the University of Oulu together with industry partners Bittium, Ericsson, Jutel, SSH Communications Security, Xiphera and Icareus, plus VTT. The broad aim is to help Finnish industry adopt post-quantum cryptography in real products.

I work in **Work Package 5: Implementation Security**, under Prof. Kimmo Halunen. In practice that means:

- **testing open-source PQC libraries for vulnerabilities**, the kind of libraries that products will actually build on,
- **mapping the library landscape**: which implementations exist, who maintains them, and how mature they are,
- **studying implementation vulnerability classes**: the kinds of bugs that tend to appear in this code and why,
- **reporting progress** at WP5 project meetings with the consortium.

## Why this fits me

Most of my career so far has been in places where security is an engineering requirement rather than a feature: PCI-DSS payment infrastructure at Datapulse, and key management for defence radio hardware at Rapidev, where I wrote software that injected cryptographic keys into devices. In both cases the lesson was the same. The hard part isn't choosing a good algorithm, it's making sure the code around it doesn't undo the guarantees.

Post-quantum cryptography is that same problem at an important moment: a whole new generation of cryptographic code is about to go into products that will run for decades. Finding the bugs now, before they're everywhere, is much cheaper than finding them later.

## What's next

My master's thesis grows directly out of this work: security testing of PQC libraries. I can't share unpublished findings, and anything we find goes to the maintainers first through responsible disclosure. But as the work progresses I plan to write about the landscape, the methods and what I'm learning along the way.

If you work on post-quantum migration, maintain a PQC library, or are just curious, I'd love to hear from you at [mhuzaifa404@proton.me](mailto:mhuzaifa404@proton.me).
