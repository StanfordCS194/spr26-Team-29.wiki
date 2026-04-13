# PRD for FourCorners 

[Link to Document](https://docs.google.com/document/d/1OJo5Ah2vtN5vrO6DxGqO-Twsk1_mz0ADaBRLYvWJSYI/edit?usp=sharing) (most up to date)

# Version History

Last Updated April 12, 2026

# Related Documents/Links

* [Messaging Activation Matrix](https://docs.google.com/spreadsheets/d/1M6M7dHHVzunv3ynmKHIMDKkJat3JVMIUYl3Bs-g9VUw/edit?usp=sharing)

# Overview

#### Long-term Vision: 

Give any attorney the optimal argument, clause, and strategy for any legal scenario.

#### Short-term Focus: 

intra-jurisdiction contracts

FourCorners is an AI-powered legal reasoning tool that analyzes contracts spanning multiple jurisdictions and automatically produces a choice of law memo \- telling attorneys which state’s law governs and why. The goal is to give any attorney the optimal argument for any cross-border dispute instantly. 

# Problem

When a contract spans two states, determining which state’s law governs requires a dense, multi-step manual analysis. Attorneys currently do this by hand \- pulling case laws, and writing memos from scratch. No dedicated tool exists for this workflow. Attorneys waste hours on routine choice-of-law research that is error-prone the moment a clause is ambiguous or missing. Junior associates require additional support and are less confident in performing this task. Separately, once a gap is identified, closing it requires its own workflow: redlining the contract with corrective clause language.

# Opportunity sizing (optional)

What are realistic targets for those opportunities that would be fulfilling if you achieved them by June? This question is what we want  to get insights on during SGM.

# User segments

Some potential users are:

##### Transactional Attorneys:

Drafts commercial contracts across state lines. 

##### Litigation Associates:

Inherits a signed contract in dispute.

##### In-house Counsel:

Reviewing batch contracts.  
Wants batch analysis output that matters to business outcomes.

##### Law student:

Uses FourCorners as a structured guide while building analytical instincts.

# Value prop / differentiators and competitors (optional)

No existing tool exists in this space. The reasoning skills applied to this space by attorneys are unique to the space. Generic LLM chatbots lack the intuitive workflow required to reduce friction for this time-consuming  task that requires context-switching, and lack structural grounding that is the basis of the kind of reasoning skill lawyers use to practice in this area.

# Functional Requirements

These design principles that run through every feature are what makes this solution valuable:

##### No context-switching:

Choice-of-law analysis requires holding two states’ laws in parallel and constantly looking up what state A says, what state B says, how they diverge and which divergence matters. Attorneys today do this by going back and forth between treaties, legal software, state laws, …. FourCorners surfaces both jurisdictions’ relevant doctrine inline, side-by-side, so the attorney doesn’t have to leave the software to chase context or material. 

##### Structural grounding:
