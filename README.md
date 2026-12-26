# Taewoo Kang · 강태우

I build tools for sellers and run experiments to understand how AI agents and forecasting models behave in practice.

**[Live demo ↗](https://taewoo1.github.io/popup-inventory-demo/)** · Sell the last keyring in Popup Inventory, restock it, then retry the sale.

[Reviewnary](#user-content-reviewnary) · [AgentReadable](#user-content-agentreadable) · [Jeju Green Hour](#user-content-jeju-green-hour) · [Popup Inventory](#user-content-popup-inventory) · [LinkedIn](https://www.linkedin.com/in/taewoo-517b27350/)

## Reviewnary

I founded **Reviewnary** so sellers could see who’s been waiting longest across Naver, Coupang, and Cafe24. The inbox puts reviews and questions in one queue.

![Reviewnary walkthrough with demo data. A seller opens a Coupang review about a color mismatch and sees three ways to handle it.](assets/reviewnary.gif)

For Coupang reviews, sellers can record what to do next. For Cafe24 questions, AI drafts a reply from product details and store policies. The seller approves it before it goes out.

<details>
<summary>How I verified a published Cafe24 reply</summary>

After the seller approved a draft, I verified that Reviewnary could retrieve the published reply from Cafe24 and match it to the approved text. The walkthrough above uses demo data.

[What I verified](https://github.com/TaeWoo1/reviewnary-showcase#what-i-verified)

</details>

[Product walkthrough](https://github.com/TaeWoo1/reviewnary-showcase) · [Run the example](https://github.com/TaeWoo1/reviewnary-showcase#run-the-example)

`React` `TypeScript` `Spring Boot` `PostgreSQL`

## AgentReadable

**Does a hidden tab change an AI agent’s answer?** At Daytona HackSprint Seoul, I built a browser test that asked four models to find the hourly price of an on-demand GPU.

![Replay of one test on a replica pricing page. The agent switches from the preemptible rate of $0.57 to the correct on-demand rate of $0.99 per hour.](assets/agentreadable.gif)

On replicas of the same pricing page, agents answered correctly in **21 of 33** graded runs with tabs and **20 of 20** with both prices visible, an FAQ, and structured data.

<details>
<summary>Did the agents open the On-demand tab?</summary>

Agents got the price right in all 21 runs where they opened the tab and in none of the 12 where they didn’t. In 10 runs, gpt-oss never clicked. In the other two, Qwen tried to click a price row and timed out. I excluded seven runs with browser or infrastructure failures on the tabbed page.

</details>

[See the experiment](https://github.com/TaeWoo1/agentreadable) · [Check the results](https://github.com/TaeWoo1/agentreadable#check-the-results)

`Python` `Chromium` `Daytona` `Nosana`

## Jeju Green Hour

**Can we spot negative electricity prices two days in advance?** I analyzed 922 days of wholesale price data and validated the forecasting models for our team, which won the **Excellence Award (우수상)** at the 2026 Jeju AX Hackathon.

![May 17 and May 18 had 120 and 105 minutes of negative prices. The noon model flagged May 17 only.](assets/two-days.svg)

The noon model flagged 47 days in a 345-day historical evaluation. **39 alerts were right, 8 were false alarms, and 17 Green Days went undetected.**

[Read the analysis](https://github.com/TaeWoo1/jeju-green-hour) · [Compare two days in May](https://github.com/TaeWoo1/jeju-green-hour#two-days-in-may) · [Check the math](https://github.com/TaeWoo1/jeju-green-hour#check-the-math)

<details>
<summary>Watch a separate demo with four forecast updates per day</summary>

This historical replay uses a different model and a 60% cutoff. It flagged May 18, when prices were negative for 105 minutes between 11 am and 2 pm. The noon model in the report missed that day.

![Historical replay with four daily updates. The score for May 18 crosses the demo cutoff.](assets/jeju-green-hour.gif)

</details>

`Python` `pandas` `scikit-learn` `Time series`

## Popup Inventory

I built a local prototype that lets visitors check whether a limited-edition keyring is still in stock at the Seoul and Busan pop-ups.

![Visual replay of a local inventory test. Seoul starts with one keyring, sells out, then receives three. Busan keeps two throughout.](assets/popup-inventory.gif)

I sold the last keyring in Seoul, restocked three, then sent the original sale again. **Seoul still had three. Busan kept both of its keyrings.** The animation shows local API responses with synthetic data.

[See the visitor screens](https://github.com/TaeWoo1/popup-inventory-demo#what-visitors-see) · **[Try the interactive demo](https://taewoo1.github.io/popup-inventory-demo/)** · [Run the tests](https://github.com/TaeWoo1/popup-inventory-demo#run-the-tests)

`Node.js` `HTTP` `Idempotency`
