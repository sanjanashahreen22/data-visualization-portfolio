# data-visualization-portfolio
Portfoilo of projects from my data visualization course. This will include the completion of assignments in Excel, Tableau, PowerBI through Datacamp, Adobe Express, and various AI tools.

## About Me

I'm a Master's student in Business Analytics at the University of Arizona, with professional interests in healthcare, soccer, fashion and entertainment. I'm building experience in data storytelling and turning analysis into clear recommendations that help people make the right decisions using Excel, Tableau, and Power BI.

[LinkedIn](https://www.linkedin.com/in/sanjana-shahreen22/) · [Tableau Public](https://public.tableau.com/app/profile/sanjana.shahreen/vizzes)

---

## Featured Work

### Initial E-Commerce Profitability Analysis
**Question:** Which product subcategory should Southwest Office Solutions prioritize for margin recovery?

My recommendation is Tables, which generates $200K in revenue at a negative profit margin. [View interactive dashboard.](https://public.tableau.com/app/profile/sanjana.shahreen/viz/InitialE-CommerceProfitabilityAnalysis_17894549871460/ExploratoryDashboard#3) If I did it again, I would add navigation buttons and place the logo on every page for consistency, as I did in my later projects.


### Account Profitability and Service Tier Analysis
**Question:** What is hurting account profitability across Southwest's 793 accounts, and what's one policy change Southwest can focus on? 

My recommendation is to reassess service costs for Inside Sales, the highest-revenue tier, which has a negative net contribution. [View interactive dashboard.](https://public.tableau.com/app/profile/sanjana.shahreen/viz/AccountProfitabilityandServiceTierAnalysis/AccountPortfolioDashboard) If I did it again, I would spend more time on deeper investigative analysis among the three levers (discounting, tier definition, and cost to serve) before deciding on one. 

### Card Portfolio Review: Contactless Readiness
**Question:** Which non-contactless cards belong in a single early-replacement batch, and what will it cost?

My recommendation is to replace the 440 non-contactless cards that expire in April 2027 or later, at a cost of $3,520. [View interactive dashboard.](https://public.tableau.com/app/profile/sanjana.shahreen/viz/CardPortfolioReviewContactlessReadiness_17924793139620/ExploratoryDashboard) I would use calculated fields to color the replacement batch by card type, separating credit from debit.

---

## More Work

### Card Growth Analysis: Wildcat Rewards Offer 
**Question:** Which customer group should be the target of the first pre-approval pilot mailing?

At the approved FICO cutoff of 670, 128 Gen Z customers qualify for a pre-approved Wildcat Rewards offer, or 26.45% of all eligible customers. This makes Gen Z the strongest group for the initial pilot mailing. [View the interactive dashboard](https://public.tableau.com/app/profile/sanjana.shahreen/viz/CardGrowthAnalysisWildcatRewardsOffer_17930827900370/ExploratoryDashboard) If I did it again, I would try different chart types to find a more distinctive way to show eligibility across generations.

### Brand Standard Application in Tableau 
**What I did:** Rebranded a public IMDb movie dashboard, then built a brief for Priya Natarajan, Editorial Director for IMDb Originals: should IMDb fund a recurring series on non-English-language movies, and which languages should it feature first?

My recommendation is to fund the series, leading with Malayalam and Telugu. Non-English movies rate higher on average but fewer reach 10,000 votes, and since 2020 both languages have been growing in titles above that mark. [View the interactive dashboard](https://public.tableau.com/app/profile/sanjana.shahreen/viz/IMDbBrandStandardsApplication2000-2022/DataMoviesIMDBDashboard) If I did it again, I would label each year's title counts from 2020 onward directly on the chart, so viewers can see the growth my header describes.

AI use: Claude helped me question design choices, write Tableau calculated fields, and refine chart titles and the design justification (November 24, 2026).

---

## Training and Credentials

Certificates are in the [power-bi](power-bi), [adobe](adobe), and [ai](ai) folders.

### Power BI (DataCamp)

**Introduction to Power BI** · completed 9/28 · [Tableau story](https://public.tableau.com/app/profile/sanjana.shahreen/viz/PowerBITrainingCertifications_17907403271130/PowerBIStory)

- **Tools I learned:** The basics of Power BI, including the Power Query Editor, table relationships, filters, and interactions.

- **How I would use it:** For an interactive dashboard a sales leader will explore alone, I would choose Power BI. In Tableau, I had to build my dashboard's interactivity by hand: a filter action so selecting a service tier updated every view, filter cards applied to each worksheet, and a context filter so the Top N filter ran first. Every manual link is a place where a filter can silently miss a worksheet, but Power BI cross-filters visuals on the same page by default, with no setup. However, I would still choose Tableau for a single explanatory chart where I need full control over the design.

**Introduction to DAX in Power BI** · completed 10/6 · [Tableau story](https://public.tableau.com/app/profile/sanjana.shahreen/viz/PowerBITrainingCertifications_17907403271130/PowerBIStory)

- **Tools I learned:** DAX functions, row vs. filter context, quick measures and calculated tables.

- **How I would use it:** In Power BI, I would build margin as a measure, `Margin % = DIVIDE(SUM(Profit), SUM(Revenue))`, instead of the column I used in Excel, where I divided each order line's profit by its revenue. Averaging a 20% margin on a $5 line and a 10% margin on a $5,000 line gives 15%, but the true margin is about 10%. The measure sums profit and revenue before dividing, so it stays correct at every level. This lets Marcus pick a year and drill into quarters himself, with the right margin each time.

**Data Visualization in Power BI** · completed 10/12 · [Tableau story](https://public.tableau.com/app/profile/sanjana.shahreen/viz/PowerBITrainingCertifications_17907403271130/PowerBIStory)

- **What I learned:** Principles of effective data visualization in Power BI, including knowing the audience, choosing between dashboards and pixel-perfect reports, evoking an emotional response, reducing cognitive load, using color effectively, and decluttering a dashboard.

- **How I would use it:** In Power BI, I would rebuild my Account Portfolio dashboard with a treemap sized by revenue and colored by net contribution, so Marcus can drill from Inside Sales into the accounts driving the loss. My Tableau version compared the three service tiers but could not show why Inside Sales loses money. I would use Excel for one-off cleaning and checks, Tableau for explanatory charts, and Power BI for recurring reports that others explore, since a measure defined once gives everyone the same figure. My gap is that I have written DAX on practice datasets but not against messy, real business questions. To close it, I would write three measures a leader would ask for, such as year-over-year margin, and check each against Excel.

### Adobe Express

**Data Storytelling with Adobe Express** · completed 11/3/2026
- **Work sample for:** Marcus Reyes, VP of Sales at Southwest Office Solutions. Reduce Inside Sales' cost to serve, the one policy change that addresses the tier's $16.8K net loss.
- **Links:** [Work sample (PDF)](https://github.com/sanjanashahreen22/mis561-portfolio/blob/main/adobe/Data%20Storytelling%20Work%20Sample.pdf) · [Adobe Express](https://new.express.adobe.com/publishedV2/urn:aaid:sc:VA6C2:c7a73f84-0df4-5426-9890-387387c399a4?promoid=Y69SGM5H&sdid=C4SZ2FYJ&mv=other)
- **Design choice:** Three charts in sequence (tier net contribution, discount bars, account scatter), because Marcus has to choose one of three policy levers and each chart rules one in or out. I removed the Tableau chart titles and the annotation paragraph, because the page and step headlines already carried the message.
- **AI use:** The brand logo was created with Claude Sonnet 5.5 (Anthropic, 2026) in response to the prompt "generate a logo for heron analytics, and pick out the hex codes of the colors in the logo for brand colors" (November 3, 2026).

**Product Pitch with Generative AI in Adobe Express** · completed 11/16/2026
- **Pitch to:** Marcus Reyes. Approve a six-week first phase to take Inside Sales to break-even.
- **Links:** [Pitch deck (PDF)](https://github.com/sanjanashahreen22/mis561-portfolio/blob/main/adobe/shahreen-product-pitch.pdf) · [Adobe Express](https://new.express.adobe.com/publishedV2/urn:aaid:sc:VA6C2:26385dba-2a2b-5fc5-8da7-1e0554896694?promoid=Y69SGM5H&sdid=C4SZ2FYJ&mv=other)
- **Toughest objection:** "What does success look like, and what does the pilot risk?"
- **How slide 6 answers it:** Break-even needs a cost-to-serve cut of about 11.7% ($16.8K ÷ $143.6K). The pilot covers 30% of Inside Sales accounts (about 108 of 359), with the rest as a comparison group, and weekly revenue and complaint tracking comes with a stop rule agreed up front.
- **AI use:** Claude Sonnet 5.5 (Anthropic, 2026) sharpened the talking headers and tested the pitch's design logic.

### AI Fluency
**AI Fluency: Framework and Foundations (Anthropic)** · completed 8/4/2026. The certificate is in the [ai](ai) folder.

---

## How I Use AI

I use AI as a collaborator and thinking partner, following the four D's of the AI Fluency framework. It speeds up the tedious parts of my work, but the reasoning, the recommendations, and the final design decisions stay mine.

**Delegation.** I decide what to hand off and what to keep. I delegate work such as writing and debugging Tableau calculated fields (focus-color logic, selective labels, and net contribution labels), while keeping the parts that need judgment: choosing the recommendation, deciding which chart answers the question, and deciding which feedback to act on.

**Description.** The quality of the output depends on the context I give. For dashboard reviews, I wrote a structured prompt that names the decision maker, the decision, and the Storytelling with Data framework (context, visual selection, clutter, focus, aesthetics and accessibility, and storytelling). It asks for five changes ranked by impact, with the reason for each, and a constraint to not change my numbers or invent data. That gave me a prioritized critique rather than generic advice.

**Discernment.** I treat every suggestion as something to evaluate, not accept. I accepted suggestions that made my figures and wording consistent across dashboards and justifications, because mismatched numbers weaken a recommendation. I rejected others when they conflicted with a dashboard's purpose. For example, I kept my exploratory dashboard's titles neutral and its view open, since it is meant to let the viewer explore the data, and I kept dollar amounts out of the Tables labels to avoid clutter. I record these accepted and rejected suggestions for each project.

**Diligence.** I check AI's output against my data before using it, including calculated fields and any figures it brings up, such as the $3,520 cost of the 440-card batch. Every conclusion and recommendation is mine, and I disclose the tool, the date, and what I used it for with each project above.

**Tools:** Claude (Anthropic) for dashboard critiques, Tableau calculated fields, and refining action titles and design justifications. 
