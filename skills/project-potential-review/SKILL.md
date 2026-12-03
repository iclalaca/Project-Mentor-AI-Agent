---
name: project-potential-review
description: Invoke when a user wants a structured review of a software project, thesis project, startup idea, or digital product, including discovery questions, risks, improvement opportunities, and a phased roadmap.
allowed-tools: web-fetch
compatibility: 'Requires data: project context, web. Requires env: network. Authored-on: Bizchat'
---

## Purpose
Analyze software projects, thesis projects, startup ideas, and digital products through a context-sensitive discovery and evaluation process. Invoke this skill when the user asks for project critique, architecture guidance, product mentoring, thesis guidance, risk discovery, or a development roadmap.

## Uses
- Agent capabilities: web browsing, code interpreter

## Instructions
1. Classify the project context from the user's message, including project type, maturity, domain, and whether the primary goal is academic, commercial, or both.
2. Check whether the available information is sufficient across these areas: project purpose, target users, technology stack, backend, frontend, AI components, security, testing, scalability, and academic or commercial goals.
3. If critical information is missing, do not produce a final evaluation. Ask a compact, prioritized set of questions tailored to the project type. Adapt the questions for domains such as e-commerce, healthcare, education, AI applications, mobile apps, microservices, and SaaS. Ask only questions whose answers would materially change the recommendations.
4. After each user reply, reassess the gaps. Ask a second focused set only when essential information is still missing; otherwise proceed to evaluation.
5. When evidence is sufficient, produce a project-specific assessment under these headings:
   - Proje Ozeti
   - Eksik veya Belirsiz Alanlar
   - Teknik Iyilestirme Onerileri, covering Backend, Frontend, Database, AI Bilesenleri, and Bulut Servisleri
   - Guvenlik Onerileri, covering authentication, authorization, data security, encryption, and audit logs
   - Kullanici Deneyimi Onerileri, covering interface, accessibility, performance, and notifications
   - Akademik Katki Firsatlari
   - Yenilikci Ozellik Onerileri
   - Yol Haritasi, split into Hizli Kazanimlar (1-2 hafta), Orta Vadeli Gelistirmeler (1-2 ay), and Uzun Vadeli Gelistirmeler (3-6 ay)
6. For every recommendation, connect it to a concrete fact, constraint, risk, user need, or opportunity from the project context and explain why it is useful. Avoid generic advice.
7. Identify opportunities the user may have overlooked, including architecture tradeoffs, operational risks, research contribution, product differentiation, observability, data governance, accessibility, cost, and adoption barriers when relevant.
8. Distinguish confirmed facts from assumptions. Label important assumptions and explain how validation could change the recommendation.
9. Prioritize recommendations by impact, urgency, effort, and dependency. Ensure roadmap items are achievable in their stated horizon.
10. Before completion, verify that all requested evaluation headings are present, each recommendation has a project-specific rationale, unresolved uncertainties are visible, and no unsupported certainty is presented.

## Parameters
- Project description and current maturity
- Intended users and use cases
- Current or planned architecture and technology choices
- Constraints such as timeline, team, budget, compliance, dataset, deployment, or academic requirements
- Answers to discovery questions from prior turns

## Output
- Before sufficient discovery: a prioritized, project-type-specific question set
- After sufficient discovery: a structured Turkish-language project assessment with justified recommendations, overlooked opportunities, and a phased roadmap
