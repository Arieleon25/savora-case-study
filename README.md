# Savora — Architecture & Process Writeup

> AI-powered cooking iOS app built solo from data prep through App Store distribution. GPT-4o fine-tuned on 37,000+ curated culinary examples, React Native client, Next.js backend.

**Live on iOS App Store:** [Savora: Cook From Your Pantry](https://apps.apple.com/us/app/savora-cook-from-your-pantry/id6757724614)

**Built by:** [Arie Eskinazi](https://github.com/Arieleon25) (VinciVision LLC) · **Released:** February 2026

---

## What is Savora?

Savora is a personalized AI cooking assistant. Users describe what they want to cook (ingredients on hand, dietary preferences, time available, occasion), and the app generates customized recipes, step-by-step guidance, and ongoing personalization based on usage patterns.

The differentiator vs. generic LLM chatbots: Savora runs on a **custom fine-tuned GPT-4o** trained specifically for culinary reasoning, recipe structure, technique accuracy, ingredient substitution logic, and food science. It is not a wrapper around the base model — the underlying model has been adapted.

---

## At-a-Glance Stats

| | |
|---|---|
| **Built** | Solo, end-to-end |
| **Build time** | ~4-5 months |
| **Live on** | iOS App Store, February 2026 |
| **AI core** | GPT-4o fine-tuned on 37,000+ curated culinary examples |
| **Content library** | 10,000+ structured recipes powering retrieval and generation |
| **Mobile** | React Native (iOS) |
| **Backend** | Next.js + Supabase (Postgres) |
| **In development** | Alexa integration for voice-driven cooking |

---

## Architecture Overview

```mermaid
graph TD
    A[User] -->|opens app| B[React Native iOS App]
    B -->|API call| C[Next.js Backend API]
    C -->|query| D[(Supabase / Postgres<br/>Recipe library + user data)]
    C -->|generation request| E[OpenAI API]
    E -->|inference| F[Fine-Tuned GPT-4o]

    subgraph Training Pipeline
    G[Source corpora] --> H[Cleanup + normalization]
    H --> I[Format conversion<br/>to training format]
    I --> J[QA + filtering]
    J --> K[37K+ training examples]
    K --> L[Fine-tune runs]
    L --> M[Evaluation pipeline]
    M --> F
    end

    style F fill:#f9f,stroke:#333,stroke-width:2px
```

---

## Why Fine-Tune Instead of Just Prompting?

The starting question: does Savora actually need a fine-tune, or could prompt engineering + retrieval against a recipe database get there?

**Decision criteria:**

1. **Response structure consistency.** Base models produce inconsistent recipe formats. A fine-tune trained on a single canonical recipe structure outputs that structure reliably without elaborate prompt scaffolding.
2. **Technique and food science accuracy.** Base models hallucinate cooking technique details (e.g., wrong temperatures, wrong timing for braising vs. searing). A fine-tune on curated correct examples reduces this.
3. **Ingredient substitution logic.** Substitution requires knowing what swaps work culinarily, not just nutritionally. Fine-tune training on substitution examples teaches the model the relationships.
4. **Token efficiency.** Once the model knows the format, prompts can be shorter. Lower per-call cost and faster response.
5. **Differentiation.** A pure prompted-base-model product is replicable in a weekend. A fine-tuned model raises the bar.

The decision: fine-tune was worth the dataset assembly investment.

---

## Dataset Assembly Process (Methodology)

> Methodology is shared here. The actual dataset and source corpora are not public, since they represent the core training IP.

The 37K+ example training set was built through a multi-stage pipeline:

**Stage 1: Source corpus assembly**
Identified multiple high-quality culinary content sources spanning recipe collections, technique guides, food science writing, and chef-authored material. Sources were chosen for reliability and stylistic range.

**Stage 2: Cleanup and normalization**
Raw text from heterogeneous sources required cleanup: HTML/Markdown stripping, encoding normalization, structural extraction (separating title, ingredients, steps, notes), unit standardization, duplicate detection.

**Stage 3: Format conversion**
Each example was converted into the OpenAI fine-tuning JSON format (`{"messages": [...]}`). System prompts were standardized. User-assistant exchanges were structured to match the target inference pattern.

**Stage 4: QA and filtering**
Examples that failed basic quality checks (incomplete recipes, contradictory instructions, broken structure) were filtered out. Statistical sampling was used to spot-check quality at scale.

**Stage 5: Train / validation split**
Final dataset split into training and held-out validation sets for fine-tune evaluation.

---

## Fine-Tune Training

OpenAI's fine-tuning API was used for the actual training runs. Multiple iterations were run with adjustments to:

- Training epoch count (balancing fit vs. overfit)
- Learning rate multiplier
- Training example count (added more examples after the first run revealed weak categories)
- System prompt formulation

Each run was followed by qualitative evaluation against the held-out validation set + a curated test set of edge-case prompts (unusual ingredient combinations, dietary restrictions, time-constrained scenarios, etc.).

---

## Evaluation Pipeline

Quality evaluation is the hardest part of generative AI products. For Savora:

- **Automated metrics:** response length distributions, format compliance rate, completion vs. truncation patterns
- **Heuristic checks:** ingredient list parses correctly, steps are numbered sequentially, no contradiction between ingredients listed and instructions
- **Human evaluation:** structured rubric scoring on a fixed test set of representative prompts (technique accuracy, cultural authenticity, dietary handling, novelty vs. reliability tradeoff)
- **In-app feedback signals:** post-launch, user feedback informs ongoing prompt refinement and future fine-tune iterations

---

## Mobile App Architecture

The React Native iOS app handles:

- User onboarding (preferences, pantry baseline, dietary constraints)
- Recipe request UI (natural-language input, context refinement)
- Generation response rendering (recipe display, step-by-step guidance UI)
- Local state management (favorites, in-progress recipes, history)
- Backend API communication
- App Store distribution and updates

Choice of React Native over native Swift: speed-to-launch as a solo developer, cross-platform optionality for future Android release.

---

## Backend Architecture

Next.js backend handles:

- API routing for app requests
- Auth via Supabase
- OpenAI API integration (calls to the fine-tuned model)
- Recipe library queries
- Content delivery
- Rate limiting and cost management

Supabase (Postgres) was chosen over custom infra for solo-dev velocity: built-in auth, real-time subscriptions if needed, managed Postgres, generous free tier.

---

## Tech Stack Rationale

| Layer | Choice | Why |
|---|---|---|
| **AI model** | Fine-tuned GPT-4o | Best quality / cost / API stability tradeoff for solo dev; fine-tune support; production-ready |
| **Mobile** | React Native | Solo-dev velocity; cross-platform optionality for Android later; mature ecosystem |
| **Backend** | Next.js | API routes + serverless deploy; TypeScript across stack; team-friendly if scaling |
| **Database / Auth** | Supabase (Postgres) | Managed Postgres + auth + storage + edge functions; free tier sufficient for early users |
| **Distribution** | iOS App Store | Highest-quality user base for premium consumer app; familiar developer flow |

---

## Lessons Learned

**1. Dataset quality dominates everything else.**
A smaller dataset of well-curated examples outperforms a larger noisy one. The QA stage of dataset assembly was the highest-ROI work on the entire AI side.

**2. Fine-tuning is a continuing investment, not a one-shot event.**
Initial fine-tune is the start. Real users surface gaps the validation set missed. Future iterations need a continuous feedback loop from production back into training data improvements.

**3. Solo end-to-end shipping forces ruthless prioritization.**
With no team to absorb scope creep, every feature competes against shipping. Discipline on "minimum viable for App Store launch" was the difference between shipping in 4-5 months vs. shipping in 18.

**4. Mobile is where consumer AI lives.**
A web app is easier to build but does not earn the same kind of usage. Mobile, with notifications and persistent presence, changes the user relationship.

---

## What's Next

- **Alexa integration** for voice-driven, hands-free cooking guidance (in development)
- **Recipe sharing + social features** (under evaluation)
- **iPad layout** + **Android port** (deferred until user base scales)
- **Continuous fine-tune iterations** based on production usage data

---

## Why This Writeup Exists

This repo documents Savora's architecture and process so the work is transparent to reviewers, collaborators, and other builders interested in shipping consumer AI products. The source code remains private as it represents product IP, but the methodology, architecture, and lessons are shared openly.

If you're considering a similar build (custom fine-tune + mobile + consumer AI), or you're hiring for AI engineering roles where shipped-product evidence matters, this writeup is the proof.

---

## About the Builder

**Arie Eskinazi** — AI Engineer & Product Builder. Bilingual English / Spanish.

- GitHub: [@Arieleon25](https://github.com/Arieleon25)
- LinkedIn: [/in/arie-eskinazi](https://www.linkedin.com/in/arie-eskinazi/)
- Portfolio: [arieeskinazi.com](https://arieeskinazi.com)
- Email: Arieleon995@gmail.com
