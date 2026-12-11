---
layout: post
title: "From tonne-kilometre research and SATK to freight pricing at Bijack"
seo_title: "Tonne-kilometre research: from Barvan’s SATK to Bijack"
description: "Mohammad Ghaheri revisits Iran’s 2018 tonne-kilometre study, Barvan’s SATK tool, and Bijack’s new freight calculators."
date: 2026-12-11
permalink: /en/articles/tonne-kilometre-research-satk-bijack/
lang: en
alt_url: /fa/articles/tonne-kilometre-research-satk-bijack/
tags:
  - Logistics
  - Freight
  - Product
  - Data
  - Bijack
---

In 2018, one question kept coming up in our tonne-kilometre working group: **How could we calculate freight rates so that drivers and shippers could both see where the number came from?** That mattered more than the formula itself. A precise-looking figure would not help if we could not explain why two trips of similar weight and distance cost different amounts.

## The 2018 research

At Barvan we advised Iran’s nationwide truckers’ association, then based in Isfahan, and worked with the Road Maintenance and Transportation Organization on this effort. Mohammadreza Shams, Saber Fazel and I presented a study on the proposed tonne-kilometre system, its challenges, and its future. [Asanbaar’s November 1, 2018 report](https://asanbaar.blogfa.com/post/149) names all three of us and describes the study as the result of 20 meetings of a working group convened by the road transport authority.

**Mohammadreza Shams led the data science work** for the study. As **Barvan’s co-founder and CTO**, I had primary responsibility for the technical work and for putting SATK into operation. **Saber Fazel was Barvan’s CEO**.

A tonne-kilometre measures freight activity: moving 20 tonnes for 300 kilometres amounts to 6,000 tonne-kilometres. That unit alone does not tell you what a trip costs. Vehicle type, cargo, route and the chance of a return load all matter. The first report illustrates this with flatbed freight out of Bandar Abbas, where different types of cargo were associated with different rates.

[The second report, published November 2](https://asanbaar.blogfa.com/post/150), covers operating costs, loaded versus empty mileage, and an example of estimating rates with regression. The chart used a limited dataset. What made the example useful was the question it raised: should we expect a rate to rise in a straight line with distance? That is something to test against data, not assume across every route.

## SATK made it possible to report a bad estimate

At Barvan, we launched **SATK**, a tonne-kilometre rate lookup. Drivers and freight companies could compare the authority’s rates with those proposed by the truckers’ association for a route and, when the figures did not match their experience, submit a comment or propose a rate. I described how it worked in [the December 25, 2018 launch note](/en/articles/tonne-kilometre-freight-rates/).

In [a follow-up on January 3, 2019](/en/articles/satak-freight-pricing-feedback/), I wrote about routes into Ezhieh, Isfahan. A user submitted a specific rate problem. That put both the SATK calculation and the authority’s underlying data up for review. That was the part I cared about: once a complaint pointed to a route and a number, the team had something it could investigate.

## The new Bijack freight calculators

We have now released a new version of our freight estimation tool at Bijack. What carried over from SATK was a practical question: for this route, this vehicle and this load, what number is a reasonable starting point for a negotiation?

Bijack has two separate calculators:

- [Freight estimates for trucks and trailers](https://bijack.ir/loadboard/freight-pricing/truck/)
- [Freight estimates for pickups and light cargo vehicles](https://bijack.ir/loadboard/freight-pricing/pickup/)

The distinction matters. In light freight, the cost of making the trip in a particular vehicle and the distance travelled count for more than weight alone. Halving the load does not necessarily halve the cost of the trip. **Bijack gives you a freight estimate for planning and negotiation. It is not a binding quote or an official waybill rate.**

If you try it on a route you drive regularly, compare the estimate with the rate you actually agreed. That is more useful than any hypothetical example. The question I still come back to is the same one we asked in 2018: when two numbers differ, can we explain why?
