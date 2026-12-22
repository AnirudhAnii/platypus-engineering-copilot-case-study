<div align="center">

  # 🦆 Platypus Engineering Copilot

  **A case study in AI-supported programming education**

  `RMIT capstone` · `Five-member team` · `Engineering Copilot`

  </div>

  > Platypus is a web-based programming education platform. The project source code belongs to RMIT and is not included in this case study.

## 🎬 Project showcase

![Animated Platypus Engineering Copilot showcase](Platypus_Showcase_Preview.gif)

The full 65-second showcase plays above as an animated preview.

[Download the full-resolution video (MP4, 2.78 MB)](https://github.com/AnirudhAnii/platypus-engineering-copilot-case-study/raw/refs/heads/main/Platypus_Engineering_Copilot_Showcase.mp4) · [View the cover image](Platypus_Showcase_Cover.png)

The showcase uses illustrative diagrams and example interactions rather than footage of the original application.

## 🎯 Context

The Engineering Copilot was designed to provide assistance within programming activities, using the exercise and a student's code as context. The aim was to support learning without giving ready-to-submit answers.

## 🛠️ My role

My primary contribution was the Engineering Copilot. As part of the capstone team, I worked on configurable AI assistance modes for educators, context-aware programming guidance, persistent conversations, response verification and safeguards. I also contributed to feature integration, testing, debugging and documentation.

## ✨ Approach

| Focus | How it supports learning |
| :--- | :--- |
| Educator control | Configurable modes shape how AI assistance is provided. |
| Context | Exercise requirements and student code inform the guidance. |
| Continuity | Persistent conversations support follow-up interactions. |
| Learning safeguards | Response verification and safeguards are intended to avoid ready-to-submit solutions. |

## 🧩 Engineering challenge

Restricted AI assistance needed to be useful without disclosing a ready-to-submit solution. In testing, I encountered cases where a model response could still reveal the answer within an otherwise educational explanation. I worked on response verification, correction retries and fallback safeguards intended to reduce this risk while still allowing conceptual explanations and progressive coding hints.

I also worked on focused regression scenarios covering complete-answer requests, follow-up interactions, conversation history and configuration changes.

### Conceptual workflow

```mermaid
flowchart TD
    A["Educator configures assistance"] --> C["Interactive coding activity"]
    B["Student requests guidance"] --> C
    C --> D["Activity and learner context"]
    D --> E["Engineering Copilot service"]
    E --> F["Shared AI provider"]
    F --> G["Response checks in restricted mode"]
    G --> H["Learner-facing guidance"]
    H --> I["Conversation history"]
```

This diagram is a conceptual overview, not the original implementation or deployment architecture.

## 🧰 Project technologies

`React` · `TypeScript` · `Express.js` · `PostgreSQL` · `Bun` · `Amazon Bedrock`

## 🌱 Outcome

The team enhanced Platypus with an embedded, context-aware Engineering Copilot. The work combined full-stack integration with AI-supported learning and testing in an existing platform.

If I extended the feature, I would broaden regression coverage, record reproducible evaluation results and assess how well restricted assistance balances useful guidance with answer safeguards over longer conversations.
