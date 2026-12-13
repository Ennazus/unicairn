---
title: "The longer I study VMT, the more I know what I don't know"
description: "Twenty years of trying to estimate and forecast VMT, with induced travel from highway capacity as the test case: measure the short run, and treat the long run as deep uncertainty."
pubDate: 2026-12-12
author: "Suzanne Childress"
tags: ["VMT", "induced travel", "evidence", "travel modeling"]
draft: true
---

In Denver around 2010, I made maps of household travel survey and model results across the region, coloring each area by how much its households drove. Dense downtown neighborhoods with frequent transit drove much less than the low-density, car-dependent areas at the edge of the region. I made the same kind of maps in Seattle and the Bay Area later and saw the same pattern each time. The relationship is strong and intuitive, but it doesn't tell a region what to do next, mostly because **changing land use policy is not based on an optimization model**. So planners have tried to reduce VMT through transportation policy instead, with pricing, transit, parking and road capacity, and that is where things get tangled up.

<figure>
  <iframe src="/figures/vmt-twenty-years/puma_density_scatter.html" title="Denser places drive less" width="100%" height="520" style="border:0" loading="lazy"></iframe>
  <figcaption>Denser places drive less. Daily vehicle miles per person against residents per square mile for 34 Puget Sound areas, PSRC Household Travel Survey, 2023 and 2025. The fitted line falls about six daily miles per person for each tenfold increase in density.</figcaption>
</figure>

A couple of years before I made those maps, around 2008, I was working on a Denver transit project with David Kurth of Parsons Transportation Group, an expert in travel demand model development and validation, and he told me that the reason to build light rail is not to relieve congestion. I can't remember the reason he gave instead, but I remember being shocked, because I assumed relieving congestion was the whole point: you build transit, some people switch off the roads and onto the trains, and the roads get a little less crowded. That logic makes sense on first glance, and it turns out not to be that simple for transit, any more than it is that simple for building roads, **because each one feeds back into economic development, into how people change their travel over time, and into where and how land gets developed, and all of that is complex and political.**

This post is an account of what twenty years of trying to estimate and forecast VMT, first as a modeler at three regional agencies and now as a data scientist, has taught me. Induced travel from highway capacity is the test case because we have been studying this more deeply recently in California.

## What I believed

Early in my career I believed that a sufficiently good model would give us a credible long-range forecast of VMT: if we represented individual behavior faithfully, with detailed feedback among travel, congestion and land use, the micro interactions would add up reliably to the regional outcome. At PSRC I helped build SoundCast, the Puget Sound region's activity-based model, which simulates each person's day tour by tour on a detailed network, and with Brian Lee I led the [four waves of the region's household travel survey household travel survey]([https://www.psrc.org/our-work/household-travel-survey-program](https://www.psrc.org/our-work/household-travel-survey-program)) that supplied data to SoundCast. I still think SoundCast represents many complex relationships well, such as figuring out how road user charges would affect travel and showing how land use relates to travel behavior at a fine level of geography.

## The tunnel

<figure style="float: right; margin: 0 0 1rem 1.5rem; width: 22%; min-width: 120px;">
  <img src="/Brigid_Bus.jpg" alt="Brigid on a transit bus, heading to daycare" style="width: 100%; border-radius: 8px; display: block;" />
  <figcaption style="font-size: 0.78rem; color: #a6a6c8; margin-top: 0.4rem; line-height: 1.4;">Brigid on the bus downtown, when day care was across the street from my office.</figcaption>
</figure>

When a tolled tunnel replaced the Alaskan Way Viaduct in Seattle, the project came with careful forecasts of traffic volumes and toll revenue, and I worked on a before/after study of the change using big data. Within about a year, COVID had made those forecasts irrelevant. Before COVID, my three-year-old daughter Brigid and I rode the bus downtown together all the time, since her day care was near my office. Once the office closed, I still had to get her to day care, so I drove her through the new tunnel, faster than I should have, with downtown empty around us, and then drove back home to work. None of the forecasts had planned for that of course.

## Plan Bay Area

California requires each MPO to show that its long-range plan meets a state greenhouse gas target, which for Plan Bay Area 2050+ was a 19% per-capita reduction in emissions from cars and light trucks by 2035, relative to 2005. I was at MTC during that cycle, building the region's next travel model while colleagues ran the current one for the plan. Like every MPO under SB 375, the team needed results consistent with the published research on how land use, pricing and road capacity change driving, and for strategies no regional model represents, such as e-bikes and bikeshare, it relied on the off-model methods that MTC documents publicly.

A regional model has some important facets that the research body doesn't because it containts region's actual network and land use along with a detailed, agreed-upon future for both, and **the feedback between them is why the model's results don't match an elasticity taken from the research once congestion and location choices adjust together**. Its weakness is that its sensitivities to change are hard to test against anything observed, so it is incredibily challenging to show the model is correctly sensitive to any change. The research has limits of its own, which I take up below, and I came away convinced that neither offers strong grounds for long-range planning.

## What I stopped believing

I no longer think a more detailed model will produce a credible long-range forecast of VMT on its own. The inputs carry too much uncertainty, from pandemics and fuel prices to tax policy and where jobs and housing actually locate, and there is little reason to assume the relationships among those variables stay fixed over thirty years, so a model can represent individual behavior faithfully and still miss the regional outcome because conditions have changed since it was estimated.

Over time, I became much more interested in statistical measurement, first starting with household travel surveys. Working with connected vehicle data recently, I can observe VMT on the road network over time with a fidelity I never had as a modeler, and that shifts what can count as evidence. My conclusion is that we do not have, and may never have, a reliable way to estimate long-range future VMT, while there is a great deal we can do in the short term if we ground it in what has been clearly observed.

<figure>
  <iframe src="/figures/vmt-twenty-years/puma_vmt_map.html" title="Daily vehicle miles per person by home area, PSRC Household Travel Survey, 2023 and 2025 pooled" width="100%" height="640" style="border:0" loading="lazy"></iframe>
  <figcaption>Daily vehicle miles per person by home area, PSRC Household Travel Survey, 2023 and 2025 pooled. This map stops at areas of roughly 100,000 people because a survey of a few thousand households cannot support anything finer.</figcaption>
</figure>

Disclosure: At StreetLight I am building new methods for estimating VMT that will allow for much more granular measurement. **These views are solely my own 100% and do not reflect the views of StreetLight or Jacobs.**

The sections below test that conclusion on induced travel with an evidence framework I am developing, which asks how strong the evidence for an intervention is and how well it fits the decision practitioners actually face.

In my view, **planners don't check their data and model results against the published research enough**, and I would like that to change. When I did that check for induced travel on a single project, the research turned out to be weak mostly because of the methods.

## The short run: does a capacity project increase network VMT?

We don't know yet. Traffic on the widened road usually goes up, but every project-level study I found measured the facility or its corridor, so none can say how much of that increase is new driving and how much is traffic moving over from other routes. A 2026 Tennessee DOT study by the University of Memphis looked at traffic on 87 widened segments and found it rose on average but not significantly, with large increases on some road types and decreases on others; because it measured only the widened roads, it cannot say how much of that change was new driving and how much was traffic shifting from nearby routes. ([report](https://rosap.ntl.bts.gov/view/dot/92824/dot_92824_DS1.pdf)). A CARB-funded study by Michael Anderson at UC Berkeley used PeMS data at four California sites where HOV or HOT lanes were added, compared them with placebo locations where no lanes were added, and found significant short-run increases in speeds and traffic flows at all four, generally larger at peak hours ([CARB](https://ww2.arb.ca.gov/node/44706)), and an interrupted time series thesis on SR-4 found a significant VMT increase in the direction that gained a general-purpose lane and none in the direction that gained an HOV lane ([thesis](https://escholarship.org/uc/item/0670680s)). A 2025 systematic review by Volker, Kim and Hernandez Rios found no empirical studies of induced travel from auxiliary lanes or interchanges, and its view that the evidence is strong for major highways comes from an earlier synthesis built on the same metro-scale instrumental variables studies I take up below ([NCST](https://ncst.ucdavis.edu/research-product/exploring-induced-travel-effects-minor-arterials-auxiliary-lanes-and-interchanges)).

Anderson's placebo locations are the kind of comparison I argue for below, and we need many more studies like his. Most of these studies count traffic on the widened facility or its corridor, which treats diverted trips as new travel and lets nearby comparison corridors absorb some of the diversion. Configuration matters as well, since a new alignment that shortens a route can reduce VMT before any land use response begins.

**Evidence strength: Low-moderate.** The few studies agree on direction, but most rely on facility or corridor counts, few have comparison groups, and most are reports or theses.

**Fit to the decision: Moderate.** The studies ask about the right kind of project, yet network spillover and narrow measurement keep them from answering the network question, which current data could answer across many projects.

## The long run: what happens as land use responds?

At metropolitan scale over decades the association is consistent, but for a specific project nobody knows, and I doubt a point estimate is possible. The long-run effect works through development and location choices that unfold over ten to twenty years while employment, housing markets and travel behaviors shift underneath, and because agencies widen roads where traffic is already growing, capacity and VMT drive each other. A comparison region that tracked the project region before construction has no reason to keep tracking it for two decades. Much of the literature also derives its long-run elasticity from a short-run estimate and an assumed adjustment rate, and the sign itself can change, since a project that shortens trips today can lengthen them later if better access pulls development outward.

**Evidence strength: Low for any specific project.** The metro-scale association is well documented, and no study measures the long-run effect of a single project.

**Fit to the decision: Low.** Feedback between capacity and demand, land use that changes with the network, and shifting regional conditions mean metro averages cannot stand in for one project, which makes this a deep uncertainty problem where the goal is a decision that holds up across plausible futures.

## Why density is clearer to me


The density relationship in the opening scatter is harder to argue with than induced travel because the mechanism is direct. Putting more households in dense places with frequent transit changes what sits close to them: destinations are nearer, more trips can be walked or taken on transit, and fewer households need a second car. Nothing in that chain depends on congestion relief that later fills back in, or on development that slowly migrates toward new capacity, so there is no hidden feedback waiting to reverse the effect. Adding lane miles works through travel time savings that invite more driving, shift where people live and where firms locate, and play out over decades in ways no single study can isolate.

The density evidence has its own weakness, which is self-selection: people who prefer to drive less choose to live in dense places, so the gap between Seattle's core and the exurbs overstates what moving one household would change. Self-selection affects how large the effect is, but not its direction. I also have some ideas of how we can examine the self-selection question better with big data.

## Where the standard number comes from

Since 2020, Caltrans has required an induced travel analysis for projects that add highway capacity, and its standard tool, the NCST Induced Travel Calculator, applies an elasticity near 1.0 to a project's added lane miles. That value traces to Duranton and Turner (2011), who regressed VMT on lane miles across US metropolitan areas using the 1947 interstate plan, 1898 rail routes and early exploration routes as instruments, while the 0.75 used for other road classes traces to Cervero and Hansen (2002), whose three-stage least squares model is also an instrumental variables method. For about a decade practitioners treated both as settled, but since 2019 econometricians have documented serious problems with how instrumental variables are used in practice:

- The usual test for a good instrument is too easy to pass. Researchers check whether the instrument predicts highway building strongly enough, and the common rule of thumb for "strong enough" turns out to be about ten times too low (Lee et al. 2022).
- Many published results fall apart under scrutiny. When one economist re-ran more than 1,300 published analyses that used this method, the significant results often depended on just one or two data points (Young 2022).
- Old routes affect today's driving in other ways. An 1898 rail line or a 1947 highway plan tends to run through places that became economic centers, and being an economic center changes how much people drive for reasons that have nothing to do with highway capacity. When that happens, the method gives the highways credit for driving they didn't cause (Mellon 2025, AJPS).

## What strong evidence would look like

For a planner deciding on a specific project, the strongest evidence would estimate the change in network VMT for comparable projects against a credible counterfactual, and the weakest would simply restate a model's assumptions. From strongest to weakest:

1. **Many comparable projects, each with a credible counterfactual.** Staggered-adoption event studies or synthetic controls across dozens of similar projects, with network VMT in each area of influence as the outcome, pre-trends shown, five to ten years of follow-up, and effects modeled by pre-project congestion, regional growth and network redundancy. A placebo distribution from comparable places where nothing was built shows what normal variation looks like.
2. **One project, quasi-experimental design.** Synthetic control or difference-in-differences on a single project with network VMT and clean pre-trends. Credible for that project; one case cannot separate the project from whatever else happened in the region.
3. **Aggregate panels.** Metro or county lane miles against VMT, with instruments or fixed effects, and meta-analyses of these. Answers the average effect of capacity growth across places and decades.
4. **Before/after without a comparison.** Facility counts before and after opening. Cannot separate the project from regional trends or new travel from diversion.
5. **Cross-sectional comparisons.** Places with more lanes have more VMT, with heavy reverse causation.
6. **Model outputs.** Travel demand model forecasts and calculators applying borrowed elasticities. These outputs restate their assumptions.

The top level barely exists for capacity projects, because observing network-wide VMT before and after many projects was too expensive with permanent count stations alone, and connected vehicle and location data now make it feasible for short-run effects.

## The table


| Outcome                                   | Evidence strength | Range of effects                                               | Fit to the decision                                     |
| ----------------------------------------- | ----------------- | -------------------------------------------------------------- | ------------------------------------------------------- |
| Traffic on the widened facility           | Moderate          | Consistent increases in AADT after expansion (project studies) | Low: counts can include rerouted trips from other roads |
| Short-run network VMT, specific project   | Low-moderate      | Direction consistent; magnitude rarely measured network-wide   | Moderate                                                |
| Long-run metro VMT, average across places | Moderate          | Elasticities near 0.75 to 1.0 (aggregate panels)               | Low: different scale and era                            |
| Long-run VMT, specific project            | Low               | No project-level estimates                                     | Low                                                     |
| Land use and location response            | Low               | Not measured at project scale                                  | Low                                                     |
| Auxiliary lanes and interchanges          | Very low          | No empirical studies found                                     | Low-moderate                                            |




## What this means

Across metropolitan areas and decades, more lane miles went with more driving, and many studies agree on that direction, but what a specific widening will do to network VMT remains largely unmeasured. That means revising what I wrote in the parking review, where I called induced demand strong evidence: it holds at the metropolitan scale where it was measured, and planners now apply it to single projects as a forecast without support for that use.

The two time horizons call for different responses. Short-run effects can be measured today by comparing network VMT before and after many projects against a placebo distribution from places where nothing was built, and assembling that record is mainly a matter of funding and collaboration. Long-run effects belong to deep uncertainty, where practitioners should treat calculator output as one scenario among several and choose projects that perform acceptably across them.

What I would ask of the field:

- **Modelers:** report model sensitivities alongside forecasts, and test them against observed changes wherever a recent project allows it.
- **Researchers:** study the short-run response to specific projects across many projects, with network VMT as the outcome, and publish the null results too.
- **Agencies and funders:** pay for a shared record of observed responses to real projects, open to academic evaluation, so the next plan rests on what was measured.
- **Regulators:** evaluate plans on how they perform across a range of futures, and drop the expectation that long-range models confirm a single elasticity.

*Disclosure: I work at StreetLight Data, which provides connected vehicle and location data of the kind this measurement would use.*

## A note on method

As with the earlier pilots, this is a framework test, not a systematic review. I have not run a comprehensive search or applied formal inclusion criteria. Much of the recent project-level work is in agency reports and theses; I have marked which sources are peer reviewed below.

The evidence assessment framework is described in a companion document: [Drawing Lines of Evidence: From What We Can See to What We Can Prove](https://unicairn.com/research/drawing-lines-of-evidence/).

## Working evidence table

Induced travel sources, by where they sit on the ladder. Every row still needs checking against the source before publishing.


| Source                                                                                                                                                            | Design                                                | Scale                 | Outcome               | Ladder level   | Peer reviewed                              |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- | --------------------- | --------------------- | -------------- | ------------------------------------------ |
| [Tennessee DOT / U. Memphis (2026)](https://rosap.ntl.bts.gov/view/dot/92824/dot_92824_DS1.pdf)                                                                   | Before/after and regression, facility-level IV search | Individual facilities | AADT, VMT             | 2–4, to verify | No (agency report)                         |
| [Anderson, UC Berkeley, CARB-funded managed-lane study](https://ww2.arb.ca.gov/node/44706)                                                                        | Before/after with placebo locations                   | Individual projects   | Traffic flows         | 2–4, to verify | No (agency report)                         |
| [SR-4 thesis](https://escholarship.org/uc/item/0670680s)                                                                                                          | Interrupted time series                               | One corridor          | Corridor VMT          | 4              | No (thesis)                                |
| [Volker, Kim, Hernandez Rios (2025)](https://ncst.ucdavis.edu/research-product/exploring-induced-travel-effects-minor-arterials-auxiliary-lanes-and-interchanges) | Systematic review                                     | Facility types        | Elasticities          | Synthesis      | No (report)                                |
| [Kim, UC ITS (2025)](https://ucits.org/projects/improving-induced-travel-demand-forecasting-for-different-road-types-a-research-synthesis-and-meta-analysis)      | Meta-regression                                       | Road types            | Pooled elasticities   | Synthesis      | Check                                      |
| [U. Memphis dissertation (2025)](https://digitalcommons.memphis.edu/etd/3920)                                                                                     | Meta-analysis plus Tennessee panel                    | City to state         | Elasticities          | Synthesis / 3  | No (dissertation)                          |
| [Manville, UCLA ITS (2024)](https://rosap.ntl.bts.gov/view/dot/86955/dot_86955_DS1.pdf)                                                                           | Expert panel review                                   | Literature            | Elasticity assessment | Synthesis      | No (report)                                |
| [Ivanchak, advised by Erhardt (2022)](https://uknowledge.uky.edu/ce_etds/119)                                                                                     | National decomposition                                | US, 1980–2019         | VMT growth by source  | 3              | No (thesis); ask Greg about published work |
| Duranton and Turner (2011), AER, [doi:10.1257/aer.101.6.2616](https://doi.org/10.1257/aer.101.6.2616)                                                             | IV panel, historical instruments                      | US metros             | Metro VMT             | 3              | Yes                                        |
| Cervero and Hansen (2002), JTEP 36(3)                                                                                                                             | 3SLS simultaneous equations                           | California counties   | VMT                   | 3              | Yes                                        |


IV methods sources, all cited in the section on standard numbers: Lee et al. (2022, AER), Keane and Neal (2023, J. Econometrics; 2024, Annual Review of Economics), Young (2022, European Economic Review), Lal et al. (2024, Political Analysis), Mellon (2025, AJPS), Andrews, Stock and Sun (2019, Annual Review of Economics), Angrist and Kolesár (2024, J. Econometrics). Blandhol et al. is an NBER working paper, revised 2025; check publication status.