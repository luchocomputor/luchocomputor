<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Louis Almairac, MVA (ENS Paris-Saclay), École des Ponts" src="assets/banner-light.svg">
</picture>
</p>

<p>
<a href="https://github.com/luchocomputor/cv/blob/main/cv.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/cv-dark.svg"><img height="30" alt="CV" src="assets/buttons/cv-light.svg"></picture></a>&nbsp;
<a href="https://www.linkedin.com/in/louis-almairac"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/linkedin-dark.svg"><img height="30" alt="LinkedIn" src="assets/buttons/linkedin-light.svg"></picture></a>&nbsp;
<a href="mailto:louis.almairac@enpc.fr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/email-address-dark.svg"><img height="30" alt="louis.almairac@enpc.fr" src="assets/buttons/email-address-light.svg"></picture></a>
</p>

Final-year student at École Nationale des Ponts et Chaussées, currently in the **MVA master at ENS Paris-Saclay**.<br>
Most of my research so far is on EEG: a research internship at UQAM in Montréal, the Neural Interfaces 2026 challenge (Meta FAIR, Alljoined) and sleep recordings at École des Ponts.<br>
This year I work on video and image foundation models, and on reinforcement learning for a video game.

**Looking for a 6-month research internship from April 2027.**

<br>

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/labels/main-projects-dark.svg"><img height="18" alt="Main projects" src="assets/labels/main-projects-light.svg"></picture></p>

<h4>Can EEG tell when a player is in the zone?&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="assets/tags/uqam-dark.svg"><img height="20" align="top" alt="" src="assets/tags/uqam-light.svg"></picture><br><sub>Research internship · UQAM, Montréal · March–July 2026 · paper submitted to IEEE ISCAS 2027</sub></h4>

Flow, the state of being fully absorbed in what you do, has no ground truth. At Ubisoft La Forge, 26 experienced players wore a 16-channel EEG headset during about four hours of *Apex Legends*, while small targets appeared at the edge of the screen every 20 to 30 seconds. A long run of missed targets marks a player absorbed in the game, and rest in the lobby between matches is the contrast.

I built the pipeline from the raw recordings to cross-subject evaluation: multivariate EMD, Wigner-Ville band energies and Riemannian geometry on covariance matrices. It decodes play vs. rest on players never seen in training with F1 = 0.76, on par with an end-to-end EEG-Conformer. Control analyses (eye tracking, within-subject permutations, self-supervised probes) then show that the model reads a broad arousal shift between play and rest rather than flow itself, and the paper says so.

<p>
<a href="https://github.com/luchocomputor/flow-state-uqam"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/code-dark.svg"><img height="30" alt="Code" src="assets/buttons/code-light.svg"></picture></a>&nbsp;
<a href="https://github.com/luchocomputor/flow-state-uqam/actions/workflows/tests.yml"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/tests-dark.svg"><img height="30" alt="Tests" src="assets/buttons/tests-light.svg"></picture></a>
</p>

<h4>Video vs. image foundation models&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="assets/tags/video-dark.svg"><img height="20" align="top" alt="" src="assets/tags/video-light.svg"></picture><br><sub>MVA project (object recognition and computer vision) · supervised by A. Marouani (Meta FAIR) · ongoing</sub></h4>

Do video models understand time, or do they mostly recognise what is in each frame? We compare V-JEPA 2.1, trained on video, with DINOv3, trained on still images, on Something-Something V2, a dataset of short actions whose meaning depends on the order of the frames. Light temporal heads trained on frozen features separate what comes from the frame representations from what comes from integration over time. We also play videos backwards on 14 pairs of classes that are each other's reverse in time, to see which model actually notices.

<sub>No public code yet.</sub>

<h4>EEG → Image&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="assets/tags/eeg-image-dark.svg"><img height="20" align="top" alt="" src="assets/tags/eeg-image-light.svg"></picture><br><sub>Neural Interfaces 2026 challenge · Meta FAIR Brain &amp; AI, Alljoined · November 2026</sub></h4>

From the EEG recorded while a person looks at a natural image, predict the DINOv2 embedding of that image so that it can be retrieved from a gallery, on people and images never seen in training. I fine-tuned REVE, an EEG foundation model, with a contrastive loss, and combined it with small convolutional networks trained from scratch. The official validation split shared its subjects with training and pointed in the wrong direction, so I first rebuilt a local copy of the hidden evaluation; most of the gains came after that.

<p>
<a href="https://github.com/luchocomputor/eeg-to-image-ni26"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/code-dark.svg"><img height="30" alt="Code" src="assets/buttons/code-light.svg"></picture></a>&nbsp;
<a href="https://neural-interfaces26.github.io/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/challenge-dark.svg"><img height="30" alt="Challenge" src="assets/buttons/challenge-light.svg"></picture></a>
</p>

<h4>Reinforcement learning on a video game&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="assets/tags/rl-dark.svg"><img height="20" align="top" alt="" src="assets/tags/rl-light.svg"></picture><br><sub>Personal project · ongoing</sub></h4>

Code and write-up coming soon.

<br>
<br>

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/labels/earlier-dark.svg"><img height="18" alt="Earlier" src="assets/labels/earlier-light.svg"></picture></p>

**Sleep EEG Granger causality** · École des Ponts with CNRS, 2024-25 · Time-resolved spectral Granger causality on 1,985 full-night recordings (PhysioNet 2018); first-author poster at ISINP 2025.

<p><a href="https://github.com/luchocomputor/Medical-Time-Series-Research-Project"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/code-dark.svg"><img height="26" alt="Code" src="assets/buttons/code-light.svg"></picture></a>&nbsp;
<a href="https://github.com/luchocomputor/Medical-Time-Series-Research-Project/blob/main/POSTER.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/poster-dark.svg"><img height="26" alt="Poster" src="assets/buttons/poster-light.svg"></picture></a></p>

**Caisse des Dépôts** · Machine learning intern, 2025 · LambdaMART learning-to-rank across emerging-market equity indices, with purged, embargoed time-series cross-validation.

**Martha** · Native iOS wardrobe app that suggests outfits with vision-language models (SwiftUI, Core ML).

<p><a href="https://github.com/luchocomputor/martha"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/code-dark.svg"><img height="26" alt="Code" src="assets/buttons/code-light.svg"></picture></a></p>

**QRT Data Challenge 2025** · Survival prediction for leukaemia patients from clinical and molecular data, with Institut Gustave Roussy. IPCW C-index of 0.755.

**Mistral AI x Alan hackathon** · LLM-powered food-waste prevention app built in 24 hours, 4th of 20+ teams.

<p><a href="https://github.com/luchocomputor/MistralAI_Alan_HealthCareHackathon"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/code-dark.svg"><img height="26" alt="Code" src="assets/buttons/code-light.svg"></picture></a></p>

**Sopra Steria** · Data science intern, 2024 · Root-cause analysis of metro delays for an RATP line-automation project.

<br>

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/labels/activity-dark.svg"><img height="18" alt="Activity" src="assets/labels/activity-light.svg"></picture></p>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/luchocomputor/luchocomputor/output/contrib-dark.svg">
  <img alt="Contribution graph over the last year" src="https://raw.githubusercontent.com/luchocomputor/luchocomputor/output/contrib-light.svg">
</picture>
</p>
