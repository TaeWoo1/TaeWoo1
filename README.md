# Taewoo Kang · 강태우

I build AI tools for online sellers and test how well AI agents read the web. My background is in natural language processing and data analysis.

[Reviewnary](#reviewnary) · [AgentReadable](#agentreadable) · [Jeju Green Hour](#jeju-green-hour) · [Popup Inventory](#popup-inventory) · [LinkedIn](https://www.linkedin.com/in/taewoo-517b27350/)

## Reviewnary

I founded **Reviewnary** so sellers could see who’s been waiting longest across Naver, Coupang, and Cafe24. The inbox puts reviews and questions in one queue.

![Reviewnary walkthrough with demo data. A seller opens a Coupang review about a color mismatch and sees three ways to handle it.](assets/reviewnary.gif)

For Coupang reviews, sellers can record what to do next. For Cafe24 questions, AI drafts a reply from product details and store policies. The seller approves it before it goes out.

<details>
<summary>How I checked a live Cafe24 reply</summary>

After the seller approved a draft, I verified that Reviewnary could retrieve the published reply from Cafe24 and match it to the approved text. The walkthrough above uses demo data.

[What I verified](projects/reviewnary/README.md#what-i-verified)

</details>

`React` `TypeScript` `Spring Boot` `PostgreSQL` · [Product walkthrough](projects/reviewnary/README.md) · [Run the example](projects/reviewnary/README.md#run-the-example)

## AgentReadable

**Does a hidden tab change an AI agent’s answer?** At Daytona HackSprint Seoul, I built a browser test that asked four models to find the hourly price of an on-demand GPU.

![Replay of one test on a replica pricing page. The agent switches from the preemptible rate of $0.57 to the correct on-demand rate of $0.99 per hour.](assets/agentreadable.gif)

On replicas of the same pricing page, agents answered correctly in **21 of 33** graded runs with tabs and **20 of 20** with both prices visible, an FAQ, and structured data.

<details>
<summary>Did the agents open the On-demand tab?</summary>

Agents got the price right in all 21 runs where they opened the tab and in none of the 12 where they didn’t. In 10 runs, gpt-oss never clicked. In the other two, Qwen tried to click a price row and timed out. I excluded seven runs with browser or infrastructure failures on the tabbed page.

</details>

`Python` `Chromium` `Daytona` `Nosana` · [See the experiment](projects/agentreadable/README.md) · [Check the results](projects/agentreadable/README.md#check-the-results)

## Jeju Green Hour

**Can we spot negative electricity prices two days in advance?** I analyzed 922 days of wholesale price data and validated the forecasting models for our team, which won the **Excellence Award (우수상)** at the 2026 Jeju AX Hackathon.

![May 17 and May 18 had 120 and 105 minutes of negative prices. The noon model flagged May 17 only.](projects/jeju-green-hour/two-days.svg)

The noon model flagged 47 days in a 345-day historical evaluation. **39 alerts were right, 8 were false alarms, and 17 Green Days went undetected.**

[Read the analysis](projects/jeju-green-hour/README.md) · [Compare two days in May](projects/jeju-green-hour/README.md#two-days-in-may) · [Check the math](projects/jeju-green-hour/README.md#check-the-math)

<details>
<summary>Watch a separate demo with four forecast updates per day</summary>

This historical replay uses a different model and a 60% cutoff. It flagged May 18, when prices were negative for 105 minutes between 11 am and 2 pm. The noon model in the report missed that day.

![Historical replay with four daily updates. The score for May 18 crosses the demo cutoff.](assets/jeju-green-hour.gif)

</details>

`Python` `pandas` `scikit-learn` `Time series`

## Popup Inventory

I built a local prototype so visitors could check whether a limited-edition keyring was still available at their nearest pop-up store.

![Visual replay of a local inventory test. Seoul starts with one keyring, sells out, then receives three. Busan keeps two throughout.](assets/popup-inventory.gif)

This demo visualizes responses from the local API using synthetic data. I sold the last keyring in Seoul, then added three. **Busan stayed at two** throughout the test.

<details>
<summary>What happens if the same sale arrives twice?</summary>

I sent the same sale ID twice. The second request returned `replayed: true` and left the count unchanged. A new sale while Seoul was sold out returned `409 Conflict`. Retrying the same restock event also left the count unchanged.

</details>

`Node.js` `HTTP` `Idempotency`
