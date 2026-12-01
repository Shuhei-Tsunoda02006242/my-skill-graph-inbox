---
title: "Anthropic、格子暗号（耐量子暗号）に関する数学的成果を公表。理論上の高速化だが実用上の影響はないと説明"
date: 2026-12-01
source: "https://www.techmeme.com/261130/p49#a261130p49"
source-type: article
domain: both
tech-tags: [AI, quantum]
companies-mentioned: [Anthropic, NIST]
investment-implication: "AIラボのモデル評価の過程から、NISTの耐量子暗号標準（ML-KEM）の土台となる格子問題への新しい攻撃が出てきた。現実の鍵長では総当たりより遅く即座の脅威ではないが、専門家グループが代替方式の検討を促しており、PQC移行で単一方式に依存するリスクが意識され、暗号の多様化（ハイブリッド・ハッシュベース等）の需要を押し上げうる。"
signal-strength: moderate
status: fleeting
landscape-position: "AI > Orchestration/Tooling > AIセキュリティ"
---

## Key Claim
Anthropicは、量子計算機でも解けないとされる格子問題を使う**格子暗号（耐量子暗号の一種）について一連の理論論文を公開**した。モデル評価と暗号の安全性向上の取り組みの一環で、同社は「実用上の影響はない」としている。

## Evidence / Context
- 出典はTechmemeが集約した見出しと冒頭のみ（`extraction: summary`）。以下も同日のTechmeme見出しから
- Scientific Americanによると、成果は**特定のモジュール格子問題を理論上は速く解くアルゴリズム**だが、実際の鍵長では総当たりより遅い
- 暗号専門家のCryptography Incident Review Group（CIRG）は、NISTのPQC標準への今回の攻撃は従来の攻撃よりはるかに多くの計算を要するとしつつ、**代替方式の検討を促した**。Anthropicは11月16日に一部の専門家へ成果を共有していた
- 同日のThe Informationは、OpenAIのMark Chen最高研究責任者が、暗号を破りうる数学にAIを使うのをやめるよう研究者に指示したと報じた（「インターネットを溶かしかねない」）

## My Take

## Links
[[2026-11-26-tm-ai-labs-unreleased-crypto-breaking-algorithms]] [[2026-11-27-tqi-boe-urges-faster-pqc-migration]]
