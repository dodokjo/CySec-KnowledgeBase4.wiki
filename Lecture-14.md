<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lecture 14: The Many Faces of AI in the Phishing-Website Landscape (Guest Lecture)</h1>
<h2>Lecture Notes</h2>
<p>Guest lecture by <strong>Dr. Giovanni Apruzzese</strong> (Associate Professor at Reykjavik University; research on cybersecurity, machine learning, intrusion detection, phishing and the human factor). The talk is based on his own peer-reviewed papers. All of them are public on <a href="https://www.giovanniapruzzese.com/publications/">giovanniapruzzese.com</a>.</p>
<p>The stated outline was ML for phishing website detection, evading it trivially, evading it with ML, and the human viewpoint. The "outline (truth)" was:</p>
<ul>
<li>Show how to break ML-based systems</li>
<li>Show how operational ML-based systems fail</li>
<li>Show how "easy" it is to cause harm by exploiting ML methods</li>
<li>Show the human factor in ML &amp; cybersecurity</li>
</ul>
<p>Main takeaways:</p>
<ol>
<li><strong>ML-based phishing detectors</strong> come in many forms. They are far from perfect, but they are the best we have, so there is lots of room for improvement.</li>
<li><strong>Real attackers favour cheap tactics</strong>, and those are often effective. (It's hard to convince paper reviewers that "cheap tactics" are interesting.)</li>
<li>You can use <strong>sophisticated ML to bypass state-of-the-art detectors</strong>, but always consider how expensive the attack is.</li>
<li><strong>Humans are the ultimate target.</strong> Attackers want to phish people, not just evade systems.</li>
</ol>
<p>Links to the rest of the course: this is adversarial ML ([[Lecture 09]]) applied to a web security problem ([[Lecture 08]]), and the attacks are described with an explicit threat model ([[Lecture 12]]).</p>
<h2>Phishing Website Detection (PWD)</h2>
<h3>Current landscape</h3>
<ul>
<li>Phishing attacks keep increasing.</li>
<li>Most detection methods still rely on <strong>blocklists of malicious URLs</strong>, e.g. <a href="https://www.phishtank.org/">PhishTank</a>, an up-to-date list of phishing URLs.</li>
<li>Question from the lecture: <em>how do you think such blocklists are kept up to date?</em></li>
<li>Countermeasures can be <strong>data-driven</strong>, including ML. ML-based phishing website detectors (ML-PWD) are very effective, and popular products and browsers (e.g. Google Chrome) use them.</li>
</ul>
<h3>What can a detector analyse?</h3>

Element | Example signal
-- | --
URL | Long URLs are more likely to be suspicious
HTML | Phishing pages have many elements hosted under a different domain
Reputation | A domain that has been active for a long time, or is indexed by Google, is likely benign
Visual representation | Does the page look like a known brand? (reference-based detectors)


<p><strong>Method:</strong> <em>Generative Adversarial Perturbations</em> (GAP) automatically learn to craft adversarial logos.</p>
<p><strong>Results:</strong></p>
<ol>
<li>When attacker and defender use the <strong>same model</strong> (white-box), the attack is <strong>~100% effective</strong>.</li>
<li>A <strong>ViT</strong> (Vision Transformer) discriminator was the most robust, <em>if the attacker is "blind"</em> to which model is used.</li>
</ol>
<p>But this only attacked the logo discriminator, not the whole detection system...</p>
<h3>LogoMorph (USENIX Security '24)</h3>
<ul>
<li>A stronger attack against the <strong>end-to-end</strong> visual phishing detection system.</li>
<li>Uses <strong>diffusion models</strong> to create an adversarial logo that is minimally altered and <strong>keeps its meaning</strong>. For text logos it can also <strong>change the font</strong>.</li>
<li>For most brands tested, putting the adversarial logo on the page made the <strong>whole system believe the page was benign</strong>.</li>
<li><strong>Transferability:</strong> it also worked against <strong>Phishpedia</strong>, a detector with different logic.</li>
</ul>
<p>Takeaway: <strong>these systems can be evaded.</strong></p>
<h2>What About Humans?</h2>
<h3>The research gap</h3>
<ul>
<li><strong>Technical (adversarial ML) papers:</strong> propose an attack, build their own ML model on a benchmark dataset, show that the attack "breaks" it. But in phishing, <strong>humans see the adversarial example too</strong>. Are they fooled?</li>
<li><strong>User studies on phishing:</strong> collect phishing samples, ask users to spot them, draw conclusions. But maybe <strong>the detector would have blocked those samples anyway</strong>.</li>
<li><strong>What should be done:</strong> combine technical work with user studies.</li>
</ul>
<h3>Does LogoMorph fool humans? (USENIX Security '24)</h3>
<ul>
<li>They took the adversarial <strong>webpages</strong> (not just logos) that had bypassed PhishIntention.</li>
<li>User study (<strong>N = 150</strong>): half the pages were benign, and participants were asked which were phishing (note: this involves <strong>priming</strong>). First with normal logos, then with LogoMorph logos.</li>
<li>Users seemed to recognise adversarial pages <em>slightly</em> better, <strong>but</strong> only <strong>23%</strong> of participants who correctly flagged a page as phishing mentioned the "logo", which was the only thing that had been changed. Their reasons had nothing to do with the logo.</li>
<li>The paper reports that users' detection rate for the adversarial pages was <strong>0.59</strong>, barely better than a coin toss.</li>
</ul>
<h3>Delayed rendering (EuroS&amp;P 2026, "I can't recognize (yet)")</h3>
<p>Visual phishing detectors work well <strong>as long as the screenshot of the page is captured "well"</strong>. In a literature review, few papers even state <em>when</em> the screenshot is taken (the ones that do say about 2 s).</p>
<p><strong>Attack:</strong> make the page render slowly so the detector's screenshot misses the brand:</p>
<ul>
<li><strong>Curtain effect:</strong> the logo appears from top to bottom (0%, 25%, 50%, 75%, 100% visible)</li>
<li><strong>Pixelation:</strong> the logo goes from blurry (5×5 px blocks) to sharp</li>
</ul>
<p><strong>Results:</strong></p>
<ul>
<li>Simple, low-cost delayed rendering (pixelation, curtain, or both) <strong>bypasses state-of-the-art visual phishing detectors</strong> (PhishIntention, Phishpedia, PhishLLM, VisualPhishNet).</li>
<li><strong>About 70%</strong> of the adversarial pages were <strong>trusted</strong> by participants.</li>
<li>Participants (<strong>n = 247</strong>) started to <strong>notice</strong> the delay at around <strong>4 seconds</strong>.</li>
</ul>
<h2>Definitions</h2>

[View full terms in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-14---phishing)

Short versions:
<h3>ML-PWD:</h3>
<ul>
<li>Machine learning-based phishing website detector.</li>
</ul>
<h3>Reference-based detector:</h3>
<ul>
<li>Compares a page's appearance (often its logo) with known brands, then checks whether the domain matches.</li>
</ul>
<h3>Evasion attack:</h3>
<ul>
<li>Modifying an input at deployment time so the model outputs what the attacker wants.</li>
</ul>
<h3>Adversarial example / perturbation:</h3>
<ul>
<li>An input changed just enough to flip a model's prediction.</li>
</ul>
<h3>Transferability:</h3>
<ul>
<li>An attack built against one model also works against another.</li>
</ul>
<h3>White-box / black-box:</h3>
<ul>
<li>Whether the attacker knows the target model (white) or can only observe its outputs (black).</li>
</ul>
<h3>Two-step phishing:</h3>
<ul>
<li>A phishing page must beat the detector <em>and</em> the human.</li>
</ul>
<h3>TPR / FPR:</h3>
<ul>
<li>True positive rate (phishing pages correctly caught) and false positive rate (benign pages wrongly flagged).</li>
</ul>
<h2>Tools &amp; Commands</h2>
<h3>SpacePhish demo:</h3>
<p><code>https://spacephish.github.io</code></p>
<ul>
<li>Purpose: interactive demo of evading a competition-grade ML phishing detector</li>
<li>Notebook: <code>https://nbviewer.org/github/hihey54/acsac22_spacephish/blob/main/mlsec_folder/mlsec_artifact-manipulate.ipynb</code></li>
</ul>
<h3>PhishTank:</h3>
<p><code>https://www.phishtank.org</code></p>
<ul>
<li>Purpose: an up-to-date list of phishing URLs (the kind of blocklist most detection relies on)</li>
</ul>
<h3>UCI Phishing Websites dataset:</h3>
<p><code>https://archive.ics.uci.edu/dataset/327/phishing+websites</code></p>
<ul>
<li>Purpose: the classic feature set (Mohammad et al., 2012) for feature-based detection</li>
</ul>
<h2>Additional research</h2>
<ul>
<li><strong>How do you think blocklists like PhishTank are kept up to date?</strong> (Lecture 14)</li>
<li>If detectors are tuned to <strong>minimise false positives</strong>, what does that mean for an attacker? (Hint: what happens to a page that matches no brand?) Compare with <em>fail-safe defaults</em> in [[Lecture 11]]: here the system effectively fails <em>open</em>.</li>
<li>Why do <strong>real attackers prefer cheap tactics</strong> over gradient-based adversarial ML? See "Real Attackers Don't Compute Gradients" below.</li>
</ul>
<h2>Online Resources</h2>
<p>Papers the lecture was based on:</p>
<ul>
<li>Apruzzese, Conti, Yuan. <em>SpacePhish: The Evasion-space of Adversarial Attacks against Phishing Website Detectors using Machine Learning.</em> ACSAC 2022. <a href="https://doi.org/10.1145/3564625.3567980">DOI</a></li>
<li>Apruzzese et al. <em>"Real Attackers Don't Compute Gradients": Bridging the Gap Between Adversarial ML Research and Practice.</em> IEEE SaTML 2023. <a href="https://arxiv.org/abs/2212.14315">arXiv</a></li>
<li>Hao, Diwan, Yuan, Apruzzese, Conti, Wang. <em>It Doesn't Look Like Anything to Me: Using Diffusion Model to Subvert Visual Phishing Detectors</em> (LogoMorph). USENIX Security 2024. <a href="https://www.usenix.org/conference/usenixsecurity24/presentation/hao-qingying">USENIX</a></li>
<li>Lee et al. <em>Attacking Logo-based Phishing Website Detectors with Adversarial Perturbations.</em> ESORICS 2023.</li>
<li>Yuan, Rado, Apruzzese, Conti, Mancini. <em>I can't recognize (yet): Delayed Rendering to Defeat Visual Phishing Detectors.</em> IEEE EuroS&amp;P 2026.</li>
</ul>
<p>Background:</p>
<ul>
<li>Oest et al. <em>Sunrise to Sunset: Analyzing the End-to-end Life Cycle and Effectiveness of Phishing Attacks at Scale.</em> USENIX Security 2020. <a href="https://www.usenix.org/conference/usenixsecurity20/presentation/oest-sunrise">USENIX</a></li>
<li>Lin et al. <em>Phishpedia.</em> USENIX Security 2021. <a href="https://www.usenix.org/conference/usenixsecurity21/presentation/lin">USENIX</a></li>
<li>Liu et al. <em>PhishIntention (Inferring Phishing Intention via Webpage Appearance and Dynamics).</em> USENIX Security 2022. <a href="https://www.usenix.org/conference/usenixsecurity22/presentation/liu-ruofan">USENIX</a></li>
<li>NIST AI 100-2 E2025, <em>Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations.</em> <a href="https://doi.org/10.6028/NIST.AI.100-2e2025">DOI</a>: official definitions of evasion attacks, white/black-box and transferability</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Lecture 14: The Many Faces of AI in the Phishing-Website Landscape (Guest Lecture)

## Lecture Notes

Guest lecture by **Dr. Giovanni Apruzzese** (Associate Professor at Reykjavik University; research on cybersecurity, machine learning, intrusion detection, phishing and the human factor). The talk is based on his own peer-reviewed papers. All of them are public on [[giovanniapruzzese.com](https://www.giovanniapruzzese.com/publications/)](https://www.giovanniapruzzese.com/publications/).

The stated outline was ML for phishing website detection, evading it trivially, evading it with ML, and the human viewpoint. The "outline (truth)" was:

- Show how to break ML-based systems
- Show how operational ML-based systems fail
- Show how "easy" it is to cause harm by exploiting ML methods
- Show the human factor in ML & cybersecurity

Main takeaways:

1. **ML-based phishing detectors** come in many forms. They are far from perfect, but they are the best we have, so there is lots of room for improvement.
2. **Real attackers favour cheap tactics**, and those are often effective. (It's hard to convince paper reviewers that "cheap tactics" are interesting.)
3. You can use **sophisticated ML to bypass state-of-the-art detectors**, but always consider how expensive the attack is.
4. **Humans are the ultimate target.** Attackers want to phish people, not just evade systems.

Links to the rest of the course: this is adversarial ML ([[Lecture 09]]) applied to a web security problem ([[Lecture 08]]), and the attacks are described with an explicit threat model ([[Lecture 12]]).

## Phishing Website Detection (PWD)

### Current landscape

- Phishing attacks keep increasing.
- Most detection methods still rely on **blocklists of malicious URLs**, e.g. [[PhishTank](https://www.phishtank.org/)](https://www.phishtank.org/), an up-to-date list of phishing URLs.
- Question from the lecture: *how do you think such blocklists are kept up to date?*
- Countermeasures can be **data-driven**, including ML. ML-based phishing website detectors (ML-PWD) are very effective, and popular products and browsers (e.g. Google Chrome) use them.

### What can a detector analyse?

| Element | Example signal |
|---|---|
| URL | Long URLs are more likely to be suspicious |
| HTML | Phishing pages have many elements hosted under a different domain |
| Reputation | A domain that has been active for a long time, or is indexed by Google, is likely benign |
| Visual representation | Does the page look like a known brand? (reference-based detectors) |

To use ML, the webpage is **preprocessed** and turned into a **feature representation** that the trained model analyses.

### Feature-based detectors

Feature sets go back to Mohammad et al. (2012) ([[UCI Phishing Websites dataset](https://archive.ics.uci.edu/dataset/327/phishing+websites)](https://archive.ics.uci.edu/dataset/327/phishing+websites)). They still work well: in Apruzzese's re-implementation, 13 different classifiers tested on webpages collected in 2019 all scored very high (F1 between 0.955 and 0.999, FPR at most 0.013).

Results from SpacePhish (ACSAC'22) for random forest (RF), logistic regression (LR) and a convolutional network (CN), on URL features (F^u), HTML features (F^r) and both combined (F^c):

| Model | Features | TPR (Zenodo) | FPR (Zenodo) | TPR (δphish) | FPR (δphish) |
|---|---|---|---|---|---|
| RF | combined | 0.98 | 0.007 | 0.97 | 0.001 |
| CN | combined | 0.97 | 0.018 | 0.93 | 0.005 |
| LR | combined | 0.96 | 0.025 | 0.81 | 0.013 |

Takeaway: combining URL and HTML features works best. **Limitation:** extremely high resource consumption.

### Reference-based (visual similarity) detectors

Most phishing pages try to mimic well-known brands but are hosted on a different domain. Reference-based detectors exploit this:

1. Is the page **visually similar** to a protected brand (PayPal, Amazon, Google...)? If **no match** is found, the page is treated as benign or "unknown", **to avoid false positives**.
2. If there is a match, is the page **hosted on that brand's domain**?
   - Yes → genuine page
   - No → phishing (the page mimics the brand)

**Logo-based detectors** do the similarity check on the logo, using a deep-learning **logo discriminator** to make it fast:

`Webpage → Logo extraction → Logo discriminator (DL) → In protected brands? → (Yes) domain/content check → Phishing / Genuine; (No) → Unknown webpage`

**Limitations:**

- They only work for brands in the **reference list**.
- They are **tuned to minimise false positives**, so anything that doesn't confidently match becomes "unknown" (i.e. allowed through).

## Evading Phishing Website Detectors

### Phishing in a nutshell

- Phishing sites are **taken down quickly**. Once a site is on a blocklist it is useless, and **most phishing attacks end in failure** (Oest et al., "Sunrise to Sunset", USENIX Security 2020).
- Phishers know this and keep going anyway. They *have to* evade detectors, but they **can't spend a lot of resources on every new page**.
- Landing on the page is not the end of the attack: the user must still click or submit credentials.

**Phishing is a two-step process** (the "Phishing 101" diagram):

1. **Step 1, the machine:** the detection system analyses the website → phishing? → block (attack defused) or display.
2. **Step 2, the human:** the user decides "is it phishy?" → if they spot it, the attack is defused; if not, they get phished.

### Evidence from the real world

A cybersecurity company's deep-learning detector **failed to detect** pages with very crude modifications: a Google logo with a missing letter ("Goc gle", "Gma l"), an Outlook page in another language, a Rakuten logo with a bar through it, and an "Uber" logo with a different first letter.

### "Trivial" evasion of feature-based detectors (SpacePhish, ACSAC'22)

Cheap perturbations are enough:

- **Change the URL:** `https://www.63y3hfh-fj39f30-f30if0f-f392.weebly.com/` → `https://www.legitimate123.weebly.com/`
- **Change the HTML:** add "perturbation" elements that shift the features
- **Change both**

Live demo: [[spacephish.github.io](https://spacephish.github.io/)](https://spacephish.github.io).

### Adversarial logos (ESORICS'23)

The target is the logo discriminator. The idea is to create an adversarial logo that is (i) minimally altered compared with the original and (ii) misleads the discriminator.

**Threat model** (compare with [[Lecture 12]]):

| | |
|---|---|
| Knowledge | The attacker expects the phished brand to be in the protected set, and its logos to be inspected |
| Capabilities | The attacker can observe the detector's decision and can manipulate their phishing pages |
| Strategy | Lower the discriminator's confidence so the detector defaults to "unknown webpage" |

**Method:** *Generative Adversarial Perturbations* (GAP) automatically learn to craft adversarial logos.

**Results:**

1. When attacker and defender use the **same model** (white-box), the attack is **~100% effective**.
2. A **ViT** (Vision Transformer) discriminator was the most robust, *if the attacker is "blind"* to which model is used.

But this only attacked the logo discriminator, not the whole detection system...

### LogoMorph (USENIX Security '24)

- A stronger attack against the **end-to-end** visual phishing detection system.
- Uses **diffusion models** to create an adversarial logo that is minimally altered and **keeps its meaning**. For text logos it can also **change the font**.
- For most brands tested, putting the adversarial logo on the page made the **whole system believe the page was benign**.
- **Transferability:** it also worked against **Phishpedia**, a detector with different logic.

Takeaway: **these systems can be evaded.**

## What About Humans?

### The research gap

- **Technical (adversarial ML) papers:** propose an attack, build their own ML model on a benchmark dataset, show that the attack "breaks" it. But in phishing, **humans see the adversarial example too**. Are they fooled?
- **User studies on phishing:** collect phishing samples, ask users to spot them, draw conclusions. But maybe **the detector would have blocked those samples anyway**.
- **What should be done:** combine technical work with user studies.

### Does LogoMorph fool humans? (USENIX Security '24)

- They took the adversarial **webpages** (not just logos) that had bypassed PhishIntention.
- User study (**N = 150**): half the pages were benign, and participants were asked which were phishing (note: this involves **priming**). First with normal logos, then with LogoMorph logos.
- Users seemed to recognise adversarial pages *slightly* better, **but** only **23%** of participants who correctly flagged a page as phishing mentioned the "logo", which was the only thing that had been changed. Their reasons had nothing to do with the logo.
- The paper reports that users' detection rate for the adversarial pages was **0.59**, barely better than a coin toss.

### Delayed rendering (EuroS&P 2026, "I can't recognize (yet)")

Visual phishing detectors work well **as long as the screenshot of the page is captured "well"**. In a literature review, few papers even state *when* the screenshot is taken (the ones that do say about 2 s).

**Attack:** make the page render slowly so the detector's screenshot misses the brand:

- **Curtain effect:** the logo appears from top to bottom (0%, 25%, 50%, 75%, 100% visible)
- **Pixelation:** the logo goes from blurry (5×5 px blocks) to sharp

**Results:**

- Simple, low-cost delayed rendering (pixelation, curtain, or both) **bypasses state-of-the-art visual phishing detectors** (PhishIntention, Phishpedia, PhishLLM, VisualPhishNet).
- **About 70%** of the adversarial pages were **trusted** by participants.
- Participants (**n = 247**) started to **notice** the delay at around **4 seconds**.

## Definitions

Full definitions are on the [[Terminology Glossary]] page (Lecture 14 section). Short versions:

### ML-PWD:
- Machine learning-based phishing website detector.

### Reference-based detector:
- Compares a page's appearance (often its logo) with known brands, then checks whether the domain matches.

### Evasion attack:
- Modifying an input at deployment time so the model outputs what the attacker wants.

### Adversarial example / perturbation:
- An input changed just enough to flip a model's prediction.

### Transferability:
- An attack built against one model also works against another.

### White-box / black-box:
- Whether the attacker knows the target model (white) or can only observe its outputs (black).

### Two-step phishing:
- A phishing page must beat the detector *and* the human.

### TPR / FPR:
- True positive rate (phishing pages correctly caught) and false positive rate (benign pages wrongly flagged).

## Tools & Commands

### SpacePhish demo:
`https://spacephish.github.io`
- Purpose: interactive demo of evading a competition-grade ML phishing detector
- Notebook: `https://nbviewer.org/github/hihey54/acsac22_spacephish/blob/main/mlsec_folder/mlsec_artifact-manipulate.ipynb`

### PhishTank:
`https://www.phishtank.org`
- Purpose: an up-to-date list of phishing URLs (the kind of blocklist most detection relies on)

### UCI Phishing Websites dataset:
`https://archive.ics.uci.edu/dataset/327/phishing+websites`
- Purpose: the classic feature set (Mohammad et al., 2012) for feature-based detection

## Additional Research

### 1. How are blocklists like PhishTank kept up to date?

- Users and security researchers report suspected phishing URLs.
- Reports are reviewed and verified.
- Confirmed phishing URLs are added to the blocklist.
- The database is regularly updated.

Limitation: newly created phishing websites may not have been reported yet.

### 2. What is the security trade-off when detectors minimise false positives?

Reducing false positives prevents legitimate websites from being incorrectly blocked. However, it may increase false negatives, meaning some malicious websites remain undetected.

This relates to the fail-safe defaults principle in [Lecture 11](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-11).

Defence: combine multiple detection methods rather than relying on a single classifier.

### 3. Why do real attackers prefer cheap tactics over gradient-based adversarial ML?

Phishing websites are often short-lived, and many phishing attacks fail. Sophisticated adversarial ML requires additional time, computational resources and expertise.

Security research should therefore consider realistic threats, attack costs and human behaviour, rather than only sophisticated theoretical attacks.

### Sources

- Lecture 14 – The Many Faces of AI in the Phishing-Website Landscape.
- [PhishTank](https://www.phishtank.org/)
- [Real Attackers Don't Compute Gradients](https://arxiv.org/abs/2212.14315)
- [Lecture 11 – Defence](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-11)
