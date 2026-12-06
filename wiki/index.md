---
title: "Wiki Index"
full_name: "知識庫索引"
type: overview
tags: [index]
created: "2026-04-07"
updated: "2026-04-14"
source: ""
confidence: high
---

## 概述

此知識庫整理碩士及本科課程所需的知識脈絡，涵蓋統計、金融、運籌、商業策略、資訊科技、電腦科學及工程數學。所有頁面由 LLM 生成與維護，以 Obsidian 作為瀏覽介面。目前收錄 34 個課程來源、68 個概念、3 個 MOC，共約 105 個知識頁面。

## Directory Tree

```
wiki/
├── index.md                           # This page
├── log.md                             # Activity log
├── overview.md                        # Knowledge landscape
├── sources/ (34 pages)
│   ├── courses/ (34)
│   └── papers/ (0 — ingest via workflows/ingest-paper.md)
├── concepts/ (68 pages)
├── entities/ (0)
├── analyses/ (0)
├── mocs/ (3)
└── journal/
```

## Start Here

- [[wiki/overview|Knowledge Landscape Overview]]
- [[wiki/mocs/operations-research|Operations Research MOC]] — reading path, concept foundations + paper trails
- [[wiki/log|Activity Log]] — chronological record of every wiki maintenance action

## Maps of Content

- [[wiki/mocs/operations-research|Operations Research]] — 12 reading paths: queueing, inventory, revenue management, time series, LP/IP, network flows, simulation, game theory
- [[wiki/mocs/financial-engineering|Financial Engineering]] — FINA + MATH + IEDA derivatives track; stochastic calculus to risk-sensitive MDPs
- [[wiki/mocs/cs-data-science|CS and Data Science]] — COMP + MATH + IEDA analytics track; algorithms, ML, IR, data-driven OR

## Sources — MSc Courses (EEMT / MSBD)

- [[wiki/sources/courses/enterprise-systems|EEMT5360 Enterprise Systems for Digital Transformation]]
- [[wiki/sources/courses/applied-statistics|EEMT5500 Applied Probability, Statistics and Data Analytics]]
- [[wiki/sources/courses/engineering-economics|EEMT5510 Engineering Economics and Cost Management]]
- [[wiki/sources/courses/service-ops|EEMT5520 Service Operations Management]]
- [[wiki/sources/courses/ecommerce|EEMT5540 IT for E-Commerce Applications]]
- [[wiki/sources/courses/integrated-business|EEMT5560 Integrated Business Solutions]]
- [[wiki/sources/courses/blockchain|EEMT6000H Introduction to Blockchain Technology]]
- [[wiki/sources/courses/financial-time-series|MSBD5006 Quantitative Analysis of Financial Time Series]]
- [[wiki/sources/courses/accounting|SBMT5010 Accounting for Managers]]
- [[wiki/sources/courses/marketing|SBMT5030 Marketing Management and Strategy]]

## Sources — COMP

- [[wiki/sources/courses/comp-database-systems|COMP3311 Database Systems]]
- [[wiki/sources/courses/comp-fundamentals-ai|COMP3211 Fundamentals of AI]]
- [[wiki/sources/courses/comp-operating-systems|COMP3511 Operating Systems]]
- [[wiki/sources/courses/comp-cybersecurity|COMP3632 Cybersecurity]]
- [[wiki/sources/courses/comp-algorithms|COMP3711 Design and Analysis of Algorithms]]
- [[wiki/sources/courses/comp-machine-learning|COMP4211 Machine Learning]]
- [[wiki/sources/courses/comp-search-engines|COMP4321 Search Engines]]
- [[wiki/sources/courses/comp-data-mining|COMP4331 Data Mining]]
- [[wiki/sources/courses/comp-computer-networks|COMP4621 Computer Communication Networks]]

## Sources — FINA

- [[wiki/sources/courses/fina-personal-finance|FINA1203 Personal Finance]]
- [[wiki/sources/courses/fina-financial-markets|FINA1303 Introduction to Financial Markets]]
- [[wiki/sources/courses/fina-business-finance|FINA2203 Business Finance]]
- [[wiki/sources/courses/fina-financial-management|FINA2303 Financial Management]]
- [[wiki/sources/courses/fina-investments|FINA3103 Investments]]

## Sources — ECON

- [[wiki/sources/courses/econ-introductory-economics|ECON2103 Introductory Economics]]
- [[wiki/sources/courses/econ-microeconomics|ECON2113 Microeconomic Theory]]
- [[wiki/sources/courses/econ-macroeconomics|ECON2123 Macroeconomic Theory]]

## Sources — ACCT

- [[wiki/sources/courses/acct-principles-of-accounting|ACCT2010 Principles of Accounting I]]
- [[wiki/sources/courses/acct-managerial-accounting|ACCT2200 Managerial Accounting]]
- [[wiki/sources/courses/acct-business-law|ACCT3610 Business Law and Ethics]]

## Sources — MGMT

- [[wiki/sources/courses/mgmt-introduction-to-management|MGMT1110 Introduction to Management]]
- [[wiki/sources/courses/mgmt-organizational-behavior|MGMT2110 Organizational Behavior]]

## Sources — PHYS

- [[wiki/sources/courses/phys-intro-courses|PHYS1001/1002/1003 Introductory Physics]]
- [[wiki/sources/courses/phys-advanced-courses|PHYS1112/1114/1312 Advanced Physics]]

## Concepts — Statistics & Machine Learning

- [[wiki/concepts/benfords-law|Benford's Law]] — First-digit distribution, fraud detection
- [[wiki/concepts/linear-regression|Linear Regression]] — $y = \beta_0 + \beta_1 x + \varepsilon$, OLS, R²
- [[wiki/concepts/logistic-regression|Logistic Regression]] — Binary classification, sigmoid, odds ratios
- [[wiki/concepts/decision-trees|Decision Trees]] — CART, Random Forest, XGBoost
- [[wiki/concepts/clustering|Clustering]] — k-means, hierarchical, DBSCAN, elbow method
- [[wiki/concepts/pca|PCA]] — Dimensionality reduction via eigendecomposition
- [[wiki/concepts/nlp-basics|NLP Basics]] — Tokenization, TF-IDF, sentiment analysis
- [[wiki/concepts/recommendation-systems|Recommendation Systems]] — Collaborative filtering, SVD, Netflix Prize
- [[wiki/concepts/ab-testing|A/B Testing]] — Hypothesis testing, p-values, Type I/II errors
- [[wiki/concepts/hypothesis-testing|Hypothesis Testing]] — z/t-tests, ANOVA, power, p-value
- [[wiki/concepts/probability-theory|Probability Theory]] — Kolmogorov axioms, CLT, LLN, distributions
- [[wiki/concepts/machine-learning-advanced|Machine Learning (Advanced)]] — SVM, neural networks, backprop, ensembles
- [[wiki/concepts/simulation|Simulation]] — Monte Carlo, discrete-event, variance reduction

## Concepts — Finance & Economics

- [[wiki/concepts/time-value-of-money|Time Value of Money]] — PV, FV, compound interest, annuities
- [[wiki/concepts/npv|Net Present Value (NPV)]] — $\sum CF_t/(1+r)^t$, capital budgeting
- [[wiki/concepts/irr|Internal Rate of Return (IRR)]] — Discount rate making NPV = 0
- [[wiki/concepts/depreciation|Depreciation]] — Straight-line, DB, SYD, MACRS, tax shield
- [[wiki/concepts/financial-statements|Financial Statements]] — Balance sheet, income statement, cash flow
- [[wiki/concepts/financial-ratios|Financial Ratios]] — Liquidity, profitability, leverage, DuPont
- [[wiki/concepts/cvp-analysis|CVP Analysis]] — Break-even, contribution margin, operating leverage
- [[wiki/concepts/behavioral-economics|Behavioral Economics]] — Prospect theory, anchoring, nudges
- [[wiki/concepts/arma-models|ARMA Models]] — AR(p), MA(q), Box-Jenkins methodology
- [[wiki/concepts/garch|GARCH]] — Volatility clustering, ARCH/GARCH(1,1), EGARCH
- [[wiki/concepts/cointegration|Co-integration]] — Common stochastic trends, Engle-Granger, VAR
- [[wiki/concepts/portfolio-theory|Portfolio Theory]] — Markowitz mean-variance, CAPM, Sharpe ratio
- [[wiki/concepts/options-pricing|Options Pricing]] — Put-call parity, Black-Scholes, Greeks, binomial trees
- [[wiki/concepts/fixed-income|Fixed Income]] — Bond pricing, duration, yield curve, credit risk
- [[wiki/concepts/corporate-finance|Corporate Finance]] — MM theorems, WACC, capital budgeting, agency
- [[wiki/concepts/microeconomics|Microeconomics]] — Supply/demand, elasticity, game theory applications
- [[wiki/concepts/macroeconomics|Macroeconomics]] — IS-LM, Solow, monetary/fiscal policy
- [[wiki/concepts/stochastic-calculus|Stochastic Calculus]] — Brownian motion, Itô's lemma, GBM, Black-Scholes
- [[wiki/concepts/managerial-accounting|Managerial Accounting]] — Cost classification, ABC, variances, CVP

## Concepts — Operations Research

- [[wiki/concepts/littles-law|Little's Law]] — $L = \lambda W$, universal queueing relationship
- [[wiki/concepts/queueing-theory|Queueing Theory]] — M/M/1, M/M/c, pooling, psychology of waiting
- [[wiki/concepts/newsvendor-problem|Newsvendor Problem]] — Single-period inventory, critical ratio
- [[wiki/concepts/revenue-management|Revenue Management]] — Dynamic pricing, overbooking, yield management
- [[wiki/concepts/capacity-planning|Capacity Planning]] — Bottleneck analysis, throughput, utilization
- [[wiki/concepts/linear-programming|Linear Programming]] — Simplex, duality, sensitivity, shadow prices
- [[wiki/concepts/integer-programming|Integer Programming]] — B&B, cutting planes, modeling patterns
- [[wiki/concepts/network-flows|Network Flows]] — Shortest path, max-flow, min-cost flow, MST
- [[wiki/concepts/vehicle-routing-problem|Vehicle Routing Problem]] — TSP, VRP variants, Clarke-Wright
- [[wiki/concepts/facility-location|Facility Location]] — UFL/CFLP, p-median, Benders, Lagrangian
- [[wiki/concepts/optimization|Optimization]] — Unconstrained/constrained, KKT, convex, SGD, Adam
- [[wiki/concepts/stochastic-processes|Stochastic Processes]] — DTMC, Poisson, CTMC, renewal theory
- [[wiki/concepts/simulation|Simulation]] — Monte Carlo, discrete-event, variance reduction
- [[wiki/concepts/game-theory|Game Theory]] — Nash equilibrium, mechanism design, auctions
- [[wiki/concepts/logistics-and-transportation|Logistics and Transportation]] — Network design, last-mile, intermodal

## Concepts — Business & Management

- [[wiki/concepts/erp|ERP]] — Integrated business software, SAP, S/4HANA
- [[wiki/concepts/crm|CRM]] — Customer lifecycle, analytics, Salesforce
- [[wiki/concepts/supply-chain-management|Supply Chain Management]] — SAP APO, bullwhip effect, demand planning
- [[wiki/concepts/balanced-scorecard|Balanced Scorecard]] — Four perspectives, strategy maps
- [[wiki/concepts/porters-five-forces|Porter's Five Forces]] — Industry structure analysis
- [[wiki/concepts/ahp|AHP]] — Multi-criteria decision making, pairwise comparisons
- [[wiki/concepts/scor-model|SCOR Model]] — Plan, Source, Make, Deliver, Return
- [[wiki/concepts/organizational-behavior|Organizational Behavior]] — Motivation, leadership, group dynamics
- [[wiki/concepts/statistical-quality-control|Statistical Quality Control]] — Control charts, Six Sigma, DOE

## Concepts — Marketing

- [[wiki/concepts/stp-marketing|STP]] — Segmentation, Targeting, Positioning
- [[wiki/concepts/marketing-mix|Marketing Mix (4Ps)]] — Product, Price, Place, Promotion
- [[wiki/concepts/consumer-behavior|Consumer Behavior]] — Purchase decision process, B2B vs B2C

## Concepts — Mathematics

- [[wiki/concepts/linear-algebra|Linear Algebra]] — Vector spaces, eigendecomposition, SVD
- [[wiki/concepts/probability-theory|Probability Theory]] — Kolmogorov axioms, CLT, LLN
- [[wiki/concepts/optimization|Optimization]] — Gradient methods, KKT, convex programming
- [[wiki/concepts/differential-equations|Differential Equations]] — ODEs, PDEs, Laplace transforms

## Concepts — Technology

- [[wiki/concepts/web-architecture|Web Architecture]] — HTTP, TCP/IP, DNS, SSL/TLS, REST
- [[wiki/concepts/cryptography|Cryptography]] — AES, RSA, ECDSA, SHA-256, digital signatures
- [[wiki/concepts/ecommerce-models|E-Commerce Models]] — B2B, B2C, C2C, platform economics
- [[wiki/concepts/smart-contracts|Smart Contracts]] — Solidity, EVM, ERC20, ERC721
- [[wiki/concepts/defi|DeFi]] — AMMs, lending protocols, yield farming, composability
- [[wiki/concepts/algorithms-and-data-structures|Algorithms and Data Structures]] — Complexity, sorting, graphs, DP, NP
- [[wiki/concepts/database-systems|Database Systems]] — Relational model, SQL, ACID, NoSQL

## Papers

*(none yet — ingest via `/ingest-paper` or drop PDFs in `raw/papers/`. See `workflows/ingest-paper.md`.)*

## Analyses

*(none yet)*

## Journal

`wiki/journal/` — Daily thoughts, reflections, ideas.
