# Ovidiu Boticiu

**Independent researcher running small, controlled experiments on AI systems: language models, agents, memory, and evaluation.**

I build small, auditable research artifacts around a practical question: **how can we tell whether an AI system — a language model, a prompting technique, or an agent — actually works the way it appears to, or the way it is claimed to?**

As an independent researcher with limited compute, I use AI tools as a force multiplier while relying on reproducible experiments, adversarial review, deterministic checks, and explicit scope limits to control error.

My work focuses on controlled experiments, explicit stopping rules, preserved negative results, reproducibility, and careful separation between observed behavior and stronger mechanistic claims.

My newer projects are written in **Romanian**, with English summaries; in those projects the Romanian text is the reference version. *A short Romanian version of this page is at the end.*

## Selected public research

### [Does a command-style "syntax" in a prompt work?](https://github.com/ovidiuboticiu/test-sintaxa-prompt) *(in Romanian)*
**Status:** Completed · release v1.0.1 · final report (PDF)  
A preregistered experiment testing whether a command-style line such as `//Dev_Lab_Op_Mode --creative` changes model behavior better than a plain instruction. Four conditions (none, the syntax, the same intent in plain words, a placebo syntax), five small local models from different families, 800 blindly scored answers. **The claim was not supported:** the line did not differ detectably from the placebo, and the plain instruction did better.

### [IEAB — Independent Evidence Aggregation Boundary](https://github.com/ovidiuboticiu/ieab-behavioral-study-2026) *(in Romanian)*
**Status:** Closed · final technical report (not peer-reviewed)  
A descriptive study of how local language models choose between independent and copied sources. Five local model configurations, 360 valid choices each, on a fixed grid of fictional items. Sensitivity to explicit copy cues and adherence to reliability thresholds turned out to be uneven across models; the conclusions are descriptive, not causal.

### [Intra-Agent Evidence Recycling (IAER)](https://github.com/ovidiuboticiu/intra-agent-evidence-recycling)
**Status:** Paused  
Tests whether repeated derivative memory from a single source can gain excess behavioral weight in an LLM agent-style system. The main reported effect is deliberately narrow and configuration-specific; later cross-family qualification did not establish generalization.

### [Verification-Status Overclaiming (VSO)](https://github.com/ovidiuboticiu/verification-status-overclaiming-public)
**Status:** Closed experimental sequence  
A reproducible experiment on a specific agent failure: declaring that available evidence is sufficient when a frozen experimental oracle says it is insufficient.

### [MEES — Minimal Epistemic Ecology Search](https://github.com/ovidiuboticiu/mees-minimal-condition-search)
**Status:** Completed / archival research release  
Searches for minimal sufficient conditions, functional substitutions, and behavioral boundaries in artificial ecologies under a bounded query budget. Failed stages and scope limitations are retained alongside successful results.

### [Order-Necessity Gate](https://github.com/ovidiuboticiu/order-necessity-gate)
**Status:** Public methodological release  
A structural test for whether adaptive information-seeking truly requires ordered interaction history, or whether a compressed count-based representation can match the unrestricted optimum.

## Educational resources

### [AI Agents Lexicon — Lexiconul agenților AI](https://ovidiuboticiu.github.io/lexicon-ai/) *(English–Romanian)*
**Status:** Second edition, online and offline  
A bilingual AI dictionary: 409 terms from AI basics to building and testing agents, each with the English term, the Romanian equivalent, a definition and a practical explanation, plus 21 real-life scenarios and 5 learning paths. Works offline as a single HTML file. Texts under CC BY-NC 4.0. [Repository](https://github.com/ovidiuboticiu/lexicon-ai) · [first edition (archive)](https://github.com/ovidiuboticiu/lexiconul-agentilor-ai)

## Research principles

- Separate **behavioral observations**, **provenance judgments**, and **mechanistic interpretations**.
- Freeze decision rules before confirmatory runs when the design permits it.
- Keep failed, aborted, and negative-result stages instead of silently removing them.
- Use adversarial review, recomputation, and explicit scope limits.
- Withdraw or narrow claims when later evidence no longer supports them.
- Treat reproducibility and auditability as part of the result, not as an afterthought.

## Scope

These repositories are primarily **experimental research artifacts**, not production-ready agent frameworks. Their conclusions apply to the tested protocols, models, and environments unless broader generalization is independently demonstrated.

My current interests include testing popular claims about prompts and models, agent reliability, verification, memory, experimental harnesses, failure localization, local models and agents on ordinary hardware, and architectures that reduce error propagation in tool-using AI systems.

## AI assistance

Independent research, assisted by AI: the question, design, decisions, runs and interpretation belong to the author. Working without a research team, I use AI tools in the role that collaborators would otherwise fill: methodological discussion, protocol design, coding and code review, analysis checks, adversarial critique, and documentation.

AI outputs were not treated as an automatic source of authority. I reviewed, questioned, and worked through the generated analyses and proposals before making the corresponding research decisions.

**I remain responsible for the research decisions:** selecting the questions to investigate, approving experimental designs, authorizing and executing runs, interpreting the evidence, deciding when a project should stop, and deciding what is published.

Where AI assistance materially affected a project, the repository contains more detailed disclosure and provenance documentation.

---

## Pe scurt, în română

Sunt cercetător independent și fac experimente mici, controlate, cu sisteme AI: modele lingvistice, agenți, memorie și evaluare. Întrebarea care leagă proiectele mele este **cum putem ști dacă un sistem AI – un model lingvistic, o tehnică de prompt sau un agent – funcționează cu adevărat așa cum pare sau cum se afirmă**.

Lucrez cu putere de calcul limitată, de obicei cu modele locale pe un laptop obișnuit. Folosesc instrumente AI ca ajutor, dar mă bazez pe experimente reproductibile, reguli de decizie fixate dinainte, verificări automate și limite declarate explicit. Păstrez și rezultatele negative, nu doar pe cele favorabile.

**Proiecte publice**
- **[Test: are efect o „sintaxă” de tip comandă într-un prompt?](https://github.com/ovidiuboticiu/test-sintaxa-prompt)** – experiment preînregistrat, încheiat. Afirmația testată nu a fost susținută: o instrucțiune obișnuită, în cuvinte, a dat rezultate mai bune.
- **[IEAB](https://github.com/ovidiuboticiu/ieab-behavioral-study-2026)** – studiu descriptiv, încheiat, despre cum aleg modelele locale între surse independente și surse copiate.
- **[IAER](https://github.com/ovidiuboticiu/intra-agent-evidence-recycling)** *(în engleză, în pauză)* – verifică dacă o informație repetată, care provine dintr-o singură sursă, capătă o greutate prea mare în deciziile unui agent. Efectul găsit este îngust, specific configurației testate, și nu s-a confirmat pe alte familii de modele.
- **[VSO](https://github.com/ovidiuboticiu/verification-status-overclaiming-public)** *(în engleză, încheiat)* – experiment reproductibil despre o eroare anume a agenților: declară că dovezile disponibile sunt suficiente, deși un oracol fixat dinainte arată că nu sunt.
- **[MEES](https://github.com/ovidiuboticiu/mees-minimal-condition-search)** *(în engleză, încheiat)* – caută condițiile minime suficiente și limitele de comportament în ecologii artificiale, cu un număr limitat de încercări. Etapele eșuate sunt păstrate alături de cele reușite.
- **[Order-Necessity Gate](https://github.com/ovidiuboticiu/order-necessity-gate)** *(în engleză, publicat ca metodă)* – test structural: căutarea adaptivă de informație are nevoie de istoricul ordonat al interacțiunilor sau ajunge o reprezentare comprimată, bazată pe numărători?

**Resurse educaționale**
- **[Lexiconul agenților AI](https://ovidiuboticiu.github.io/lexicon-ai/)** – dicționar AI explicat în română (EN–RO), ediția a doua: 409 termeni, 21 de scenarii și 5 trasee de învățare; funcționează și fără internet.

**Asistența AI.** Cercetare independentă, asistată de AI: întrebarea, designul, deciziile, rularea și interpretarea aparțin autorului. Lucrez fără o echipă de cercetare, iar instrumentele AI țin locul pe care l-ar avea colaboratorii: discuții de metodă, design de protocol, cod, verificări, critică și documentare. Deciziile de cercetare îmi aparțin: ce întrebări studiez, ce design aprob, ce rulez, cum interpretez rezultatele, când opresc un proiect și ce public.
