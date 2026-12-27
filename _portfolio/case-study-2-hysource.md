---
title: "What happens when hydrogen enters a pipeline steel?"
excerpt: "My doctoral research in the HySource project: mitigating hydrogen uptake with gaseous inhibitors (1,000 vppm O₂) and investigating electrochemical hydrogen-induced damage."
collection: portfolio
---

## Why this question matters

Buried steel pipelines are protected against external corrosion using coatings and a technique called cathodic protection (CP), which applies an electrical current to suppress the dissolution of steel. However, excessive cathodic protection can introduce another problem. It can promote the generation of atomic hydrogen at the steel surface, allowing hydrogen to enter the material and potentially cause internal cracking.

Now imagine repurposing that same pipeline to transport hydrogen.

The steel could encounter hydrogen from two different sources:

- **Internally**, from the pressurised hydrogen gas flowing through the pipeline (governed by gas pressure, temperature, and exposure duration).
- **Externally**, from electrochemical reactions associated with cathodic protection, particularly under local overprotection conditions (governed by current density, exposure duration, and electrolyte conditions).

![Schematic representation of the two potential sources of hydrogen ingress in a repurposed pipeline](/images/hysource-figure-1.png)
*Figure 1. Schematic representation of the two potential sources of hydrogen ingress in a repurposed pipeline. Gas pressure, temperature and exposure duration influence internal hydrogen uptake, while current density, exposure duration and electrolyte conditions influence electrochemical hydrogen uptake.*

A system designed to protect a pipeline against one degradation mechanism could inadvertently contribute to another.

**Can we limit hydrogen entry from inside the pipeline while managing the risk of hydrogen-induced damage from outside?**

## My part in the HySource project

My doctoral research contributed to [HySource](https://www.ugent.be/ea/match/sms/en/research/hydrogenmaterialinteraction/hysource.htm), a collaboration between Ghent University’s Sustainable Materials Science group, Soete Laboratory and Fluxys (Belgian natural gas transmission operator), funded by Belgium’s Energy Transition Fund.

HySource investigated strategies to mitigate hydrogen uptake from different sources in gas transmission pipelines. My contribution addressed three interconnected questions:

1. Could gaseous inhibitors reduce hydrogen absorption from the transported gas?
2. Under which electrochemical conditions would hydrogen-induced damage develop, and which microstructural features would make certain steels more vulnerable?
3. Would pre-existing hydrogen damage influence subsequent fracture behaviour during hydrogen service?

## Can a few vppms of oxygen protect steel from hydrogen embrittlement?

Oxygen is commonly associated with the corrosion of steel. Interestingly, under certain conditions, it can also help protect steel against hydrogen embrittlement. To understand this apparent contradiction, I conducted a comprehensive literature review on gaseous inhibitors, bringing together findings from surface science, physical metallurgy and mechanical testing.

Hydrogen travels through a pipeline as molecules (H₂). Before entering the steel, these molecules must interact with the surface and separate into individual hydrogen atoms.

**What if another gas could interrupt this sequence at the very first step?**

Certain gases, including oxygen and carbon monoxide, compete with hydrogen for available sites on the steel surface. By occupying these sites, they can slow down the reactions responsible for hydrogen entry. My review identified gas pressure, inhibitor concentration, exposure duration and mechanical loading as important factors governing inhibition efficiency. These findings guided the experimental investigation that followed.

### When accelerating an experiment changes the answer

Hydrogen uptake under pipeline operating conditions can be extremely low, making accurate measurements challenging.

I investigated the influence of gas pressure, temperature and exposure duration on hydrogen uptake and trapping in four pipeline steels spanning X56, X60 and X70 grades. The experiments combined high-pressure autoclave testing, hydrogen-content measurements and thermal desorption spectroscopy. Increasing temperature helped introduce measurable quantities of hydrogen into the steel. However, it also enabled hydrogen to occupy trapping sites that would otherwise be less accessible under typical pipeline operating conditions.

Accelerating hydrogen uptake could unintentionally introduce trapping behaviour that would rarely occur in service. This finding guided my selection of experimental conditions for the subsequent inhibition studies.

### How much oxygen is enough?

I investigated three oxygen concentrations in hydrogen gas at 100 bar and 80 °C for two days:

| Oxygen concentration | Experimental observation |
| --- | --- |
| 100 vppm (0.01%) | Insufficient to fully suppress hydrogen uptake |
| 250 vppm (0.025%) | Insufficient to fully suppress hydrogen uptake |
| 1,000 vppm (0.10%) | Near-complete inhibition across the investigated steels |

*vppm = parts per million by volume.*

A relatively small change in gas composition substantially reduced hydrogen absorption. However, a pipeline would be expected to operate for decades. Would the inhibition remain effective over longer exposure periods?

### An unexpected finding: where was the hydrogen going?

When I extended the exposure duration from two to four and seven days, the measured hydrogen content increased despite maintaining the same oxygen concentration. At first glance, this suggested that oxygen was gradually losing its protective effect. However, hydrogen could also accumulate within the surface oxide layer or at the interface between the oxide and the underlying steel.

**The measurement established how much hydrogen was present in the specimen, but where was that hydrogen located?**

To investigate this, I compared specimens with their surface oxide intact against specimens from which the oxide had been mechanically removed immediately before hydrogen analysis. Removing the oxide reduced the measured hydrogen content, supporting the hypothesis that some of the additional hydrogen was associated with the oxide layer or the oxide–metal interface. This raised another question for future investigation: would the protective effect persist if mechanical loading disrupted the oxide layer?

### Did oxygen preserve mechanical performance?

I evaluated notched tensile specimens following exposure to nitrogen, pure hydrogen and hydrogen containing 1,000 vppm oxygen. One X70 steel exhibited the highest hydrogen uptake and the clearest evidence of hydrogen-induced mechanical degradation:

| Exposure environment | Average final elongation |
| --- | --- |
| Nitrogen | 1.8 mm |
| Pure hydrogen | 1.5 mm |
| Hydrogen + 1,000 vppm oxygen | 1.7 mm |

*Ex-situ tensile testing of the X70 steel following two days of exposure at 100 bar and 80 °C.*

The addition of oxygen reduced the loss of ductility. Fracture-surface examination provided complementary evidence of its mitigating effect. These findings demonstrated the potential of oxygen as a gaseous inhibitor under controlled static conditions. However, controlling hydrogen entry from the transported gas addressed only one side of the pipeline.

## When corrosion protection becomes a source of damage

### Can steel crack without an externally applied load?

Hydrogen-induced cracking (HIC) can develop even in the absence of an externally applied mechanical load. Hydrogen atoms entering the steel can accumulate at susceptible locations, including non-metallic inclusions and interfaces between different phases. Molecular hydrogen can form within internal cavities, generating local pressure and contributing to crack initiation and growth. When this occurs sufficiently close to the surface, the surrounding material can deform outwards, producing a visible bulge known as a hydrogen blister.

### Mapping the onset of hydrogen damage

I subjected four pipeline steels manufactured between 1972 and 2013 to severe electrochemical hydrogen charging as an accelerated simulation of hydrogen uptake associated with cathodic overprotection. By systematically varying charging current density and exposure duration, I constructed blister maps identifying the conditions under which visible damage first appeared. Increasing the current density accelerated damage initiation. However, specimens exposed to identical conditions exhibited considerable differences in blister size, density and distribution. What made certain steels more vulnerable than others?

### Looking beneath the surface

I combined metallographic cross-sectioning, optical microscopy, scanning electron microscopy and elemental analysis to investigate where cracks initiated and how they propagated. Three observations helped explain the differences in susceptibility:

- **Elongated inclusions provided preferential crack initiation sites.** The St 60.7 steel exhibited the highest susceptibility. Numerous elongated manganese sulphide (MnS) inclusions encouraged hydrogen accumulation and crack initiation, producing a high density of small blisters.
- **Microstructural banding facilitated crack propagation.** Continuous hard bands and susceptible phase interfaces provided favourable pathways for cracks to grow and interact.
- **Some microstructures hindered crack growth.** The L415 hot-bend steel exhibited the greatest resistance. Its acicular ferrite–bainitic microstructure encouraged crack deflection, while fewer susceptible inclusions reduced potential initiation sites.

Under severe charging conditions, I also observed an unusual blister-on-blister morphology, with smaller blisters developing on top of existing larger ones. Cross-sectional examination revealed individual cracks developing on different planes before connecting through a process known as stepwise cracking.

### A surprising connection with my HyFit research

During HyFit, I established that steels with higher open-volume defect concentrations generally absorbed more hydrogen and experienced greater losses in ductility. Would the same relationship explain resistance to hydrogen-induced cracking?

**Interestingly, the material rankings differed.**

The X70 steel accommodated more hydrogen under non-damaging charging conditions than the L485MB steel. Yet the L485MB steel exhibited greater susceptibility to blistering and internal cracking under severe electrochemical charging. Its more continuous microstructural banding provided favourable conditions for local hydrogen accumulation and crack propagation. The amount of hydrogen a steel can accommodate and its resistance to developing internal cracks are related, but distinct, material characteristics. Predicting damage also required considering the spatial arrangement of trapping sites and the available pathways for crack growth.

## Does the steel remember its previous damage?

A pipeline being considered for hydrogen transport may already have experienced decades of service under cathodic protection. Even if previously absorbed hydrogen has escaped from the steel, internal cracks created during earlier exposure could remain.

To investigate whether these defects influenced subsequent fracture behaviour, I examined specimens subjected to a sequential exposure programme:

1. **Introduce controlled damage.** Electrochemically charge specimens under conditions identified through blister mapping.
2. **Allow diffusible hydrogen to escape.** Keep the specimens at ambient conditions for 14 days.
3. **Introduce gaseous hydrogen.** Expose the specimens to hydrogen at 100 bar and 80 °C for 48 hours.
4. **Investigate fracture behaviour.** Compare fracture surfaces against specimens exposed to gaseous hydrogen alone and untreated reference specimens.

The intermediate holding period helped distinguish the influence of persistent physical damage from that of previously absorbed diffusible hydrogen.

### What the fracture surfaces revealed

The L485MB steel provided a particularly striking example. Following exposure to gaseous hydrogen alone, its fracture surface remained largely ductile. However, specimens containing pre-existing electrochemical hydrogen damage exhibited severe splitting accompanied by regions of quasi-cleavage, a fracture morphology associated with more brittle behaviour. The influence of pre-existing damage varied between steels and was generally more apparent in smooth tensile specimens than in notched specimens.

For pipeline repurposing, the material’s previous damage history may be just as important to investigate as its response to the intended operating environment.

## Towards practical pipeline application

The two investigations highlighted complementary opportunities for managing hydrogen-related degradation, from limiting hydrogen entry to identifying microstructural vulnerabilities and assessing existing damage.

Several questions remain before practical implementation:

- Can gaseous inhibitors maintain their effectiveness under prolonged exposure and cyclic loading?
- How do simultaneous internal and external hydrogen sources interact throughout the pipeline wall?
- How can accelerated laboratory damage thresholds be translated into practical cathodic protection limits?

The experimentally effective oxygen concentration and blistering thresholds remain specific to the investigated laboratory conditions. Their translation into pipeline operating limits requires further validation.

## What I learnt

HySource strengthened my ability to investigate an engineering problem across multiple disciplines, connecting surface chemistry, electrochemistry, hydrogen transport, microstructural heterogeneity and fracture mechanisms.

It also challenged several assumptions. A higher measured hydrogen content did not necessarily indicate greater hydrogen penetration into the underlying steel. Similarly, a material capable of absorbing more hydrogen did not always exhibit the greatest susceptibility to internal cracking.

Investigating these differences developed my ability to question experimental observations, formulate alternative explanations and select complementary techniques to evaluate them.

Perhaps the most valuable lesson was recognising that understanding hydrogen-related degradation requires considering where hydrogen enters, where it accumulates, what damage it creates and what remains after it leaves.

**Skills demonstrated:** experimental design · critical literature review · high-pressure autoclave testing · electrochemical hydrogen charging · microstructural characterisation · hydrogen analysis · mechanical testing · fractography · degradation mechanism identification · mitigation strategy development

**Research outputs:** Two first-author publications in the *International Journal of Hydrogen Energy*:
- [Gaseous inhibitors: A comprehensive overview on mitigating hydrogen embrittlement in pipeline steels](https://doi.org/10.1016/j.ijhydene.2024.08.018) (2025).
- [Understanding the role of oxygen in preventing hydrogen embrittlement in pipeline steels](https://doi.org/10.1016/j.ijhydene.2026.156142) (2026).
