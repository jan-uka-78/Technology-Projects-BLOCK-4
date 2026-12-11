
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** Google
- **One digital platform**  TikTok

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

Google has made substantial progress in clean energy procurement and data-centre efficiency, yet its overall greenhouse-gas emissions increased as AI-driven electricity demand and infrastructure expansion accelerated. Google reported total GHG emissions of 14.3 million tCO₂e in 2023, 48% above its 2019 baseline, despite achieving approximately 64% carbon-free energy across its global data-centre and office load on an hourly basis.[1][2]

TikTok's environmental impact is dominated by the energy required to deliver and recommend billions of short-form videos. While parent company ByteDance has committed to operational carbon neutrality and 100% carbon-free electricity by 2030, public reporting remains less detailed than that of major hyperscalers.[3][4]

Most impactful recommendation for Google: publish region-level location-based (LB) emissions and water-use metrics for every cloud region. This would allow customers to make carbon-aware deployment decisions based on actual grid conditions.[1]

Most impactful recommendation for TikTok: make non-urgent analytics and recommendation-model training workloads carbon-aware by shifting them to lower-carbon regions and cleaner grid hours. This reduces LB emissions without affecting user experience

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
Google reported 14.3 million metric tonnes CO₂e total GHG emissions in 2023, a 13% increase from 2022 and 48% above its 2019 baseline.[1][2]

Scope 1 emissions decreased by 13% compared with 2022, while Scope 2 emissions increased by 37% and Scope 3 emissions increased by 8%.[2]

Scope 3 emissions accounted for approximately 75% of Google's total emissions, largely driven by purchased goods and services, including data-centre construction and hardware supply chains.[2]

Google's global operations achieved approximately 64% carbon-free energy (CFE) on an hourly basis in 2023.[1]

Google continues to pursue its goal of operating on 24/7 carbon-free energy by 2030, matching electricity consumption with clean energy every hour of every day.[1]

Google data centres consumed more than 24 TWh of electricity in 2023, representing a 17% increase from 2022.[2]

Google reported data-centre water consumption of approximately 6.1 billion gallons (23.1 billion litres) in 2023, up 17% from 2022.[2]

Google replenished approximately 18% of freshwater consumed across its offices and data centres in 2023, while continuing work toward a long-term target of replenishing 120% of freshwater consumption in water-stressed basins.[1]

Google's average annual Power Usage Effectiveness (PUE) was 1.10 in 2023, compared with an industry average of 1.58.[1]

Google introduced a water-risk framework to help select cooling technologies based on local watershed conditions, future water demand and carbon-free energy availability.[1]

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*
Location-based (LB) emissions reflect the actual carbon intensity of the electricity grid supplying a facility. Market-based (MB) emissions adjust results using renewable-energy contracts, power purchase agreements (PPAs), or renewable energy certificates (RECs). LB emissions are the more useful engineering metric because they show the real-world impact of operating workloads in a specific region and at a specific time.

Google Cloud's Carbon Footprint tool enables customers to measure emissions associated with their cloud workloads and supports sustainability reporting and optimization decisions.
### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*
Data-centre siting involves a difficult balance among latency, electricity cost, carbon intensity and water availability. Locating infrastructure near users may improve service quality and reduce network latency, but the local grid may have higher carbon intensity than alternative regions. From an LB perspective, a workload running in a coal-heavy grid region generates significantly more emissions than the same workload running where renewable or low-carbon electricity is abundant.

Water presents a second major trade-off. Evaporative cooling can provide excellent energy efficiency but may require large quantities of freshwater during hot periods. Air-cooled or refrigerant-based systems reduce water consumption but often require more electricity, potentially increasing LB emissions when powered by carbon-intensive grids. Researchers and sustainability analysts increasingly warn that peak-day water demand, rather than annual averages alone, can create stress for local communities during heat waves and droughts. Google's adoption of a water-risk framework demonstrates awareness of these challenges, but greater disclosure of site-level water demand and peak usage would improve transparency.


## 3) Case B — Digital platform: <Platform name>

*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*
TikTok's parent company, ByteDance, announced a commitment to achieve operational carbon neutrality by 2030 and reduce operational emissions by 90% from a 2021 baseline.

ByteDance has also committed to sourcing 100% carbon-free electricity for global operations by 2030.

The company states that data-centre electricity consumption represents the largest share of operational emissions, making renewable-energy procurement a priority.[8]

ByteDance reported that some recent facilities are already operating on carbon-free electricity. Its Norway data centre, used for European operations, is powered entirely by renewable electricity.

Compared with companies such as Google, Microsoft and Amazon, ByteDance publishes substantially less detailed public information regarding Scope 1, Scope 2 and Scope 3 emissions, electricity consumption, water use and regional environmental performance.
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*
TikTok's primary workloads are video storage, content delivery networks (CDNs), recommendation systems and AI model training. Continuous video streaming generates significant electricity demand across data centres, networks and end-user devices. The most practical near-term LB-emission reduction opportunity is carbon-aware scheduling of non-urgent jobs such as recommendation-model retraining, batch analytics and data processing. Rather than running immediately, these tasks can be executed when renewable generation is abundant or in regions with lower grid carbon intensity. Because these activities are largely invisible to users, shifting them in time or location can lower emissions without affecting quality of experience (QoE).
### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

Public data on TikTok's water consumption remains limited. ByteDance has disclosed ambitious carbon and renewable-energy goals but has not published water-use effectiveness (WUE) metrics comparable to those reported by major hyperscale operators.[3][4] Because TikTok relies heavily on large-scale data-centre infrastructure, water consumption may become increasingly important as AI and video demand grow. The company should publicly report annual water withdrawals, WUE, water-stressed-site performance and peak-day consumption indicators to enable independent assessment. Such disclosure would align TikTok more closely with leading industry reporting practices.

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*
For Google

Google should publish region-level location-based electricity emissions, carbon intensity and water-use metrics across all Google Cloud regions. Customers increasingly want to make deployment decisions based on actual environmental impacts rather than market-based accounting alone. Google should also disclose peak-day water demand and region-specific WUE values, especially in water-stressed areas. These measures are technically feasible because the company already collects much of the underlying operational data and would improve transparency for cloud customers and regulators.

For TikTok

TikTok should deploy carbon-aware scheduling by default for all non-interactive workloads, including recommendation-model retraining, analytics processing and other batch computing tasks. The platform should also prioritize renewable-powered facilities such as its Norway region whenever latency requirements permit. Finally, ByteDance should begin publishing annual Scope 1, 2 and 3 emissions, electricity consumption and water metrics in a format comparable to major cloud providers. Better transparency would allow researchers and users to evaluate progress toward the company's 2030 commitments.
## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)
Google. Google 2024 Environmental Report (2024). https://sustainability.google/reports/google-2024-environmental-report/

Trellis. Google reports 13% emissions increase fueled by AI (2024). https://trellis.net/article/google-reports-13-emissions-increase-fueled-ai/

ByteDance. ByteDance Commits to Operational Carbon Neutrality by 2030 (2023, updated 2026). https://www.bytedance-global.com/newsroom/carbon-neutrality-2030

ByteDance. Our Commitments (Climate Action and Carbon Neutrality Commitments). https://www.bytedance.com/en/commitments

International Energy Agency (IEA). Electricity and data-centre decarbonisation analyses and GHG Protocol guidance on location-based versus market-based accounting.

Google Cloud. Google Cloud Carbon Footprint. https://cloud.google.com/carbon-footprint

Google. 2024 Environmental Report: Water Stewardship and Data Centre Operations (2024). https://sustainability.google/reports/google-2024-environmental-report/

TikTok for Business. Sustainability on TikTok (2025). https://issuu.com/tiktokforbusinesseu/docs/sustainability_on_tiktok

Google. Our 2024 Environmental Report (Google Blog, 2024). https://blog.google/company-news/outreach-and-initiatives/sustainability/2024-environmental-report/
> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
