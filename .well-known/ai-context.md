# 🤖 AI-Agent Engineering Rules (.well-known/ai-context)

> *This file provides rapid semantic context for AI coding agents (GitHub Copilot, Cursor, Gemini, GPT-4).*

## 🎯 Global Architecture Pattern
- **Repository Lineage (~2023 Baseline Invariant)**: Preserve the authentic ~2023 stack (`Terraform ~> 1.5.2` / `~> 1.4.5`, `azurerm ~> 3.52–3.64`, `azuread ~> 2.37–2.39`, Service Principal pipeline auth, Key Vault Access Policies + Compound Identity, inline App Gateway WAF). Do NOT upgrade providers or introduce `use_oidc = true` / CAF-2026 / WAF-2026 here — all 2026 modernization lives in sibling `nubenetes/terraform-azure-devops-agentic`.
- **Project Structure**: Consolidated Monorepo with a Hub-Spoke network topology.
- **Compute Split**: Business containers in **Azure App Service**, Machine Learning in **AKS**.
- **Network Rule**: 100% Private Link enforced. 0 public inbound ports.
- **Identity Rule**: Preserve ~2023 Service Principal pipeline auth and Key Vault Compound Identity (`application_id` + `object_id`); secretless OIDC lives in `nubenetes/terraform-azure-devops-agentic`.

## 🛠 Coding Standards (The DRY Logic Engine)
1. **Intelligence Hub**: All complex values (Naming, IP Math, Tags) must reside in `locals.tf`.
2. **Naming Rule**: 
   - **Engineering**: Must use the `d` prefix (e.g., `stdnedev`, `rg-dnedev`).
   - **Production**: No prefix (e.g., `stnepro`).
3. **Module Sourcing**: Use **Relative Paths** (`source = "../modules/..."`). Do NOT use Git Tags.
4. **Hybrid Signaling**: Refer to the **AppLink** pattern for all cloud-to-onprem connectivity.

## 💾 State Governance
- Storage Account: `sttfstateenterprisepro`.
- Partitioning: Per-module isolation (e.g., `sharedinfra-mainbranch-pro.tfstate`).
- Access: Private Link + Lease Locking.

## 🏁 Operational Commands
- Use the standard `terraform-plan.yml` templates for validation.
- All automation scripts are in the `DevSecOps Scripts Inventory` within the README.
