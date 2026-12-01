# Incentio: public funding a small company can actually win

Paused prototype. Incentio starts from who the company is, not from keywords, and shows only the public funding calls it is eligible for, requirement by requirement, with the reason.

![Incentio onboarding](docs/incentio.png)

## The problem
A small manufacturer does not know which words to search among hundreds of calls. It pays a consultant or gives up, and discovers missing requirements only after weeks of work.

## How it works
- **Collection:** scrapers read calls every day from official sources (Lombardy Region, Ministry of Enterprises, EU programmes, Fondimpresa, chambers of commerce and others).
- **Reading:** an LLM extracts the requirements of each call into verifiable criteria.
- **Matching:** the company describes itself in two minutes (sector, size, goals); the match is made criterion by criterion and explained.
- **Drafting:** application drafts with citations to the call; a second, cheaper model checks every generated text against the official data of the call and flags anything invented. Drafts are never submitted without human review.

Stack: Python scrapers and parsers, Node.js/Express API, Next.js front end, Supabase, Claude.

## Status
Working MVP, paused since spring 2026. Missing: users who come back and pay. Next step if restarted: 10 consultants using it for their clients, measured on return at week six.

## What it does not do
It does not guarantee funding. It does not send applications without human review.

Project page: https://nervio-progetti.pages.dev/progetti/incentio/

---
The source code is private. If you want to know more, write to me: [LinkedIn](https://www.linkedin.com/in/alessiopassannante).

Alessio Passannante · [github.com/apassannante](https://github.com/apassannante)
