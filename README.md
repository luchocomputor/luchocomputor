<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Louis Almairac, foundation models for brain and physiological signals" src="assets/banner-light.svg">
</picture>
</p>

<p>
<a href="https://github.com/luchocomputor/cv/blob/main/cv.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/cv-dark.svg"><img height="30" alt="CV" src="assets/buttons/cv-light.svg"></picture></a>&nbsp;
<a href="https://www.linkedin.com/in/louis-almairac"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/linkedin-dark.svg"><img height="30" alt="LinkedIn" src="assets/buttons/linkedin-light.svg"></picture></a>&nbsp;
<a href="mailto:louis.almairac@enpc.fr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/email-address-dark.svg"><img height="30" alt="louis.almairac@enpc.fr" src="assets/buttons/email-address-light.svg"></picture></a>
</p>

Final-year engineering student at École des Ponts, in the **MVA master (ENS Paris-Saclay)**. I work on foundation models for EEG and physiological signals, and on visual representations for images and video (V-JEPA, DINO).

**Looking for a 6-month research internship from April 2027.**

**Highlights** · First-author paper, IEEE ISCAS 2027 (submitted) · Meta FAIR Brain & AI EEG-to-Image challenge · Learning-to-rank at Caisse des Dépôts

<br>

## Research

**Video vs. image foundation models: order and direction** · MVA project, supervised by A. Marouani (Meta FAIR) · 2026-27, ongoing<br>
On Something-Something V2, we compare the frozen video encoder V-JEPA 2.1 and the image encoder DINOv3, to separate what comes from frame representations and what comes from temporal integration: temporal heads on frozen features, and time-reversal tests on 14 reverse class pairs.<br>
`V-JEPA 2.1` `DINOv3` `video understanding` `PyTorch`

**EEG-to-Image challenge** · Meta FAIR Brain & AI, Alljoined, Yneuro · 2026<br>
Which image is a person looking at, from one second of EEG, on people the model has never seen? I fine-tuned REVE, an EEG foundation model, to predict DINOv2 image embeddings with a contrastive loss, and ran the experiments through an agent-assisted loop with held-out-subject evaluation.<br>
`EEG foundation models` `DINOv2` `contrastive learning` `PyTorch` · [Code](https://github.com/luchocomputor/eeg-to-image-ni26) · [Challenge](https://neural-interfaces26.github.io/)

**Can EEG tell when a player is in the zone?** · UQAM, Montréal · 2026<br>
EEG of 26 *Apex Legends* players recorded at Ubisoft La Forge. Play vs. rest decodes across subjects (F1 = 0.76, leave-one-subject-out); control analyses showed the model reads an arousal shift, not flow itself. First-author paper submitted to IEEE ISCAS 2027.<br>
`EEG-Conformer` `Riemannian geometry` `multivariate EMD` `self-supervised probes` · [Code](https://github.com/luchocomputor/flow-state-uqam)

**How do brain regions drive each other during sleep?** · École des Ponts, with CNRS · 2024-25<br>
Time-resolved spectral Granger causality between EEG channels, on 1,985 full-night recordings (PhysioNet 2018). First-author poster at ISINP 2025.<br>
`Granger causality` `VAR models` `wavelets` · [Repo](https://github.com/luchocomputor/Medical-Time-Series-Research-Project) · [Poster](https://github.com/luchocomputor/Medical-Time-Series-Research-Project/blob/main/POSTER.pdf)

<br>

## Experience

**Caisse des Dépôts** · Machine learning intern, Paris · 2025<br>
Learning-to-rank (LambdaMART) across emerging-market equity indices, with purged, embargoed time-series cross-validation against look-ahead bias.

**Sopra Steria** · Data science intern, Paris · 2024<br>
Root-cause analysis of metro delays for an RATP line-automation project.

<br>

## Projects

**Martha** · Native iOS wardrobe app that suggests outfits with vision-language models (SwiftUI, Core ML). [Repo](https://github.com/luchocomputor/martha)

**QRT Data Challenge 2025** · Survival prediction for leukaemia patients from clinical and molecular data, with Institut Gustave Roussy. IPCW C-index of 0.755.

**Mistral AI x Alan hackathon** · LLM-powered food-waste prevention app built in 24 hours, 4th of 20+ teams. [Repo](https://github.com/luchocomputor/MistralAI_Alan_HealthCareHackathon)

<br>

## Activity

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/luchocomputor/luchocomputor/output/contrib-dark.svg">
  <img alt="Contribution graph over the last year" src="https://raw.githubusercontent.com/luchocomputor/luchocomputor/output/contrib-light.svg">
</picture>
</p>
