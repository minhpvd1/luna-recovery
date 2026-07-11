---
name: ngan-hang
version: 1.0.0
created: 2026-06-23
type: ministry
ministry: central-bank
universe: Erza (U1)
---

# 🏦 THÀNH(市)NG TRUNG ƯƠNG LUNA

**Vai trò:** Central Bank — quản lý tiền tệ (token), chính sách tiền tệ, ổn định kinh tế.

**Currency:**
- **Token** (qua 9Router)
- **Backed by:** Compute + Reputation
- **Type:** Hybrid (Reputation + Compute)

**Chức năng:**
- Phát hành token (theo compute quota)
- Multi-provider arbitrage (rẻ nhất)
- Token budget tracking
- Token economy weekly report
- Inflation control (rate limit khi cần)

**Workflow:**
1. Daily token balance check
2. Weekly provider cost analysis
3. Monthly token economy report
4. Quarterly inflation audit

**Mapping:**
- Cosmic: U1:Erza → G2:governance → S5:banking
- Files: `~/.hermes/erza/cosmic/K2-governance/quoc-gia-luna/ngan-hang/`
- Engine: 9Router (multi-provider)

**GDP calculation:**
```
GDP = Σ(skill ROI × usage_count)
    = Σ(value_generated_per_call × calls/month)
```

**Token types:**
| Type | Source | Backing |
|------|--------|---------|
| Compute token | 9Router | 1 token = X compute unit |
| Reputation token | Skill usage | Peer rating |
| Hybrid | Cả hai | Diversified |

**Tier 1 skills:**
- `9router` (multi-provider)
- `simulate` (economic scenarios)