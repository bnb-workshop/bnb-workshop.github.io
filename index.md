---
title:
---
{% assign w = site.data.workshop %}

The workshop on **{{ w.name }} ({{ w.acronym }}): {{ w.subtitle }}** will be held on **{{ w.dates.workshop }}** {{ w.dates.workshop_note }}, co-located with [ICLR 2027](https://iclr.cc/Conferences/2027), in San Francisco. Our [call for papers]({{ '/call-for-papers/' | relative_url }}) is out, with submissions due on **{{ w.dates.submission }}** (11:59pm AoE).


## About the workshop {#about}

As frontier models begin to act autonomously in real-world tasks, preventing catastrophic failures has become a priority in both the AI and governance communities{% include cite.html refs="bengio2026 ziosi2026 bengio2025 aisi2024" %}. The Hugging Face hacking incident{% include cite.html refs="greenblatt2026" %}, along with other reports of model-induced breaches{% include cite.html refs="bogdan2026 australia2026 natmachintell2026" %}, has exposed limitations in our ability to monitor, control, and prevent unwanted behaviours. Crucially, these failures occurred even when the foundation models underlying these agents exposed part of their reasoning as thinking traces, an oversight channel whose reliability has decreased in recent models{% include cite.html refs="openai2026" %} and may disappear if current trends toward latent reasoning continue{% include cite.html refs="hao2024 chen2025 xu2025" %}. These events, and the general direction frontier model design is moving towards, raise the question of how far AI safety and monitoring can be built into the model's design, rather than be bolted on top of a model whose internal reasoning remains opaque. This workshop therefore intends to provide a space for researchers to discuss which design principles model designers should embrace to obtain guarantees on model behaviour and our ability to control it.

Specifically, we hope to bring about a discussion on what forms of **structural priors** (design choices on a model's architecture, data, or training objective) are necessary for verifiably safe, aligned, and interpretable models. We believe that approaching these questions through structural priors can draw on a wealth of literature showing that capabilities emerge when we design for them: models can reason better when we train them to reason{% include cite.html refs="zelikman2022 openai2024 lightman2024" %}, can become more interpretable when their latent spaces are constrained{% include cite.html refs="alvarezmelis2018 rudin2019 koh2020 espinosa2022 guidelabs2026" %}, and can guarantee safety or validity properties through design constraints{% include cite.html refs="alshiekh2018 cheng2019 scholak2021" %}. Hence, we ask when encouraging a desired behaviour via **soft priors**{% include cite.html refs="wilson2025" %} (e.g., an optimisation objective) is sufficient, and when a property must instead be enforced by construction via **hard priors**.

This workshop's objectives are therefore to shine some light on:

1. Whether hard priors yield stronger guarantees against catastrophic failure and, if so, at what cost;
2. When soft priors are sufficient in practice;
3. What kinds of priors make model behaviour compliant with security protocols, aligned with human values, auditable, and monitorable at scale; and
4. How one can introduce structural priors into powerful large pre-trained models.

Together, these research directions aim to better understand whether structural guarantees are actually necessary, where they are even possible, and what mechanisms one may use to introduce them into a frontier model.

<h2 class="dates-subtitle" id="key-dates">Key dates</h2>

{% include dates.html %}

## Contact

For any questions, please contact us at [{{ w.contact.email }}](mailto:{{ w.contact.email }}).
