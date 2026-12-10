# When SEO Becomes an Engineering Problem

[Português](README.pt-BR.md) · [Portfolio index](../../README.md)

**Case 002 · November 2026**  
**Role:** Founder and Software Developer  
**Method:** Human-led, AI-assisted engineering

## Context

An Angular SSR editorial website had published content but insufficient internal discovery paths. Search Console observations motivated an investigation, not a conclusion that every unindexed page had a technical defect. Discovery, crawling, indexing and organic traffic are different outcomes.

The engineering task was to improve navigability in the initial server-rendered HTML while preserving canonical URLs, publication rules and existing public routes.

## Alternatives and decision

| Alternative | Trade-off |
| --- | --- |
| Submit the sitemap again | May support discovery, but does not improve the internal link graph. |
| Add all links everywhere | Reduces some path lengths but may create noisy navigation and unnecessary data access. |
| Improve structured pagination, chronology and related content | Adds meaningful paths with measurable graph properties; requires SSR and query validation. |

The third approach was selected. The owner proposed editorial tags and related content as additional discovery paths, alongside crawlable pagination and chronological navigation.

## Engineering approach

- Modelled published pages as nodes and followable internal links as edges.
- Added meaningful server-rendered anchors, controlled editorial taxonomy and deterministic related-content selection.
- Preserved canonical and publication behavior and checked pagination, navigation and SSR output.
- Examined projected Firestore metadata access, hydration behavior and potential read amplification rather than assuming more links were free.
- Coordinated targeted and regression testing before the historical integration, reported as merged on November 30.

## Documented results

The historical comparison used a public SSR baseline and a locally rendered candidate over an inventory of 46 editorial logs. It is not a current production crawl or a Googlebot measurement.

| Graph metric | Baseline | Candidate |
| --- | ---: | ---: |
| Mean reachable depth | 6.022 | 2.761 |
| Maximum reachable depth | 11 | 3 |
| Followable link elements in scope | 182 | 556 |
| Logs with multiple incoming links | 4 | 46 |

The mean depth fell by about 54.2% in that comparison. The release record also reports 248/248 historical Angular tests, 7/7 local automated checks and 12/12 owner-reported visual checks. These are separate scopes, not a coverage percentage.

A sampled SSR data-access review identified potential inventory-dependent read amplification. The sample did not establish actual billing savings, baseline latency improvement or zero redundant reads. Google indexing, ranking and traffic improvements were not established by the graph comparison.

## Public product example

The founder supplied this [public editorial log dated December 7, 2026](https://raquelsynths.com/log-reader/2026-12-07-log) as a reader-facing example of the website after the November update. Readers can explore the page and look for editorial tags, related articles and navigation where available.

This link is a public reference, not a test fixture or a new qualification result. Its current HTML, availability and indexing were not independently verified for this editorial update. It does not establish the historical graph metrics or prove a change in search-engine indexing. The independent example below remains synthetic.

## Independent illustrative example

Consider a synthetic graph: Home links to Archive, Archive links to Article A, and Article A links to Article B. Adding an editorially relevant link from Archive to Article B reduces its shortest path from three edges to two. A breadth-first traversal can calculate this metric; a separate test should confirm that the link exists in initial SSR HTML.

This example is independently constructed; no website, customer dataset or executable test is included in this repository.

## Human and AI responsibilities

The founder proposed discovery improvements, set scope and constraints, coordinated AI-assisted analysis and changes, and reviewed graph and acceptance evidence. AI assisted with implementation proposals, test design and investigation. The recorded engineering results were not independently reexecuted for this publication.

## Takeaway

SEO can be an engineering problem when content discovery depends on rendering and information architecture. Measure the link graph, preserve semantic navigation and evaluate cloud data-access trade-offs. Do not confuse an improved internal graph with proven search-engine outcomes.

This original public account is sanitized; no private code, internal URLs, infrastructure identifiers or credentials are distributed.
