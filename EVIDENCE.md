# What was found: Factory what if

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 1 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
Strong for process plants: Imubit claims 300+ applications deployed (https://imubit.com), Applied Computing raised $20M led by KBR and claims revenue in the double-digit millions (https://thenextweb.com/news/applied-computing-20m-series-a-orbital-oil-gas), and Indorama is a named customer. These are company claims. For robot cells and warehouse schedules: none found.

## Who might pay
Process and operations engineers at refineries, chemical, cement and mining sites already pay for this. For the remaining gap it would be controls or maintenance engineers at packing and machine-loading lines, but no named buyer was found.

## What the second check changed
The main answer holds. Imubit's pages clearly describe models built on a plant's own data, joined into a simulator where a team tries a change first, and that is the strongest match. The first answer missed Fero Labs, which sells a product called Fero Simulator for testing settings and recipe changes. It also overstated the gap in schedules. minds.ai sells scheduling software for chip factories with if/then analysis, and GlobalFoundries is named as a partner. Quantivly sells what-if tests of staffing, slots and opening hours on a hospital imaging department's own data and calls it a world model. Neither page says how much of the prediction is learned from logs, and neither is a warehouse, so that corner is crowded but not proven taken. For jammed robots, Olis Robotics sells remote viewing and recovery, so a person can already look and act; I found no preview feature and no buyer asking for one. I lowered promise from 2 to 1 because the idea as written is already sold by several firms, and the leftover has no visible demand.

## Closest matches
- [Fero Labs (Fero Simulator)](https://www.ferolabs.com/platform/fero-simulator) (company, same): Sells a virtual copy of a customer's production process, built with machine learning and kept in step with live data, to test settings, recipes and sequences first and show the range of likely results.
- [Imubit (home page and pilot page checked again)](https://imubit.com) (company, same): Builds models of each unit from the plant's own history guided by first principles, and claims 100+ controllers running in closed loop and 300+ applications deployed.
- [Applied Computing (Orbital home page)](https://appliedcomputing.com) (company, same): Calls Orbital a world model for energy that learns from a plant's data, physics and documents, and says it helps engineers predict, optimise and simulate.
- [minds.ai (Maestro)](https://minds.ai/maestro) (company, near): Sells scheduling software for chip factories that uses reinforcement learning on its own simulation engine and offers if/then analysis; the page does not say the simulator is learned from the factory's logs.
- [Quantivly](https://quantivly.com) (company, near): Lets hospital imaging departments test new slot templates, staffing or opening hours on their own data and calls its product a world model of radiology operations; how the prediction works is not public.
- [Basetwo AI](https://www.basetwo.ai) (company, near): Fits part-physics, part-data models to a drug or chemical maker's past batches and simulates many recipes before the next run.
- [Olis Robotics (Olis Connect)](https://www.universal-robots.com/marketplace/products/01tP40000071NWvIAM/) (company, loose): Sells a camera and browser kit for remotely watching a robot cell and recovering it after an error; the page mentions no preview of what a fix would do.
- [Imubit](https://imubit.com/how-it-works/) (company, same): Learns a model of each unit from its own operating history and delivers a what-if simulator where a team can try a change before making it on the plant; its home page claims 100+ controllers running in closed loop.
- [Applied Computing (Orbital)](https://appliedcomputing.com/customer-stories/indorama-ventures) (company, same): Sells what it calls a world model for energy; at an Indorama Ventures unit in Texas it was trained on more than four years of control-system and lab history, bounded by physics, and signed off by the plant's engineers, though live use is still in progress.
- [Aleph Digital Technologies (Aleph Omega)](https://www.alephtech.ai/process-industries) (company, near): Turns plant drawings into a physics-based model, adjusts it to live plant data, retunes it when it drifts, and lets engineers run what-if analysis; it is physics first, not learned from history alone.
- [Amazon DeepFleet](https://arxiv.org/abs/2508.08574) (in house, near): Models trained on movement data from hundreds of thousands of Amazon warehouse robots that predict how the robot fleet will move, to support planning inside Amazon.
- [Learning Actionable World Models for Industrial Process Control](https://arxiv.org/abs/2503.01411) (paper, same): Uses a joint-embedding predictive design to link changes in machine settings to changes in the process, tested on plastic injection molding with very little data.
- [latentplant](https://pypi.org/pypi/latentplant/json) (open source, same): A free Python library that learns how a plant responds to a proposed series of actions and answers what-if questions with uncertainty; its notes warn that on real plant logs it supports only claims about the direction of an effect.

## Turned out not to match
- Applied Computing's Indorama page: it is real, but it shows quality predictions on held-out data and engineers checking answers section by section, not a what-if preview. The unit is not yet live and the $4M+ benefit is a projection. The simulation claim comes only from the company's home page.
- Amazon DeepFleet: marked 'near', but it predicts how robots will move and is not a tool for testing a proposed schedule or setting. It is 'loose'.
- One Robot (mentioned in the text): its Y Combinator page confirms it serves robot makers training and testing policies, not plant operators, as the first answer already said.

## World model companies whose pages mention it
- [Physical Superintelligence](https://psi.inc/vision/) (announced only): It says it builds detailed models of live data centres on which its virtual physicists test changes, but it names no customer or finished product and does not say the models are learned from the site's own records rather than built from physics simulations.
- [Moxin Technology (魔芯科技)](https://news.pedaily.cn/202609/569240.shtml) (announced only): The article says phone or camera footage of a plant can be turned into a 3D space to rehearse equipment installation and line changes and screen for risks; it is described as early use, and it works from footage, not from the plant's operating records.
- [Aleph Digital Technologies](https://www.alephtech.ai/process-industries) (sells it): It turns plant drawings, equipment specs and live plant records into a calibrated plant model that engineers use for what-if analysis and optimisation before changing anything; the model is physics-based and tuned to the plant, not learned purely from its records.
- [Quantivly](https://quantivly.com) (sells it): Its Simulate feature lets managers test new slot templates, staffing or opening hours on their own department's data before making the change; this is the same job as the idea but for a hospital imaging department, not a plant or warehouse, and no page opened explains how the forward prediction works.

## LLM companies it came from
Maingen, Invertix, Dawn Industries, Neuron Industries, Nexxa.ai, Conduct, Noetive, Sotant
