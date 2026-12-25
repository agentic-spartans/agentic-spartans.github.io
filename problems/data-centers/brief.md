# Data centers in the news

Contributor: Titi Kou-Herrema, Digital Humanities, Michigan State University
Cartoon: A data-center campus being built on farmland, seen from above: one finished hall with cooling fans on its roof beside the steel frame of a second hall, with cranes, trucks and workers.
Run time: about 110 minutes per run
Run cost: about $1.51 per run
Model: GPT-6 Luna, high reasoning effort

## The problem

We track how topics in English-language news and trade coverage of US data centers changed from 2023Q4 to 2026Q3. The {{agent team}} gathers article excerpts by monthly search, fits LDA, computes quarterly topic shares and correlations, and traces results to articles.

![Monthly searches lead to topic charts; the orange box marks synthetic validation, and the bottom box traces chart points back to articles.](sketch.png)

## What we want to find out

- How was the corpus gathered, and how many outlets are covered?
- How many topics (K) does a prespecified NPMI coherence rule select, and how close were the alternatives?
- What are the topics, and how do the four topics whose shares changed most trend over the quarters?
- Which topics correlate across quarters and across articles, and what does that suggest for close reading?
- How do you trace a topic, chart point or correlation to articles?
- How is copyright respected in storage and delivery?

## What the agent team does

![The {{orchestrator}} starts the {{planner}}; you approve the {{plan}} before the {{searchers}} and {{implementer}} start. The {{reviewer}} and {{verifier}} send problems back, and the {{report writer}} sends you the report.](team.png)

Four {{searchers}} run nine monthly searches each; the {{implementer}} writes and runs the scripts for the corpus, LDA and plots. The {{reviewer}} checks the work, and the {{verifier}} reruns the scripts on the recorded searches and on a synthetic corpus before the {{report writer}} writes your Word report.

## What the topics can and cannot show

- Top-ranked search results favor well-known outlets and recent articles, so the corpus is not a representative sample of the coverage.
- The model reads excerpts (up to 1,500 characters), never full articles.
- Topic labels, such as "power and nuclear", are our interpretations of top terms and articles.
- Correlations over twelve quarters cannot show causation; they only prompt close reading.

## What you need to run it

The scripts need Python 3.13, and the {{searchers}} use OpenCode's Exa search. A run stops when it has spent $3.

## What a good answer looks like

- On a synthetic corpus made by the {{verifier}}, the unchanged scripts recover the planted K within 1, the four topics with planted trends or correlations (each at a topic-word cosine of at least 0.90), and those trends and correlations.
- Rebuilding from the recorded searches reproduces the index and term counts. When the {{verifier}} reruns the LDA, K is the same, and the topic-word, document-topic and quarterly topic-share tables match within 1e-6.
- The corpus holds at least 130 news or trade articles about the US from at least 40 outlets, or up to 10% fewer of either if the written summary says so. At most 5% of the URLs are dead, and article text stays in the working folder.
- All expected files are delivered; the summary answers all questions from the tables, states search bias and correlation limits, and discloses AI authorship.

## What the team found

Our sample run passed all of the {{verifier}}'s checks, and our own later check agreed.

- Thirty-six monthly Exa searches ("data centers", month, year, "United States") yielded 155 articles from 58 outlets after filtering (7 to 18 per quarter; 44 from one outlet).
- The rule selected K = 6 (mean NPMI 0.0750) from batch LDA fits with K = 3 to 12, barely ahead of K = 10 (0.0746).
- Six topics emerged: "Stargate and the AI build-out" (OpenAI and Oracle's large AI project); "property firms in Virginia"; "corporate campuses"; "construction of campuses"; "power and nuclear"; and "projects and local approvals".
- From the first two to the last two quarters, four topic shares changed most. Stargate rose from about 4% to 11%, peaking at 41.3% in 2025Q3; property firms fell from 19% to 13%; construction rose from 19% to 22%; and power and nuclear fell from 24% to 21%.
- Across quarters, construction correlates negatively with local approvals (r = -0.615) and positively with property firms (r = 0.574). Quarters when construction and property firms are both high or both low merit close reading. Across articles, all 15 topic-pair correlations are slightly negative. Topic shares sum to one in every article and quarter, which can produce negative correlations, so the negative values alone do not show that topics exclude each other.
- Document IDs link every topic, chart point and correlation to article titles and URLs (one of the 155 URLs is dead). The 2025Q3 Stargate peak, for example, leads to 7 articles.
- The scripts fetched no pages from publishers, and the excerpts stayed in the working folder. Deliverables include scripts, tables, charts, article metadata and URLs, a summary and a Word report, never article text.

![Quarterly mean share (percent) of the four topics that changed most; in the top panel, the dot at 41 marks the 2025Q3 Stargate peak.](sample_1.png)

![Top 10 terms per topic, by term weight; "google" ranks second in corporate campuses.](sample_2.png)
