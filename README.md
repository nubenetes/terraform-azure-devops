# Enterprise Cloud Infrastructure and DevSecOps Patterns

---

## Table of Contents

- [1. Architectural Strategy and High-Impact Blueprint](#1-architectural-strategy-and-high-impact-blueprint)
- [2. Strategic Presentations and Video Overviews](#2-strategic-presentations-and-video-overviews)
    - [2.1 Master Architectural Summary and Essential Blueprints (Start Here)](#21-master-architectural-summary-and-essential-blueprints-start-here)
    - [2.2 AI-Generated Video Summaries (NotebookLM)](#22-ai-generated-video-summaries-notebooklm)
    - [2.3 Vision 2026 Architectural Executive Summary](#23-vision-2026-architectural-executive-summary)
    - [2.4 Vision 2026 Technical Engineering Patterns](#24-vision-2026-technical-engineering-patterns)
    - [2.5 NotebookLM Technical Deep Dives](#25-notebooklm-technical-deep-dives)
    - [2.6 AI-Generated Audio Podcasts (NotebookLM)](#26-ai-generated-audio-podcasts-notebooklm)
    - [2.7 YouTube Video Walkthroughs and Podcasts](#27-youtube-video-walkthroughs-and-podcasts)
- [3. Network and Access Anonymization Notice](#3-network-and-access-anonymization-notice)
- [4. Document Inventory](#4-document-inventory)
- [5. Foundations and Engineering Onboarding](#5-foundations-and-engineering-onboarding)
    - [5.1 Engineering Requirements](#51-engineering-requirements)
    - [5.2 Global Regions and Carbon-Aware Naming](#52-global-regions-and-carbon-aware-naming)
        - [5.2.1 The Nomenclature Logic (prefix 'd')](#521-the-nomenclature-logic-prefix-d)
    - [5.3 Automation Glossary](#53-automation-glossary)
    - [5.4 Engineering Environment: VSCode Optimization](#54-engineering-environment-vscode-optimization)
- [6. Core Design Principles](#6-core-design-principles)
    - [6.1 Zero-Trust Identity and Compound Auth](#61-zero-trust-identity-and-compound-auth)
    - [6.2 IaC Sovereignty (100% Terraform)](#62-iac-sovereignty-100-terraform)
    - [6.3 Hybrid-First Integration and AppLink Pattern](#63-hybrid-first-integration-and-applink-pattern)
    - [6.4 Observability-by-Design](#64-observability-by-design)
    - [6.5 Immutable Infrastructure and Stateless Design](#65-immutable-infrastructure-and-stateless-design)
- [7. Lifecycle Strategy and Environment Matrix](#7-lifecycle-strategy-and-environment-matrix)
    - [7.1 IaC Engineering vs. Application Tiering](#71-iac-engineering-vs-application-tiering)
        - [7.1.1 IaC Engineering Phase (Branch: `develop` and prefix `d`)](#711-iac-engineering-phase-branch-develop-and-prefix-d)
        - [7.1.2 Stable IaC Execution (Branch: `main`)](#712-stable-iac-execution-branch-main)
        - [7.1.3 Application Tiering (The Developer's View)](#713-application-tiering-the-developers-view)
        - [7.1.4 Lifecycle Visualization and Environment Matrix](#714-lifecycle-visualization-and-environment-matrix)
    - [7.2 Detailed Infrastructure Lifecycle Matrix](#72-detailed-infrastructure-lifecycle-matrix)
    - [7.3 Tier Parity Strategy: ENG vs PRO](#73-tier-parity-strategy-eng-vs-pro)
    - [7.4 Global Environment and Subscription Matrix](#74-global-environment-and-subscription-matrix)
- [8. The Architecture Wiring: DRY Logic and Referential Linking](#8-the-architecture-wiring-dry-logic-and-referential-linking)
    - [8.1 Multi-Layer Logic Lifecycle](#81-multi-layer-logic-lifecycle)
    - [8.2 Logic Transformation Matrix: Module-Specific Evidence](#82-logic-transformation-matrix-module-specific-evidence)
    - [8.3 The "Instance Generator" Core Logic: Deep-Dive](#83-the-instance-generator-core-logic-deep-dive)
        - [8.3.1 Logic Transformation Matrix: Branch and Nomenclature Strategy](#831-logic-transformation-matrix-branch-and-nomenclature-strategy)
        - [8.3.2 Branch Awareness and The "d" Prefix Logic (IaC Lab Mode)](#832-branch-awareness-and-the-d-prefix-logic-iac-lab-mode)
        - [8.3.3 Shared Infrastructure Mapping: Tier Segregation](#833-shared-infrastructure-mapping-tier-segregation)
        - [8.3.4 Dynamic App Registration and FQDN Naming](#834-dynamic-app-registration-and-fqdn-naming)
    - [8.4 Multi-Region Fan-Out: The Regional Logic](#84-multi-region-fan-out-the-regional-logic)
        - [8.4.1 Regional Short-Notation Matrix](#841-regional-short-notation-matrix)
- [9. Architecture Blueprint: Visualizations and Deep-Dives](#9-architecture-blueprint-visualizations-and-deep-dives)
    - [9.1 High-Fidelity Infrastructure Visualization and Traffic Flow](#91-high-fidelity-infrastructure-visualization-and-traffic-flow)
    - [9.2 Global Traffic Engineering and Regional Failover](#92-global-traffic-engineering-and-regional-failover)
    - [9.3 App Service and Microservices Ecosystem](#93-app-service-and-microservices-ecosystem)
    - [9.4 AKS and Machine Learning Inference Ecosystem](#94-aks-and-machine-learning-inference-ecosystem)
    - [9.5 Scaling Intelligence: Autoscale and Elasticity](#95-scaling-intelligence-autoscale-and-elasticity)
        - [9.5.1 Cluster Autoscaler (CA) - The Compute Backbone](#951-cluster-autoscaler-ca---the-compute-backbone)
        - [9.5.2 Workload Scaling (HPA and VPA)](#952-workload-scaling-hpa-and-vpa)
        - [9.5.3 App Service Elasticity](#953-app-service-elasticity)
        - [9.5.4 Scaling Strategy Comparison Matrix](#954-scaling-strategy-comparison-matrix)
    - [9.6 Global CI/CD Pipeline Orchestration: The IaC Lifecycle](#96-global-cicd-pipeline-orchestration-the-iac-lifecycle)
        - [9.6.1 Pipeline Architecture and Dependency Flow](#961-pipeline-architecture-and-dependency-flow)
        - [9.6.2 Pipeline Inventory and Matrix (IaC Lifecycle Order)](#962-pipeline-inventory-and-matrix-iac-lifecycle-order)
        - [9.6.3 The "Immutable Deployment" Execution Flow](#963-the-immutable-deployment-execution-flow)
    - [9.7 Secure Secret Management and Pipeline Integration](#97-secure-secret-management-and-pipeline-integration)
        - [9.7.1 The "Zero-Secret" Trust Fabric](#971-the-zero-secret-trust-fabric)
        - [9.7.2 Secret Access and Governance Matrix](#972-secret-access-and-governance-matrix)
        - [9.7.3 AKS "Triad" Certificate Provisioning and Day2 Lifecycle](#973-aks-triad-certificate-provisioning-and-day2-lifecycle)
    - [9.8 Automated Secret and Certificate Rotation](#98-automated-secret-and-certificate-rotation)
        - [9.8.1 Secret Rotation Inventory Matrix](#981-secret-rotation-inventory-matrix)
    - [9.9 Backup, DR and Business Continuity Plan (BCP)](#99-backup-dr-and-business-continuity-plan-bcp)
        - [9.9.1 Multi-Region Data Resiliency: Atlas vs. Cosmos DB (POC)](#991-multi-region-data-resiliency-atlas-vs-cosmos-db-poc)
    - [9.10 Business Continuity Implementation Details](#910-business-continuity-implementation-details)
- [10. Terraform Module Architecture: Domain-Driven Composition](#10-terraform-module-architecture-domain-driven-composition)
    - [10.1 Categorization: Why "Composite" over "Atomic"?](#101-categorization-why-composite-over-atomic)
    - [10.2 Master Ecosystem Inventory and Deployment Order](#102-master-ecosystem-inventory-and-deployment-order)
    - [10.3 Architectural Dependency Chain (Logical Hierarchy)](#103-architectural-dependency-chain-logical-hierarchy)
        - [10.3.1 Dependency Visualization](#1031-dependency-visualization)
    - [10.4 Internal Execution Flow (High-Fidelity Diagram)](#104-internal-execution-flow-high-fidelity-diagram)
        - [10.4.1 The 5-Stage Lifecycle Breakdown](#1041-the-5-stage-lifecycle-breakdown)
    - [10.5 Referential Attribute Linking](#105-referential-attribute-linking)
    - [10.6 Real-World Code Evidence](#106-real-world-code-evidence)
    - [10.7 Orchestration Strategy](#107-orchestration-strategy)
    - [10.8 Advanced Architectural Patterns](#108-advanced-architectural-patterns)
        - [10.8.1 Data Transformation: YAML-Driven IaC](#1081-data-transformation-yaml-driven-iac)
        - [10.8.2 Advanced RBAC Matrixing and Granular Control](#1082-advanced-rbac-matrixing-and-granular-control)
        - [10.8.3 Collection-Driven Scaling Logic](#1083-collection-driven-scaling-logic)
    - [10.9 Repository Engineering Metrics and Analytics](#109-repository-engineering-metrics-and-analytics)
        - [10.9.1 Visual Distribution Analysis](#1091-visual-distribution-analysis)
- [11. Engineering Strategy: Federated Multi-Repo vs. Mono-Repo](#11-engineering-strategy-federated-multi-repo-vs-mono-repo)
    - [11.1 The "Enterprise Stack" Pattern](#111-the-enterprise-stack-pattern)
    - [11.2 Architecture Comparison Matrix](#112-architecture-comparison-matrix)
    - [11.3 Implementation Evidence: The Decoupling Logic](#113-implementation-evidence-the-decoupling-logic)
- [12. DevSecOps: Identity, Secrets and OAuth Flow](#12-devsecops-identity-secrets-and-oauth-flow)
    - [12.1 Governance-First Identity Model](#121-governance-first-identity-model)
        - [12.1.1 OAuth 2.0 and OBO Flow Deep-Dive](#1211-oauth-20-and-obo-flow-deep-dive)
        - [12.1.2 Advanced DevSecOps: The Compound Identity Model](#1212-advanced-devsecops-the-compound-identity-model)
    - [12.2 Identity Flow and OAuth Deep-Dive](#122-identity-flow-and-oauth-deep-dive)
    - [12.3 Token Comparison Table](#123-token-comparison-table)
    - [12.4 Technical Flow Constraints](#124-technical-flow-constraints)
- [13. Zero-Trust Identity and OIDC Flow (Secretless CI/CD)](#13-zero-trust-identity-and-oidc-flow-secretless-cicd)
    - [13.1 The Workload Identity Trust Chain](#131-the-workload-identity-trust-chain)
    - [13.2 Workload Identity Federation (OIDC) Evidence](#132-workload-identity-federation-oidc-evidence)
- [14. Security-by-Design Checklist](#14-security-by-design-checklist)
- [15. GreenOps and Sustainability](#15-greenops-and-sustainability)
- [16. Validated Reference Library (Official and Community)](#16-validated-reference-library-official-and-community)
    - [16.1 Foundational and Governance](#161-foundational-and-governance)
    - [16.2 Infrastructure as Code (Terraform)](#162-infrastructure-as-code-terraform)
    - [16.3 Security and Zero-Trust Identity](#163-security-and-zero-trust-identity)
    - [16.4 Networking and Traffic Orchestration](#164-networking-and-traffic-orchestration)
    - [16.5 Compute and Kubernetes (AKS)](#165-compute-and-kubernetes-aks)
    - [16.6 SRE, FinOps and Sustainability](#166-sre-finops-and-sustainability)
    - [16.7 Community and Expert Influences](#167-community-and-expert-influences)

---

## 1. Architectural Strategy and High-Impact Blueprint

[![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Azure DevOps](https://img.shields.io/badge/azure%20devops-%230078D7.svg?style=for-the-badge&logo=azuredevops&logoColor=white)](https://azure.microsoft.com/en-us/services/devops/)
[![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![YouTube](https://img.shields.io/badge/YouTube-%40nubenetes-FF0000.svg?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@nubenetes)

This repository is a definitive technical blueprint for orchestrating a production-ready, multi-tenant ecosystem on **Microsoft Azure**. It showcases the synergy between **Managed PaaS (App Services)**, **High-Performance Compute (AKS)**, and **Hybrid Connectivity**, underpinned by a strict **Zero-Trust Security model**.

> [!IMPORTANT]
> **Dual-Repository Lineage (~2023 Baseline vs. 2026 Agentic Evolution):** This repository (`nubenetes/terraform-azure-devops`) intentionally preserves the **authentic, anonymized ~2023 enterprise Terraform codebase** (`Terraform ~> 1.5.2`, `azurerm ~> 3.63.0`, `azuread ~> 2.39.0`, Service Principal pipeline authentication, Key Vault Access Policies with Compound Identity, and inline Application Gateway WAF), alongside architectural analysis and multimedia walk-throughs.
> For the **modernized 2026 executable evolution** (`Terraform ~> 1.15.0`, `azurerm ~> 4.67.0`, `azuread ~> 3.8.0`, secretless OIDC Workload Identity Federation, Microsoft CAF Dec-2026 Management Group & Policy hierarchy without AVM, 5-Pillar Azure WAF Dec-2026 with standalone WAF Policy `DRS 2.1`, native `terraform test` suites, and 5 Master Azure DevOps Lifecycle Pipelines), see the sibling repository: **[nubenetes/terraform-azure-devops-agentic](https://github.com/nubenetes/terraform-azure-devops-agentic)**.

### Vision 2026 Architectural Infographic Gallery

To facilitate the assimilation of the complex Vision 2026 architecture, we have organized our high-fidelity infographics into four strategic categories. You can explore them individually or use the **Master Gallery** to view the entire collection at once.

<details>
  <summary>🚀 **CLICK HERE: Master Gallery (Show All Infographics)**</summary>
  <br>

  #### A. Strategic Vision and High-Level Blueprints
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Infrastructure_Blueprint_2026.jpg" alt="Enterprise Cloud Infrastructure Blueprint 2026" width="100%">
    <br><em>Blueprint 1: Vision 2026: The Enterprise Cloud Infrastructure Blueprint</em>
  </p>
  <p align="center">
    <img src="./infographic/Infraestructura_de_Nube_Vision_2026_Spanish.jpg" alt="Infraestructura de Nube Vision 2026 Spanish" width="100%">
    <br><em>Blueprint 2: Infraestructura Cloud Empresarial: Visión 2026 (Spanish Edition)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Vision_2026_Blueprint.png" alt="Cloud Infrastructure Vision 2026 Blueprint" width="100%">
    <br><em>Blueprint 3: Cloud Infrastructure Vision 2026 Blueprint (High-Level)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud%20Infrastructure%20Vision%202026%20Blueprint%20-%20infographic.png" alt="Cloud Infrastructure Vision 2026 Blueprint Infographic" width="100%">
    <br><em>Blueprint 4: Cloud Infrastructure Vision 2026 Blueprint (High-Fidelity)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Infrastructure_Strategy_Blueprint.png" alt="Enterprise Cloud Infrastructure Strategy Blueprint" width="100%">
    <br><em>Blueprint 5: Enterprise Cloud Infrastructure Strategy Blueprint</em>
  </p>
  <p align="center">
    <img src="./infographic/Arquitectura_de_Nube_Empresarial_2026.png" alt="Arquitectura de Nube Empresarial 2026" width="100%">
    <br><em>Blueprint 6: Arquitectura de Nube Empresarial 2026 (Spanish Edition)</em>
  </p>
  <p align="center">
    <img src="./infographic/2026_Enterprise_Cloud_Infrastructure_Blueprint_high-level.png" alt="2026 Enterprise Cloud Infrastructure Blueprint High-Level" width="100%">
    <br><em>Blueprint 7: 2026 Enterprise Cloud Infrastructure Blueprint (High-Level Detailed)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Infrastructure_Blueprint_high-level-detailed.png" alt="Enterprise Cloud Infrastructure Blueprint High-Level Detailed" width="100%">
    <br><em>Blueprint 8: Enterprise Cloud Infrastructure Blueprint (High-Level Deep-Dive)</em>
  </p>

  <hr>

  #### B. Architectural Anatomy and Low-Level Deep-Dives
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_and_DevSecOps_Blueprint.jpg" alt="Cloud Infrastructure and DevSecOps Blueprint" width="100%">
    <br><em>Blueprint 9: Vision 2026: Enterprise Cloud Infrastructure and DevSecOps Blueprint</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Infrastructure_Technical_Anatomy_low-level-detailed-architecture.png" alt="Enterprise Cloud Infrastructure Technical Anatomy" width="100%">
    <br><em>Blueprint 10: Enterprise Cloud Infrastructure Technical Anatomy (Low-Level)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_and_DevSecOps_Blueprint_low-level-detailed.png" alt="Enterprise Cloud and DevSecOps Blueprint" width="100%">
    <br><em>Blueprint 11: Enterprise Cloud and DevSecOps Blueprint (Low-Level Detailed)</em>
  </p>

  <hr>

  #### C. Networking, DNS and Traffic Engineering
  <p align="center">
    <img src="./infographic/Enterprise_Network_Security_Architecture_Blueprint_Networking.png" alt="Enterprise Network Security Architecture" width="100%">
    <br><em>Blueprint 12: Enterprise Network Security Architecture (Networking)</em>
  </p>
  <p align="center">
    <img src="./infographic/Vision_2026_Shared_Infrastructure_Ecosystem_Shared_infra.png" alt="Vision 2026 Shared Infrastructure Ecosystem" width="100%">
    <br><em>Blueprint 13: Vision 2026 Shared Infrastructure Ecosystem</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_DNS_Ecosystem_Blueprint_2026.png" alt="Enterprise DNS Ecosystem Blueprint" width="100%">
    <br><em>Blueprint 14: Enterprise DNS Ecosystem Blueprint (Private Resolution)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Gateway_L7_Traffic_Engine_App_Gateway.png" alt="Cloud Gateway L7 Traffic Engine" width="100%">
    <br><em>Blueprint 15: Cloud Gateway L7 Traffic Engine (Application Gateway)</em>
  </p>

  <hr>

  #### D. Identity, Security and Governance
  <p align="center">
    <img src="./infographic/Cloud_Identity_Architecture_Vision_2026_AAD_EntraID.png" alt="Cloud Identity Architecture" width="100%">
    <br><em>Blueprint 16: Cloud Identity Architecture (Entra ID)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Governance_and_Infrastructure_Vision_RBAC_Subscriptions.png" alt="Cloud Governance and Infrastructure Vision" width="100%">
    <br><em>Blueprint 17: Cloud Governance and Infrastructure Vision (RBAC and Subscriptions)</em>
  </p>
  <p align="center">
    <img src="./infographic/Identity-Driven_Infrastructure_Automation_Overview_OAuth2.png" alt="Identity-Driven Infrastructure Automation" width="100%">
    <br><em>Blueprint 18: Identity-Driven Infrastructure Automation Overview (OAuth 2.0)</em>
  </p>
  <p align="center">
    <img src="./infographic/Multi-Tenant_Identity_Governance_Infographic_AETitle.png" alt="Multi-Tenant Identity Governance" width="100%">
    <br><em>Blueprint 19: Multi-Tenant Identity Governance Infographic (AE Title)</em>
  </p>
  <p align="center">
    <img src="./infographic/Managed_AKS_Cluster_Certificate_Bridge_Workflow.png" alt="Managed AKS Cluster Certificate Bridge" width="100%">
    <br><em>Blueprint 20: Managed AKS Cluster Certificate Bridge Workflow</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Security_Vault_Ecosystem_Architecture_AKV.png" alt="Cloud Security Vault Ecosystem" width="100%">
    <br><em>Blueprint 21: Cloud Security Vault Ecosystem (Key Vault)</em>
  </p>
  <p align="center">
    <img src="./infographic/Identity_Governance_as_Code_Ecosystem_App_users.png" alt="Identity Governance as Code" width="100%">
    <br><em>Blueprint 22: Identity Governance as Code (App-Users)</em>
  </p>
  <p align="center">
    <img src="./infographic/Azure_DevOps_Secure_Infrastructure_Governance_and_Permissions.png" alt="Azure DevOps Secure Infrastructure Governance and Permissions" width="100%">
    <br><em>Blueprint 23: Azure DevOps Secure Infrastructure Governance and Permissions</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Secrets_Vault_Governance_Playbook.png" alt="Cloud Secrets Vault Governance Playbook" width="100%">
    <br><em>Blueprint 24: Cloud Secrets Vault Governance Playbook</em>
  </p>

  <hr>

  #### E. Compute, Data and Hybrid Integration
  <p align="center">
    <img src="./infographic/Enterprise_Container_Orchestration_Blueprint_AKS.png" alt="Enterprise Container Orchestration Blueprint" width="100%">
    <br><em>Blueprint 25: Enterprise Container Orchestration Blueprint (AKS Hub)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Architecture_Vision_2026_App_Service.png" alt="Enterprise Cloud Architecture App Service" width="100%">
    <br><em>Blueprint 26: Enterprise Cloud Architecture (App Service Ecosystem)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Governance_Vision_2026_Azure_Storage.png" alt="Enterprise Cloud Governance Azure Storage" width="100%">
    <br><em>Blueprint 27: Enterprise Cloud Governance (Azure Storage)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Data_Resilience_Strategy_Overview_Azure_Backup.png" alt="Enterprise Data Resilience Strategy" width="100%">
    <br><em>Blueprint 28: Enterprise Data Resilience Strategy (Azure Backup)</em>
  </p>
  <p align="center">
    <img src="./infographic/Hybrid_Connectivity_Engine_Architecture_Integration_Service.png" alt="Hybrid Connectivity Engine Architecture" width="100%">
    <br><em>Blueprint 29: Hybrid Connectivity Engine Architecture (Integration Service)</em>
  </p>

  <hr>

  #### F. IaC Engine and Data Orchestration
  <p align="center">
    <img src="./infographic/Environment_Data_Orchestration_Blueprint_tfvars.png" alt="Environment Data Orchestration Blueprint" width="100%">
    <br><em>Blueprint 30: Environment Data Orchestration Blueprint (.tfvars Engine)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Configuration_Vision_2026_Blueprint_tfvars_detailed.png" alt="Infrastructure Configuration Vision 2026" width="100%">
    <br><em>Blueprint 31: Infrastructure Configuration Vision 2026 (.tfvars Detailed)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Configuration_Vision_2026_Blueprint_tfvars_detailed2.png" alt="Infrastructure Configuration Vision 2026 Flow" width="100%">
    <br><em>Blueprint 32: Infrastructure Configuration Vision 2026 (.tfvars Engine Flow)</em>
  </p>
  <p align="center">
    <img src="./infographic/Guia_Maestra_Archivos_tfvars_detallado.png" alt="Guia Maestra Archivos tfvars" width="100%">
    <br><em>Blueprint 33: Guia Maestra Archivos tfvars detallado (Spanish Edition)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_State_Command_Center_tfstate.png" alt="Infrastructure State Command Center" width="100%">
    <br><em>Blueprint 34: Infrastructure State Command Center (.tfstate Logic)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Infrastructure_Orchestration_Architecture_Terraform_Modules_Composite_vs_Atomic.png" alt="Enterprise Infrastructure Orchestration" width="100%">
    <br><em>Blueprint 35: Enterprise Infrastructure Orchestration (Composite vs Atomic Modules)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Strategy_Comparison_Terraform_Modules_Composite_vs_Atomic.png" alt="Infrastructure Strategy Comparison" width="100%">
    <br><em>Blueprint 36: Infrastructure Strategy Comparison (Composite vs Atomic Modules)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Global_Variable_Architecture_Vision.png" alt="Cloud Infrastructure Global Variable Architecture" width="100%">
    <br><em>Blueprint 37: Cloud Infrastructure Global Variable Architecture Vision</em>
  </p>
  <p align="center">
    <img src="./infographic/Global_Configuration_Pipeline_Variable_Flow.png" alt="Global Configuration Pipeline Variable Flow" width="100%">
    <br><em>Blueprint 38: Global Configuration Pipeline Variable Flow</em>
  </p>
  <p align="center">
    <img src="./infographic/App-Core_Variable_Management_Engine.png" alt="App-Core Variable Management Engine" width="100%">
    <br><em>Blueprint 39: App-Core Variable Management Engine</em>
  </p>
  <p align="center">
    <img src="./infographic/The_Vision_2026_Variable_Engine.png" alt="The Vision 2026 Variable Engine" width="100%">
    <br><em>Blueprint 40: The Vision 2026 Variable Engine</em>
  </p>

  <hr>

  #### G. DevSecOps and Day 2 Operations
  <p align="center">
    <img src="./infographic/Automated_Enterprise_Software_Installation_Workflow_InnoSetup.png" alt="Automated Enterprise Software Installation" width="100%">
    <br><em>Blueprint 41: Automated Enterprise Software Installation Workflow (InnoSetup)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Orchestration_Engine_Azure_DevOps_Pipelines.png" alt="Cloud Infrastructure Orchestration Engine" width="100%">
    <br><em>Blueprint 42: Cloud Infrastructure Orchestration Engine (Azure DevOps Pipelines)</em>
  </p>
  <p align="center">
    <img src="./infographic/Post-Deployment_Infrastructure_Operations_Hierarchy_Day2.png" alt="Post-Deployment Infrastructure Operations Hierarchy" width="100%">
    <br><em>Blueprint 43: Post-Deployment Infrastructure Operations Hierarchy (Day 2)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Pipeline_Lifecycle_Blueprint.png" alt="Cloud Infrastructure Pipeline Lifecycle Blueprint" width="100%">
    <br><em>Blueprint 44: Cloud Infrastructure Pipeline Lifecycle Blueprint</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Pipeline_Logic.png" alt="Cloud Infrastructure Pipeline Logic" width="100%">
    <br><em>Blueprint 45: Cloud Infrastructure Pipeline Logic</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Orchestration_Azure_DevOps_Pipeline_Template_Blueprint.png" alt="Infrastructure Orchestration Azure DevOps Pipeline Template Blueprint" width="100%">
    <br><em>Blueprint 46: Infrastructure Orchestration Azure DevOps Pipeline Template Blueprint</em>
  </p>

  <hr>

  #### H. Future Roadmap and Evolution
  <p align="center">
    <img src="./infographic/Infrastructure_Evolution_Vision_2026_terraform_stacks_module_versioning.png" alt="Infrastructure Evolution Vision 2026" width="100%">
    <br><em>Blueprint 47: Infrastructure Evolution Vision 2026 (Terraform Stacks and Module Versioning)</em>
  </p>
  <p align="center">
    <img src="./infographic/Vision_2026__Enterprise_Infrastructure_Blueprint_terraform_115.png" alt="Vision 2026 Enterprise Infrastructure Blueprint" width="100%">
    <br><em>Blueprint 48: Vision 2026 Enterprise Infrastructure Blueprint (High-Fidelity)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Automation_Roadmap_2026_AI.png" alt="Infrastructure Automation Roadmap 2026 AI" width="100%">
    <br><em>Blueprint 49: Infrastructure Automation Roadmap 2026 (AI-Assisted IaC)</em>
  </p>
  <p align="center">
    <img src="./infographic/Vision_2026_Strategic_Architecture_Roadmap_Evolution.png" alt="Vision 2026 Strategic Architecture Roadmap" width="100%">
    <br><em>Blueprint 50: Vision 2026 Strategic Architecture Roadmap Evolution</em>
  </p>
  <p align="center">
    <img src="./infographic/2026_Enterprise_Architecture_AKS_Modernization_Roadmap.png" alt="2026 Enterprise Architecture AKS Modernization Roadmap" width="100%">
    <br><em>Blueprint 51: 2026 Enterprise Architecture AKS Modernization Roadmap</em>
  </p>
  <p align="center">
    <img src="./infographic/Database_Roadmap_Evolution_and_Architecture_Shift_CosmosDB.png" alt="Database Roadmap Evolution" width="100%">
    <br><em>Blueprint 52: Database Roadmap Evolution and Architecture Shift (Cosmos DB)</em>
  </p>
</details>
<details>
  <summary>🔍 1. Strategic Vision and High-Level Blueprints</summary>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Infrastructure_Blueprint_2026.jpg" alt="Enterprise Cloud Infrastructure Blueprint 2026" width="100%">
    <br><em>Blueprint 1: Vision 2026: The Enterprise Cloud Infrastructure Blueprint</em>
  </p>
  <p align="center">
    <img src="./infographic/Infraestructura_de_Nube_Vision_2026_Spanish.jpg" alt="Infraestructura de Nube Vision 2026 Spanish" width="100%">
    <br><em>Blueprint 2: Infraestructura Cloud Empresarial: Visión 2026 (Spanish Edition)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Vision_2026_Blueprint.png" alt="Cloud Infrastructure Vision 2026 Blueprint" width="100%">
    <br><em>Blueprint 3: Cloud Infrastructure Vision 2026 Blueprint (High-Level)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud%20Infrastructure%20Vision%202026%20Blueprint%20-%20infographic.png" alt="Cloud Infrastructure Vision 2026 Blueprint Infographic" width="100%">
    <br><em>Blueprint 4: Cloud Infrastructure Vision 2026 Blueprint (High-Fidelity)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Infrastructure_Strategy_Blueprint.png" alt="Enterprise Cloud Infrastructure Strategy Blueprint" width="100%">
    <br><em>Blueprint 5: Enterprise Cloud Infrastructure Strategy Blueprint</em>
  </p>
  <p align="center">
    <img src="./infographic/Arquitectura_de_Nube_Empresarial_2026.png" alt="Arquitectura de Nube Empresarial 2026" width="100%">
    <br><em>Blueprint 6: Arquitectura de Nube Empresarial 2026 (Spanish Edition)</em>
  </p>
  <p align="center">
    <img src="./infographic/2026_Enterprise_Cloud_Infrastructure_Blueprint_high-level.png" alt="2026 Enterprise Cloud Infrastructure Blueprint High-Level" width="100%">
    <br><em>Blueprint 7: 2026 Enterprise Cloud Infrastructure Blueprint (High-Level Detailed)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Infrastructure_Blueprint_high-level-detailed.png" alt="Enterprise Cloud Infrastructure Blueprint High-Level Detailed" width="100%">
    <br><em>Blueprint 8: Enterprise Cloud Infrastructure Blueprint (High-Level Deep-Dive)</em>
  </p>
</details>
<details>
  <summary>🏗️ 2. Architectural Anatomy and Low-Level Deep-Dives</summary>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_and_DevSecOps_Blueprint.jpg" alt="Cloud Infrastructure and DevSecOps Blueprint" width="100%">
    <br><em>Blueprint 9: Vision 2026: Enterprise Cloud Infrastructure and DevSecOps Blueprint</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Infrastructure_Technical_Anatomy_low-level-detailed-architecture.png" alt="Enterprise Cloud Infrastructure Technical Anatomy" width="100%">
    <br><em>Blueprint 10: Enterprise Cloud Infrastructure Technical Anatomy (Low-Level)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_and_DevSecOps_Blueprint_low-level-detailed.png" alt="Enterprise Cloud and DevSecOps Blueprint" width="100%">
    <br><em>Blueprint 11: Enterprise Cloud and DevSecOps Blueprint (Low-Level Detailed)</em>
  </p>
</details>
<details>
  <summary>🌐 3. Networking, DNS and Traffic Engineering</summary>
  <p align="center">
    <img src="./infographic/Enterprise_Network_Security_Architecture_Blueprint_Networking.png" alt="Enterprise Network Security Architecture" width="100%">
    <br><em>Blueprint 12: Enterprise Network Security Architecture (Networking)</em>
  </p>
  <p align="center">
    <img src="./infographic/Vision_2026_Shared_Infrastructure_Ecosystem_Shared_infra.png" alt="Vision 2026 Shared Infrastructure Ecosystem" width="100%">
    <br><em>Blueprint 13: Vision 2026 Shared Infrastructure Ecosystem</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_DNS_Ecosystem_Blueprint_2026.png" alt="Enterprise DNS Ecosystem Blueprint" width="100%">
    <br><em>Blueprint 14: Enterprise DNS Ecosystem Blueprint (Private Resolution)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Gateway_L7_Traffic_Engine_App_Gateway.png" alt="Cloud Gateway L7 Traffic Engine" width="100%">
    <br><em>Blueprint 15: Cloud Gateway L7 Traffic Engine (Application Gateway)</em>
  </p>
</details>
<details>
  <summary>🔐 4. Identity, Security and Governance</summary>
  <p align="center">
    <img src="./infographic/Cloud_Identity_Architecture_Vision_2026_AAD_EntraID.png" alt="Cloud Identity Architecture" width="100%">
    <br><em>Blueprint 16: Cloud Identity Architecture (Entra ID)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Governance_and_Infrastructure_Vision_RBAC_Subscriptions.png" alt="Cloud Governance and Infrastructure Vision" width="100%">
    <br><em>Blueprint 17: Cloud Governance and Infrastructure Vision (RBAC and Subscriptions)</em>
  </p>
  <p align="center">
    <img src="./infographic/Identity-Driven_Infrastructure_Automation_Overview_OAuth2.png" alt="Identity-Driven Infrastructure Automation" width="100%">
    <br><em>Blueprint 18: Identity-Driven Infrastructure Automation Overview (OAuth 2.0)</em>
  </p>
  <p align="center">
    <img src="./infographic/Multi-Tenant_Identity_Governance_Infographic_AETitle.png" alt="Multi-Tenant Identity Governance" width="100%">
    <br><em>Blueprint 19: Multi-Tenant Identity Governance Infographic (AE Title)</em>
  </p>
  <p align="center">
    <img src="./infographic/Managed_AKS_Cluster_Certificate_Bridge_Workflow.png" alt="Managed AKS Cluster Certificate Bridge" width="100%">
    <br><em>Blueprint 20: Managed AKS Cluster Certificate Bridge Workflow</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Security_Vault_Ecosystem_Architecture_AKV.png" alt="Cloud Security Vault Ecosystem" width="100%">
    <br><em>Blueprint 21: Cloud Security Vault Ecosystem (Key Vault)</em>
  </p>
  <p align="center">
    <img src="./infographic/Identity_Governance_as_Code_Ecosystem_App_users.png" alt="Identity Governance as Code" width="100%">
    <br><em>Blueprint 22: Identity Governance as Code (App-Users)</em>
  </p>
  <p align="center">
    <img src="./infographic/Azure_DevOps_Secure_Infrastructure_Governance_and_Permissions.png" alt="Azure DevOps Secure Infrastructure Governance and Permissions" width="100%">
    <br><em>Blueprint 23: Azure DevOps Secure Infrastructure Governance and Permissions</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Secrets_Vault_Governance_Playbook.png" alt="Cloud Secrets Vault Governance Playbook" width="100%">
    <br><em>Blueprint 24: Cloud Secrets Vault Governance Playbook</em>
  </p>
</details>
<details>
  <summary>⚡ 5. Compute, Data and Hybrid Integration</summary>
  <p align="center">
    <img src="./infographic/Enterprise_Container_Orchestration_Blueprint_AKS.png" alt="Enterprise Container Orchestration Blueprint" width="100%">
    <br><em>Blueprint 25: Enterprise Container Orchestration Blueprint (AKS Hub)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Architecture_Vision_2026_App_Service.png" alt="Enterprise Cloud Architecture App Service" width="100%">
    <br><em>Blueprint 26: Enterprise Cloud Architecture (App Service Ecosystem)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Cloud_Governance_Vision_2026_Azure_Storage.png" alt="Enterprise Cloud Governance Azure Storage" width="100%">
    <br><em>Blueprint 27: Enterprise Cloud Governance (Azure Storage)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Data_Resilience_Strategy_Overview_Azure_Backup.png" alt="Enterprise Data Resilience Strategy" width="100%">
    <br><em>Blueprint 28: Enterprise Data Resilience Strategy (Azure Backup)</em>
  </p>
  <p align="center">
    <img src="./infographic/Hybrid_Connectivity_Engine_Architecture_Integration_Service.png" alt="Hybrid Connectivity Engine Architecture" width="100%">
    <br><em>Blueprint 29: Hybrid Connectivity Engine Architecture (Integration Service)</em>
  </p>
</details>
<details>
  <summary>⚙️ 6. IaC Engine and Data Orchestration</summary>
  <p align="center">
    <img src="./infographic/Environment_Data_Orchestration_Blueprint_tfvars.png" alt="Environment Data Orchestration Blueprint" width="100%">
    <br><em>Blueprint 30: Environment Data Orchestration Blueprint (.tfvars Engine)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Configuration_Vision_2026_Blueprint_tfvars_detailed.png" alt="Infrastructure Configuration Vision 2026" width="100%">
    <br><em>Blueprint 31: Infrastructure Configuration Vision 2026 (.tfvars Detailed)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Configuration_Vision_2026_Blueprint_tfvars_detailed2.png" alt="Infrastructure Configuration Vision 2026 Flow" width="100%">
    <br><em>Blueprint 32: Infrastructure Configuration Vision 2026 (.tfvars Engine Flow)</em>
  </p>
  <p align="center">
    <img src="./infographic/Guia_Maestra_Archivos_tfvars_detallado.png" alt="Guia Maestra Archivos tfvars" width="100%">
    <br><em>Blueprint 33: Guia Maestra Archivos tfvars detallado (Spanish Edition)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_State_Command_Center_tfstate.png" alt="Infrastructure State Command Center" width="100%">
    <br><em>Blueprint 34: Infrastructure State Command Center (.tfstate Logic)</em>
  </p>
  <p align="center">
    <img src="./infographic/Enterprise_Infrastructure_Orchestration_Architecture_Terraform_Modules_Composite_vs_Atomic.png" alt="Enterprise Infrastructure Orchestration" width="100%">
    <br><em>Blueprint 35: Enterprise Infrastructure Orchestration (Composite vs Atomic Modules)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Strategy_Comparison_Terraform_Modules_Composite_vs_Atomic.png" alt="Infrastructure Strategy Comparison" width="100%">
    <br><em>Blueprint 36: Infrastructure Strategy Comparison (Composite vs Atomic Modules)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Global_Variable_Architecture_Vision.png" alt="Cloud Infrastructure Global Variable Architecture" width="100%">
    <br><em>Blueprint 37: Cloud Infrastructure Global Variable Architecture Vision</em>
  </p>
  <p align="center">
    <img src="./infographic/Global_Configuration_Pipeline_Variable_Flow.png" alt="Global Configuration Pipeline Variable Flow" width="100%">
    <br><em>Blueprint 38: Global Configuration Pipeline Variable Flow</em>
  </p>
  <p align="center">
    <img src="./infographic/App-Core_Variable_Management_Engine.png" alt="App-Core Variable Management Engine" width="100%">
    <br><em>Blueprint 39: App-Core Variable Management Engine</em>
  </p>
  <p align="center">
    <img src="./infographic/The_Vision_2026_Variable_Engine.png" alt="The Vision 2026 Variable Engine" width="100%">
    <br><em>Blueprint 40: The Vision 2026 Variable Engine</em>
  </p>
</details>
<details>
  <summary>🛠️ 7. DevSecOps and Day 2 Operations</summary>
  <p align="center">
    <img src="./infographic/Automated_Enterprise_Software_Installation_Workflow_InnoSetup.png" alt="Automated Enterprise Software Installation" width="100%">
    <br><em>Blueprint 41: Automated Enterprise Software Installation Workflow (InnoSetup)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Orchestration_Engine_Azure_DevOps_Pipelines.png" alt="Cloud Infrastructure Orchestration Engine" width="100%">
    <br><em>Blueprint 42: Cloud Infrastructure Orchestration Engine (Azure DevOps Pipelines)</em>
  </p>
  <p align="center">
    <img src="./infographic/Post-Deployment_Infrastructure_Operations_Hierarchy_Day2.png" alt="Post-Deployment Infrastructure Operations Hierarchy" width="100%">
    <br><em>Blueprint 43: Post-Deployment Infrastructure Operations Hierarchy (Day 2)</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Pipeline_Lifecycle_Blueprint.png" alt="Cloud Infrastructure Pipeline Lifecycle Blueprint" width="100%">
    <br><em>Blueprint 44: Cloud Infrastructure Pipeline Lifecycle Blueprint</em>
  </p>
  <p align="center">
    <img src="./infographic/Cloud_Infrastructure_Pipeline_Logic.png" alt="Cloud Infrastructure Pipeline Logic" width="100%">
    <br><em>Blueprint 45: Cloud Infrastructure Pipeline Logic</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Orchestration_Azure_DevOps_Pipeline_Template_Blueprint.png" alt="Infrastructure Orchestration Azure DevOps Pipeline Template Blueprint" width="100%">
    <br><em>Blueprint 46: Infrastructure Orchestration Azure DevOps Pipeline Template Blueprint</em>
  </p>
</details>
<details>
  <summary>🔮 8. Future Roadmap and Evolution</summary>
  <p align="center">
    <img src="./infographic/Infrastructure_Evolution_Vision_2026_terraform_stacks_module_versioning.png" alt="Infrastructure Evolution Vision 2026" width="100%">
    <br><em>Blueprint 47: Infrastructure Evolution Vision 2026 (Terraform Stacks and Module Versioning)</em>
  </p>
  <p align="center">
    <img src="./infographic/Vision_2026__Enterprise_Infrastructure_Blueprint_terraform_115.png" alt="Vision 2026 Enterprise Infrastructure Blueprint" width="100%">
    <br><em>Blueprint 48: Vision 2026 Enterprise Infrastructure Blueprint (High-Fidelity)</em>
  </p>
  <p align="center">
    <img src="./infographic/Infrastructure_Automation_Roadmap_2026_AI.png" alt="Infrastructure Automation Roadmap 2026 AI" width="100%">
    <br><em>Blueprint 49: Infrastructure Automation Roadmap 2026 (AI-Assisted IaC)</em>
  </p>
  <p align="center">
    <img src="./infographic/Vision_2026_Strategic_Architecture_Roadmap_Evolution.png" alt="Vision 2026 Strategic Architecture Roadmap" width="100%">
    <br><em>Blueprint 50: Vision 2026 Strategic Architecture Roadmap Evolution</em>
  </p>
  <p align="center">
    <img src="./infographic/2026_Enterprise_Architecture_AKS_Modernization_Roadmap.png" alt="2026 Enterprise Architecture AKS Modernization Roadmap" width="100%">
    <br><em>Blueprint 51: 2026 Enterprise Architecture AKS Modernization Roadmap</em>
  </p>
  <p align="center">
    <img src="./infographic/Database_Roadmap_Evolution_and_Architecture_Shift_CosmosDB.png" alt="Database Roadmap Evolution" width="100%">
    <br><em>Blueprint 52: Database Roadmap Evolution and Architecture Shift (Cosmos DB)</em>
  </p>
</details>
</details>

> **Engineering Statement**: This architecture is designed to handle high-volume enterprise workloads with a "DRY-First" approach, where 100% of the infrastructure is managed as software, eliminating configuration drift and enabling rapid regional fan-outs.

> **AI Usage Clarification**: This repository maintains a strict distinction between development and documentation. The **core code base** (Terraform, YAML, Scripts) is 100% **human-crafted**, developed without AI assistants to ensure maximum technical integrity. Subsequent **documentation, visualizations, and video summaries** have been enhanced using AI tools (NotebookLM, Gemini CLI) to provide a high-fidelity architectural experience.

## 2. Strategic Presentations and Video Overviews

This repository includes high-fidelity architectural presentations, video overviews, and audio podcasts designed to provide an immediate visual, structural, and strategic understanding of the Vision 2026 infrastructure. These resources serve as an excellent starting point before diving into the detailed HCL manifests or Markdown documentation.

### 2.1 Master Architectural Summary and Essential Blueprints (Start Here)
- **Target Audience:** Everyone visiting the repository for the first time, including Platform Architects, Security Officers, and Engineering Leads.
- **Overview:** To facilitate immediate onboarding, we have curated an essential "Start Here" library consisting of the master summary and four domain-specific foundation presentations. These documents represent a synthesis of all 52 architectural infographics, providing a comprehensive narrative of the platform's design:
  
  1. **[01] Master Architectural Summary (English / Synthesized)**
     * **Focus:** Overall vision, core patterns, and the integration of all platform pillars.
     * **Key Insights:** Detailed breakdown of the zero-trust perimeter, the DRY variable engine, Hub-and-Spoke network topology, and the AKS compute hub.
     * **Download:** [Master Architectural Summary (PDF Summary)](./slides/01_Master_Architectural_Summary_Azure_DevOps_Blueprint_2026.pdf)
     
  2. **[02] Global Azure Architecture and Services Blueprint (English)**
     * **Focus:** Production service placement, virtual networks, and inter-service connectivity.
     * **Key Insights:** Explains the routing logic of private endpoints, region-to-region geo-replication, and high-availability configuration for critical PaaS databases.
     * **Download:** [Global Azure Architecture Blueprint (PDF)](./slides/02_Azure_Architecture_Platform_Vision_2026_Blueprint.pdf)
     
  3. **[03] Cloud Infrastructure Landing Zone Baseline (English)**
     * **Focus:** Network topology, route tables, subnets, and landing zone foundations.
     * **Key Insights:** Provides step-by-step schematics for setting up the Shared-Infra virtual network, configuring firewalls, and establishing secure spoke-to-spoke peering.
     * **Download:** [Cloud Infrastructure Baseline Blueprint (PDF)](./slides/03_Vision_2026_Cloud_Infrastructure_Baseline_Blueprint.pdf)
     
  4. **[04] Enterprise Cloud Infrastructure Overview (Spanish Edition)**
     * **Focus:** Spanish translation and localized guide for the strategic vision and governance principles.
     * **Key Insights:** Clear explanations of the carbon-aware region codes (e.g., `ne` and `we`), the shadow infrastructure `d` prefix naming rule, and Entra ID RBAC matrix.
     * **Download:** [Enterprise Cloud Infrastructure Overview (PDF)](./slides/04_Enterprise_Cloud_Infrastructure_2026_Spanish_Overview.pdf)
     
  5. **[05] Azure Engineering and Platform Blueprint (Spanish Edition)**
     * **Focus:** Detailed Spanish technical blueprint for SRE and Platform Engineers.
     * **Key Insights:** Real-world configuration guidelines, HCL module hierarchies, and step-by-step execution pipelines using Azure DevOps.
     * **Download:** [Azure Engineering Platform Blueprint (PDF)](./slides/05_Azure_2026_Engineering_Blueprint_Spanish.pdf)

### 2.2 AI-Generated Video Summaries (NotebookLM)
These high-fidelity videos provide a comprehensive audio-visual walkthrough of the entire project documentation (README and `docs/`). They are ideal for quick onboarding, offering a narrated dialogue that synthesizes the complex architectural patterns into an accessible, interactive format.

#### 2.2.1 Core Architecture and Strategy
- **Master Project Overview (English):** [01_Vision_2026_Core_Architecture_Blueprint.mp4](./videos/01_Vision_2026_Core_Architecture_Blueprint.mp4) &nbsp;|&nbsp; [YouTube (07:16)](https://www.youtube.com/watch?v=2U952qD5nEI) (Primary) — Summarizes the global vision, identity strategy, and infrastructure lifecycle rules.
- **Cloud Infrastructure Baseline (English):** [02_Vision_2026_Cloud_Blueprint_English.mp4](./videos/02_Vision_2026_Cloud_Blueprint_English.mp4) &nbsp;|&nbsp; [YouTube (07:31)](https://www.youtube.com/watch?v=P59Efi8kaBg) — Focuses on the low-level virtual network foundations and Hub-and-Spoke connectivity.
- **Alternative Blueprint Summary (English):** [03_Vision_2026_Cloud_Blueprint_Alternative_Summary.mp4](./videos/03_Vision_2026_Cloud_Blueprint_Alternative_Summary.mp4) &nbsp;|&nbsp; [YouTube (07:32)](https://www.youtube.com/watch?v=MnbGP-SfBe8) — A complementary overview of the landing zone layout and deployment steps.
- **Master Project Overview (Español):** [04_Vision_2026_Azure_Terraform_Spanish.mp4](./videos/04_Vision_2026_Azure_Terraform_Spanish.mp4) &nbsp;|&nbsp; [YouTube (07:02)](https://www.youtube.com/watch?v=g_jy7WNAVEQ) (Primary) — Spanish-narrated walkthrough of the overall infrastructure and deployment logic.
- **Cloud Arch Overview (Español):** [05_Vision_2026_Cloud_Arch_Spanish.mp4](./videos/05_Vision_2026_Cloud_Arch_Spanish.mp4) &nbsp;|&nbsp; [YouTube (07:09)](https://www.youtube.com/watch?v=aVNXwLztvi0) — Explains the virtual network structures and resource group layout in Spanish.
- **Enterprise Cloud Vision (Español):** [06_Cloud_Enterprise_Vision_2026_Spanish.mp4](./videos/06_Cloud_Enterprise_Vision_2026_Spanish.mp4) &nbsp;|&nbsp; [YouTube (07:02)](https://www.youtube.com/watch?v=UbTDLGgDNQ8) — Local perspective on zero-trust identity and the `d` prefix naming convention.
- **App-Core and App-Catalog Orchestration (English):** [07_Vision_2026_AppCore_AppCatalog.mp4](./videos/07_Vision_2026_AppCore_AppCatalog.mp4) &nbsp;|&nbsp; [YouTube (08:19)](https://www.youtube.com/watch?v=QjxZRPTOY5k) — Deep dive into the App Service ecosystem, MongoDB Atlas integration, and internal routing.
- **App-Core and App-Catalog Orchestration (Español):** [08_Vision_2026_AppCore_AppCatalog_Spanish.mp4](./videos/08_Vision_2026_AppCore_AppCatalog_Spanish.mp4) &nbsp;|&nbsp; [YouTube (07:00)](https://www.youtube.com/watch?v=X31v_z6bsN8) — Spanish deep dive into App Service provisioning and the service registry.

#### 2.2.2 Identity and Security (Zero-Trust)
- **Identity Automation (English):** [09_AppUsers_Identity_Automation.mp4](./videos/09_AppUsers_Identity_Automation.mp4) &nbsp;|&nbsp; [YouTube (07:37)](https://www.youtube.com/watch?v=m5udFEiPd7M) — Walks through YAML-driven user group management and RBAC mapping in Entra ID.
- **Identidad Zero-Trust (Español):** [10_Identidad_ZeroTrust_Spanish.mp4](./videos/10_Identidad_ZeroTrust_Spanish.mp4) &nbsp;|&nbsp; [YouTube (08:05)](https://www.youtube.com/watch?v=XGBxsV1wh0s) — Spanish guide on managed identities (MSI), Key Vault trust models, and OIDC Workload Identity.

#### 2.2.3 Infrastructure Engine and tfvars
- **Demystifying tfvars (English):** [11_Demystifying_tfvars_Logic_Engine.mp4](./videos/11_Demystifying_tfvars_Logic_Engine.mp4) &nbsp;|&nbsp; [YouTube (07:45)](https://www.youtube.com/watch?v=WzlZlkY3FqA) — Explains how HCL local blocks process environmental variables deterministically.
- **Archivos tfvars (Español):** [12_Archivos_tfvars_Vision_2026_Spanish.mp4](./videos/12_Archivos_tfvars_Vision_2026_Spanish.mp4) &nbsp;|&nbsp; [YouTube (08:24)](https://www.youtube.com/watch?v=MuaPvneY7X0) — Spanish narration of the variable transformation engine and global configuration flow.

#### 2.2.4 MLOps and Advanced Compute
- **Secure MLOps (English):** [13_Vision_2026_Secure_MLOps_Inference.mp4](./videos/13_Vision_2026_Secure_MLOps_Inference.mp4) &nbsp;|&nbsp; [YouTube (08:23)](https://www.youtube.com/watch?v=RsCyG77uAGI) — Details the deployment of AKS specialized node pools for running secure machine learning workloads.
- **MLOps Empresarial (Español):** [14_Vision_2026_MLOps_Empresarial_Spanish.mp4](./videos/14_Vision_2026_MLOps_Empresarial_Spanish.mp4) &nbsp;|&nbsp; [YouTube (08:13)](https://www.youtube.com/watch?v=imCp2H--Ufc) — Spanish guide on Kubernetes pods, specialized pools, and GPU-enabled nodes.

#### 2.2.5 Networking and DNS
- **Networking and DNS (English):** [15_Vision_2026_Terraform_Networking_DNS.mp4](./videos/15_Vision_2026_Terraform_Networking_DNS.mp4) &nbsp;|&nbsp; [YouTube (08:50)](https://www.youtube.com/watch?v=jp6Ia6hR0yo) — Coherent summary of private DNS resolution and traffic flow through Application Gateway.
- **Networking y DNS (Español):** [16_Vision_2026_Terraform_Networking_DNS_Spanish.mp4](./videos/16_Vision_2026_Terraform_Networking_DNS_Spanish.mp4) &nbsp;|&nbsp; [YouTube (08:44)](https://www.youtube.com/watch?v=wy15hvlDlO0) — Spanish explanation of L7 traffic routing, private link zones, and firewall rules.
- **DNS Module IaC (English):** [17_Enterprise_Cloud_IaC_DNS_Top_Level_Domain_Module.mp4](./videos/17_Enterprise_Cloud_IaC_DNS_Top_Level_Domain_Module.mp4) &nbsp;|&nbsp; [YouTube (07:34)](https://www.youtube.com/watch?v=dPTQOqUwtbI) — Technical overview of decoupling DNS zone administration into a separate Terraform module.
- **Desacoplamiento DNS (Español):** [18_Desacoplando_el_Modulo_DNS_Top_Level_Domain_Spanish.mp4](./videos/18_Desacoplando_el_Modulo_DNS_Top_Level_Domain_Spanish.mp4) &nbsp;|&nbsp; [YouTube (06:36)](https://www.youtube.com/watch?v=HHDl0FgnQf4) — Spanish breakdown of delegating DNS zone management and referential attribute linking.

#### 2.2.6 Hybrid Integration and Legacy Connectivity
- **Integration Service (English):** [19_Integration_Service_Guide.mp4](./videos/19_Integration_Service_Guide.mp4) &nbsp;|&nbsp; [YouTube (06:09)](https://www.youtube.com/watch?v=kjih7kr9Kb8) — Guides the setup of Hybrid Integration Service and AppLink secure tunnels.
- **Integration Service (Español):** [20_Integration_Service_Guide_Spanish.mp4](./videos/20_Integration_Service_Guide_Spanish.mp4) &nbsp;|&nbsp; [YouTube (08:39)](https://www.youtube.com/watch?v=XawbIOpykZ8) — Spanish guide to legacy connectivity patterns and hybrid signaling.

### 2.3 Vision 2026 Architectural Executive Summary
- **Target Audience:** C-Level Executives, Engineering Directors, and Lead Cloud Architects.
- **Content:** A highly visual, strategic overview of the platform. It covers the core design principles (Zero-Trust Identity, IaC Sovereignty), high-level Hub and Spoke networking topography, global traffic engineering, and the roadmap for AI-ready infrastructure.
- **Downloads:** [PPTX Format (Animated/Editable)](./slides/06_Vision_2026_Architectural_Executive_Summary.pptx) | [PDF Format (Static/Viewable)](./slides/06_Vision_2026_Architectural_Executive_Summary.pdf)

### 2.4 Vision 2026 Technical Engineering Patterns
- **Target Audience:** Platform Engineers, DevOps Specialists, SREs, and Security Architects.
- **Content:** An exhaustive, schematic breakdown of the engineering machinery. It details the custom "DRY Logic Engine", Tier Parity matrices (ENG vs PRO), strict CI/CD lifecycle pipelines, and the internal dependency flow of Terraform composite modules.
- **Downloads:** [PPTX Format (Animated/Editable)](./slides/07_Vision_2026_Technical_Engineering_Patterns.pptx) | [PDF Format (Static/Viewable)](./slides/07_Vision_2026_Technical_Engineering_Patterns.pdf)

### 2.5 NotebookLM Technical Deep Dives
These high-fidelity technical presentations provide granular deep dives into specific architectural domains, complementing the primary documentation.
- **Core Architecture:** [08_Enterprise_Cloud_Blueprint_AppCore_AppCatalog.pdf](./slides/08_Enterprise_Cloud_Blueprint_AppCore_AppCatalog.pdf) — Core App Service and database configuration.
- **Identity:** [09_Enterprise_Identity_Governance_GitOps.pdf](./slides/09_Enterprise_Identity_Governance_GitOps.pdf) — Entra ID groups and zero-trust permissions.
- **Core Logic (tfvars):** [10_The_Deterministic_Engine_tfvars_Logic.pdf](./slides/10_The_Deterministic_Engine_tfvars_Logic.pdf) — Understanding the local-based HCL variable engine.
- **Core Logic (Engine):** [11_Vision_2026_Infrastructure_Engine_Architecture.pdf](./slides/11_Vision_2026_Infrastructure_Engine_Architecture.pdf) — Blueprint of the infrastructure orchestration logic.
- **MLOps:** [12_Vision_2026_Secure_MLOps_Inference_Blueprint.pdf](./slides/12_Vision_2026_Secure_MLOps_Inference_Blueprint.pdf) — Specialized compute cluster setup for machine learning workloads.
- **Networking (DNS):** [13_Networking_DNS_Dynamic_Infrastructure_Blueprint.pdf](./slides/13_Networking_DNS_Dynamic_Infrastructure_Blueprint.pdf) — Dynamic resolution and virtual networks.
- **Networking (Decoupling):** [14_Decoupled_Foundation_DNS_Top_Level_Domain_Module.pdf](./slides/14_Decoupled_Foundation_DNS_Top_Level_Domain_Module.pdf) — Splitting top-level DNS modules from spoke VNets.
- **Hybrid Integration:** [15_Integration_Service_Universal_Connector_Architecture_Blueprint.pdf](./slides/15_Integration_Service_Universal_Connector_Architecture_Blueprint.pdf) — Hybrid landing zone infrastructure and AppLink tunnels.
- **Infrastructure DNA (Español):** [16_Infrastructure_DNA_Blueprint_Spanish.pdf](./slides/16_Infrastructure_DNA_Blueprint_Spanish.pdf) — Spanish localization of core Terraform module dependency patterns.

### 2.6 AI-Generated Audio Podcasts (NotebookLM)
These audio summaries provide deep-dive verbal discussions of the architecture, key decisions, and principles behind the Vision 2026 blueprint. They are optimized for platform engineers, SREs, and architects who prefer audio-based learning.

- **Infrastructure Baseline (English):** [01_Engineering_the_Vision_2026_Infrastructure_Baseline.m4a](./audio/01_Engineering_the_Vision_2026_Infrastructure_Baseline.m4a) &nbsp;|&nbsp; [YouTube (46:27)](https://www.youtube.com/watch?v=-xpgPfUjr-A) (Primary) — Dynamic discussion of region-specific setups, Hub-and-Spoke networks, and security perimeters.
- **Azure Terraform Blueprint (English):** [02_Vision_2026_Azure_Terraform_Blueprint.m4a](./audio/02_Vision_2026_Azure_Terraform_Blueprint.m4a) &nbsp;|&nbsp; [YouTube (53:35)](https://www.youtube.com/watch?v=gPme_wes-PY) — Detailed breakdown of variable files, DRY composition, and AKS compute.
- **Sovereign Infrastructure and Security (Español):** [03_Infraestructura_soberana_y_seguridad_sin_contrasenas_Spanish.m4a](./audio/03_Infraestructura_soberana_y_seguridad_sin_contrasenas_Spanish.m4a) &nbsp;|&nbsp; [YouTube (30:57)](https://www.youtube.com/watch?v=qHasaUQdnto) (Spanish Edition, Primary) — Localized discussion of zero-trust identity, Key Vault RBAC, and OIDC workloads.
- **ClickOps and Passwordless IaC (Español):** [04_Azure_Terraform_2026_sin_contrasenas_ni_ClickOps_Spanish.m4a](./audio/04_Azure_Terraform_2026_sin_contrasenas_ni_ClickOps_Spanish.m4a) &nbsp;|&nbsp; [YouTube (21:01)](https://www.youtube.com/watch?v=lhuAUrig8jI) (Spanish Edition) — Discussion focused on eliminating portal manual changes and deploying exclusively via pipelines.

### 2.7 YouTube Video Walkthroughs and Podcasts

Official video walkthroughs, deep-dive podcasts, and architectural presentations produced for this repository are published on YouTube at [**@nubenetes**](https://www.youtube.com/@nubenetes).

#### 2.7.1 Spanish (Original Audio)

<details>
<summary><strong>Spanish Video Walkthroughs and Podcasts (18 Videos)</strong></summary>
<br>

**1. 04. Vision 2026 Azure Terraform (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=g_jy7WNAVEQ](https://www.youtube.com/watch?v=g_jy7WNAVEQ)
- ⏱️ **Duration**: 07:02
- 📝 **Full Description**:
> 🛠️ Módulo 04: Automatización de Azure Terraform con Azure DevOps (Español)
>
> Cómo ejecutar Terraform de forma 100% automatizada en Azure DevOps sin recurrir a ClickOps ni claves estáticas.
>
> 📌 Aspectos Clave:
> • Configuración de Service Connections basadas en Workload Identity Federation (OIDC).
> • Ejecución segura de `terraform plan` y `terraform apply` con puertas de aprobación.
> • Almacenamiento seguro del estado en Azure Blob Storage con encriptación.
>
> 🔗 Repositorio GitHub:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 7:02
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**2. 04. Vision 2026 Azure Terraform - Edición Extendida (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=FtoFbOXSTaM](https://www.youtube.com/watch?v=FtoFbOXSTaM)
- ⏱️ **Duration**: 07:02
- 📝 **Full Description**:
> 🛠️ Módulo 04 (Edición Extendida): Azure Terraform sin ClickOps en Azure DevOps
>
> Guía extendida sobre cómo implementar pipelines de Terraform 100% automatizados en Azure DevOps con máxima seguridad.
>
> 📌 Temas Clave:
> • Conexión federada de Azure DevOps con Azure AD mediante OIDC sin secretos.
> • Bloqueo estricto del estado de Terraform en Azure Storage con Private Endpoints.
> • Aprobaciones manuales y validación estática con `tflint` y `checkov`.
>
> 🔗 Repositorio GitHub:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 7:02
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**3. 05. Vision 2026 Cloud Arch (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=aVNXwLztvi0](https://www.youtube.com/watch?v=aVNXwLztvi0)
- ⏱️ **Duration**: 07:09
- 📝 **Full Description**:
> ☁️ Módulo 05: Fundamentos de Arquitectura Cloud Vision 2026 (Español)
>
> Revisión técnica de los bloques fundamentales de cómputo, almacenamiento y seguridad en Azure.
>
> 📌 Temas de la Sesión:
> • Jerarquía de suscripciones y grupos de administración.
> • Patrones de alta disponibilidad zonal y geográfica.
> • Integración nativa con pipelines de Azure DevOps.
>
> 🔗 Código Fuente:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 7:09
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**4. 06. Cloud Enterprise Vision 2026 (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=UbTDLGgDNQ8](https://www.youtube.com/watch?v=UbTDLGgDNQ8)
- ⏱️ **Duration**: 07:02
- 📝 **Full Description**:
> ☁️ Módulo 06: Arquitectura Empresarial Cloud Vision 2026 (Español)
>
> Visión estratégica de la plataforma cloud empresarial: soberanía, automatización completa y gobernanza sin fricción.
>
> 📌 Puntos Clave:
> • Los pilares de la arquitectura cloud de próxima generación.
> • Reducción radical del Time-to-Market mediante Infraestructura como Código.
> • Estrategias de cumplimiento normativo y resiliencia ante desastres.
>
> 🔗 Repositorio:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 7:02
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**5. 08. Vision 2026 AppCore y AppCatalog (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=X31v_z6bsN8](https://www.youtube.com/watch?v=X31v_z6bsN8)
- ⏱️ **Duration**: 07:00
- 📝 **Full Description**:
> 📦 Módulo 08: AppCore y AppCatalog en Azure Terraform (Español)
>
> Diseño de un catálogo de aplicaciones desacoplado y gobernado para equipos de desarrollo en la nube.
>
> 📌 Contenido:
> • Separación de infraestructura base (Core) vs componentes de aplicación (App).
> • Creación de plantillas de autoservicio para desarrolladores.
> • Automatización del ciclo de vida de recursos con Azure DevOps Pipelines.
>
> 🔗 Repositorio GitHub:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 7:00
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**6. 10. Identidad Zero Trust (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=XGBxsV1wh0s](https://www.youtube.com/watch?v=XGBxsV1wh0s)
- ⏱️ **Duration**: 08:05
- 📝 **Full Description**:
> 🛡️ Módulo 10: Implementación de Identidad Zero Trust en Azure (Español)
>
> Cómo construir una arquitectura de identidad moderna basada en el principio de mínimo privilegio en Microsoft Entra ID y Azure.
>
> 📌 Temas Clave:
> • Autenticación federada sin contraseñas (OIDC / Workload Identity).
> • Asignación granular de RBAC mediante código declarativo en Terraform.
> • Eliminación de secretos estáticos y credenciales de larga duración en CI/CD.
>
> 🔗 Repositorio GitHub:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 8:05
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**7. 12. Archivos tfvars y Motor Lógico (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=MuaPvneY7X0](https://www.youtube.com/watch?v=MuaPvneY7X0)
- ⏱️ **Duration**: 08:24
- 📝 **Full Description**:
> ⚙️ Módulo 12: Dominando los Archivos tfvars y el Motor Lógico de Terraform
>
> Análisis profundo de la gestión dinámica de variables y parametrización en arquitecturas complejas de Terraform.
>
> 📌 Contenido:
> • Estructuración modular de tfvars por entorno (dev, stage, prod).
> • Validación de esquemas y tipos de variables en Terraform 1.5+.
> • Prevención de errores de configuración y configuración reproducible.
>
> 🔗 Repositorio:
> • GitHub: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 8:24
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**8. 14. MLOps Empresarial e Inferencia Segura (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=imCp2H--Ufc](https://www.youtube.com/watch?v=imCp2H--Ufc)
- ⏱️ **Duration**: 08:13
- 📝 **Full Description**:
> 🤖 Módulo 14: Arquitectura MLOps Empresarial y Despliegue de Inferencia Segura
>
> Cómo aprovisionar plataformas de Machine Learning seguras y gobernadas en Azure mediante Terraform.
>
> 📌 Puntos Clave:
> • Aprovisionamiento de Azure Machine Learning Workspaces e inferencia privada.
> • Seguridad perimetral con Private Endpoints y deshabilitación de accesos públicos.
> • Integración con Azure Key Vault y Storage Accounts cifrados.
>
> 🔗 Código Fuente:
> • Repositorio GitHub: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 8:13
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**9. 16. Terraform Networking y DNS Corporativo (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=wy15hvlDlO0](https://www.youtube.com/watch?v=wy15hvlDlO0)
- ⏱️ **Duration**: 08:44
- 📝 **Full Description**:
> 🌐 Módulo 16: Redes y DNS Corporativo con Terraform en Azure (Español)
>
> Explicación técnica detallada de la capa de conectividad y resolución DNS implementada para la arquitectura Vision 2026.
>
> 📌 Temas Tratados:
> • Creación automatizada de redes virtuales, subredes y delegaciones.
> • Vinculación de Zonas Privadas DNS a través de módulos reusables.
> • Prevención de solapamiento de CIDRs y enrutamiento hacia firewalls perimetrales.
>
> 🔗 Repositorio del Proyecto:
> • GitHub: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 8:44
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**10. 18. Desacoplando el Módulo DNS Top-Level Domain (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=HHDl0FgnQf4](https://www.youtube.com/watch?v=HHDl0FgnQf4)
- ⏱️ **Duration**: 06:36
- 📝 **Full Description**:
> 🏛️ Módulo 18: Desacoplando el Módulo DNS Top-Level Domain (TLD) en Azure Terraform
>
> En esta sesión de la serie Vision 2026, exploramos el desacoplamiento arquitectónico de las zonas DNS privadas y públicas en entornos corporativos multi-suscripción de Microsoft Azure.
>
> 📌 Puntos Clave:
> • Estrategias de aislamiento para zonas DNS privadas corporativas.
> • Modularización y desacoplamiento en Terraform para prevenir bloqueos de despliegue.
> • Automatización de registros DNS y vinculación de redes virtuales (VNet Links).
> • Patrones de gobernanza para arquitecturas Hub-and-Spoke enterprise.
>
> 🔗 Código Fuente:
> • Repositorio GitHub: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 6:36
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**11. 20. Guía de Servicios de Integración (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=XawbIOpykZ8](https://www.youtube.com/watch?v=XawbIOpykZ8)
- ⏱️ **Duration**: 08:39
- 📝 **Full Description**:
> 📘 Módulo 20: Guía de Servicios de Integración en Azure Terraform (Español)
>
> Guía paso a paso sobre el diseño e implementación de servicios de integración corporativos en Azure mediante Infraestructura como Código (IaC).
>
> 📌 Contenido de la Sesión:
> • Orquestación de servicios de integración en topologías multi-tier.
> • Estandarización de módulos y automatización en Azure DevOps.
> • Prácticas recomendadas de seguridad, RBAC e identidades administradas.
>
> 🔗 Repositorio del Proyecto:
> • GitHub: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 8:39
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**12. Gobernanza IaC: Code-as-Docs con Azure, Jira, Confluence y Agentes de IA**
- 🔗 **Link**: [https://www.youtube.com/watch?v=yFXzKT0t5bg](https://www.youtube.com/watch?v=yFXzKT0t5bg)
- ⏱️ **Duration**: 08:30
- 📝 **Full Description**:
> 📊 Gobernanza IaC: Code-as-Docs con Azure, Jira, Confluence y Agentes de IA
>
> Estrategia corporativa innovadora para integrar la gobernanza de Infraestructura como Código con herramientas de gestión empresarial (Jira, Confluence) potenciada por Agentes Autónomos de IA.
>
> Este video analiza una innovadora estrategia corporativa para gestionar Infraestructura como Código (IaC) en entornos Azure mediante la integración de Jira, Confluence y GitHub. La propuesta principal consiste en transformar a Confluence en la fuente de la verdad, permitiendo que modificaciones en tablas documentales disparen automáticamente despliegues de Terraform a través de GitHub Actions. El análisis destaca el papel disruptivo de la Inteligencia Artificial, específicamente GitHub Copilot y Atlassian Rovo, para democratizar la gestión técnica mediante comandos en lenguaje natural. No obstante, se advierten riesgos significativos sobre la pérdida de inmutabilidad y la seguridad si se abandonan las prácticas tradicionales de GitOps. Finalmente, el texto recomienda un modelo de flujo en cascada que preserve la gobernanza de Jira Service Management mientras se aprovecha la agilidad de la automatización moderna.
>
> 📌 Puntos de Innovación:
> • Generación automática de documentación técnica (Code-as-Docs) desde módulos Terraform.
> • Trazabilidad bidireccional entre cambios de infraestructura y tickets de Jira.
> • Auditoría continua de cumplimiento normativo mediante agentes inteligentes.
>
> 🔗 Repositorio de Referencia:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 8:30
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**13. Podcast: Infraestructura Soberana y Seguridad sin Contraseñas**
- 🔗 **Link**: [https://www.youtube.com/watch?v=qHasaUQdnto](https://www.youtube.com/watch?v=qHasaUQdnto)
- ⏱️ **Duration**: 30:57
- 📝 **Full Description**:
> 🎙️ Podcast: Terraform en Azure con Azure DevOps – Infraestructura Soberana y Seguridad sin Contraseñas
>
> Análisis a fondo sobre soberanía digital, seguridad sin contraseñas y gobernanza de infraestructura en la nube de Microsoft Azure.
>
> 📌 Temas del Podcast:
> • ¿Qué significa construir una infraestructura cloud verdaderamente soberana?
> • Eliminación total de Service Principals con secretos estáticos en Azure DevOps.
> • Aislamiento criptográfico y gobernanza del ciclo de vida de llaves con Azure Key Vault.
>
> 🔗 Código Fuente:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 30:57
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**14. Podcast: Azure Terraform sin Contraseñas ni ClickOps**
- 🔗 **Link**: [https://www.youtube.com/watch?v=lhuAUrig8jI](https://www.youtube.com/watch?v=lhuAUrig8jI)
- ⏱️ **Duration**: 21:01
- 📝 **Full Description**:
> 🎙️ Podcast: Terraform en Azure con Azure DevOps – Cero ClickOps y Automatización Radical
>
> Debate técnico sobre cómo erradicar los cambios manuales en el portal de Azure y establecer una disciplina absoluta de Infraestructura como Código.
>
> 📌 Puntos de Discusión:
> • Los peligros del ClickOps en entornos corporativos regulados.
> • Cómo diseñar una cultura de despliegue donde el código es la única fuente de verdad.
> • Patrones de rollback y recuperación ante incidentes de infraestructura.
>
> 🔗 Repositorio del Proyecto:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duración: 21:01
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**15. Short: La arquitectura de Terraform que desafía a HashiCorp (Español)**
- 🔗 **Link**: [https://www.youtube.com/shorts/DfrhzjHP-5k](https://www.youtube.com/shorts/DfrhzjHP-5k)
- ⏱️ **Duration**: 00:59
- 📝 **Full Description**:
> 🚀 Short: La arquitectura de Terraform que desafía a HashiCorp (Español)
>
> Cómo diseñar una infraestructura empresarial en Microsoft Azure 100% como código (IaC) y sin ClickOps, fundamentada en Zero-Trust, aislamiento de entornos con GitFlow y orquestación determinista.
>
> 🎙️ Sobre el Audio:
> • Formato: Multi-idioma con origen y locución base original en Español 🇪🇸.
> • Síntesis inteligente generada a partir de la documentación técnica y arquitectónica oficial del proyecto.
>
> 📌 Aspectos Clave de la Arquitectura:
> • 🔐 Zero-Trust & Secretless CI/CD: Autenticación federada mediante OIDC (Workload Identity) y Managed Identities, eliminando contraseñas estáticas y secretos de larga duración.
> • 🌐 Topología Hub-and-Spoke: Segmentación estricta de red empresarial, resolución privada de DNS e inspección L7 con Azure Application Gateway WAF v2.
> • 💡 Aislamiento de Entornos con GitFlow: Automatización de nomenclatura (prefijo 'd' en develop para el laboratorio de IaC vs nombres limpios en main para Producción) sobre suscripciones de Azure independientes.
> • ⚡ Cómputo Elástico y Microservicios: Despliegue modular de Azure App Services y clusters AKS preparados para cargas de producción e inferencia MLOps.
> • 🔄 Pipelines Multi-Etapa en Azure DevOps: Ciclo de vida determinista (plan/apply) con puertas de aprobación manual, escaneo estático (Checkov, Trivy) y aislamiento de estado (tfstate).
> • 🤖 Evolución Agentic: De la infraestructura probada en producción al nuevo patrón de arquitectura y modernización generada por agentes de Inteligencia Artificial.
>
> 🔗 Repositorios en GitHub:
> • Repositorio Principal (Validado en Entornos Reales): https://github.com/nubenetes/terraform-azure-devops
> • Repositorio Agentic (PoC y Modernización v2.0 con IA): https://github.com/nubenetes/terraform-azure-devops-agentic
>
> ⏱️ Duración: 00:59
> #Shorts #Terraform #Azure #AzureDevOps #DevSecOps #CloudArchitecture #Kubernetes #AKS #ZeroTrust #PlatformEngineering #IaC #NotebookLM #AgenticAI #CloudEngineering #Español #AudioEspañol

**16. Video Overview: Arquitectura Zero-Trust en Azure con OAuth2 y OIDC (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=sgjOcxaWlOI](https://www.youtube.com/watch?v=sgjOcxaWlOI)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/sgjOcxaWlOI/edit](https://studio.youtube.com/video/sgjOcxaWlOI/edit)
- ⏱️ **Duration**: 05:39
- 📝 **Full Description**:
> 🛡️ Video Overview: Arquitectura Zero-Trust en Azure - Identidad como Perímetro con OAuth2 y OIDC (Español)
>
> Análisis visual y arquitectónico sobre el modelo de gobernanza Zero-Trust en Microsoft Azure, donde la identidad sustituye a la red física como el perímetro principal de seguridad.
>
> 🎙️ Sobre el Audio y Presentación:
> • Formato: Video Overview con diapositivas animadas y locución en Español 🇪🇸.
> • Basado en la arquitectura oficial de los repositorios terraform-azure-devops y terraform-azure-devops-agentic.
>
> 📌 Pilares Arquitectónicos:
> • 🔐 Identidad como Perímetro Primario: Sustitución de firewalls estáticos por validación continua de identidad mediante Microsoft Entra ID.
> • 🔄 Flujos OAuth2 y OIDC: Autenticación federada sin secretos (Workload Identity) para pipelines de Azure DevOps y clusters AKS.
> • 🔑 App Registrations Multi-Tenant: Patrón de pre-autorización para Single Page Applications (SPA) y APIs backend con scopes delegados y roles de aplicación.
> • ⚡ Erradicación de ClickOps: Despliegue determinista 100 por ciento como código (IaC) con Terraform.
>
> 🔗 Repositorios en GitHub:
> • Repositorio Principal: https://github.com/nubenetes/terraform-azure-devops
> • Repositorio Agentic: https://github.com/nubenetes/terraform-azure-devops-agentic
> • Documentación Entra ID & OAuth2: https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/321-MICROSOFT_ENTRA_ID_INTEGRATION.md
>
> ⏱️ Duración: 05:39
> #Terraform #Azure #ZeroTrust #OAuth2 #OIDC #AzureDevOps #DevSecOps #CloudArchitecture #KeyVault #PlatformEngineering #Español

**17. Video Overview: Azure Terraform 2026 - Eliminación de Secretos en CLI con Key Vault (Español)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=MoXkLow-asc](https://www.youtube.com/watch?v=MoXkLow-asc)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/MoXkLow-asc/edit](https://studio.youtube.com/video/MoXkLow-asc/edit)
- ⏱️ **Duration**: 06:19
- 📝 **Full Description**:
> 🔐 Video Overview: Azure Terraform 2026 - Eliminación de Secretos en CLI con Key Vault y Zero Trust (Español)
>
> Cómo diseñar e implementar una arquitectura de infraestructura como código (IaC) en Azure donde jamás se expongan secretos en texto plano en la CLI ni en variables de entorno.
>
> 🎙️ Sobre el Audio y Presentación:
> • Formato: Video Overview visual e interactivo en Español 🇪🇸.
> • Estudio profundo sobre gobierno de identidades y ciclo de vida de claves criptográficas.
>
> 📌 Temas Clave Tratados:
> • 🚫 Cero Secretos en CLI: Eliminación total de contraseñas de Service Principals en scripts de despliegue y consolas de ingeniería.
> • 🏛️ Azure Key Vault RBAC: Gobierno de secretos y certificados con control de acceso basado en roles sin access policies obsoletas.
> • 🤝 Managed Identities y OBO: Identidades administradas asignadas por el usuario para Application Gateway y flujo On-Behalf-Of para servicios de backend.
> • 🤖 Automatización y Modernización: Transición desde IaC tradicional hacia la orquestación autónoma impulsada por agentes de IA.
>
> 🔗 Repositorios en GitHub:
> • Repositorio Principal: https://github.com/nubenetes/terraform-azure-devops
> • Repositorio Agentic: https://github.com/nubenetes/terraform-azure-devops-agentic
> • Arquitectura de Confianza Key Vault: https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/323-KEY_VAULT_TRUST_ARCHITECTURE.md
>
> ⏱️ Duración: 06:19
> #Terraform #Azure #KeyVault #ZeroTrust #AzureDevOps #DevOps #IaC #CloudSecurity #SRE #PlatformEngineering #Español

**18. Short: Cómo Entra ID y el Flujo OAuth2 On-Behalf-Of Protegen la Identidad en Azure (Español)**
- 🔗 **Link**: [https://www.youtube.com/shorts/n0WsRakBpZQ](https://www.youtube.com/shorts/n0WsRakBpZQ)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/n0WsRakBpZQ/edit](https://studio.youtube.com/video/n0WsRakBpZQ/edit)
- ⏱️ **Duration**: 01:01
- 📝 **Full Description**:
> 🛡️ Short: Cómo Entra ID y el Flujo OAuth2 On-Behalf-Of Protegen la Identidad en Azure!
>
> ¿Cómo se comunican tus microservicios en Azure sin exponer las credenciales del usuario ni propagar tokens vulnerables? Mediante el flujo On-Behalf-Of (OBO) de OAuth 2.0 en Microsoft Entra ID!
>
> Por qué el flujo On-Behalf-Of es vital en arquitecturas Zero-Trust:
> • Delegación de Identidad Segura: El frontend SPA solicita un token de acceso y lo envía a la API backend.
> • Intercambio Criptográfico OBO: La API backend intercambia ese token ante Entra ID por un nuevo token específico para llamar a servicios downstream (Microsoft Graph, Key Vault o APIs secundarias).
> • Principio de Menor Privilegio: Ningún servicio secundario recibe el token original del usuario, acotando el radio de impacto de seguridad.
> • Cero Secretos Estáticos: Toda la autenticación es dinámica, efímera y auditada en los registros de acceso de Entra ID.
>
> 🔗 Explora la Arquitectura y Código Terraform:
> • Repositorio Principal: https://github.com/nubenetes/terraform-azure-devops
> • Repositorio Agentic: https://github.com/nubenetes/terraform-azure-devops-agentic
> • Manifiestos OAuth2 en App-Core: https://github.com/nubenetes/terraform-azure-devops/tree/develop/App-Core/terraform-manifests/modules/appcore_module
>
> ⏱️ Duración: 01:01
> #Shorts #OAuth2 #EntraID #Azure #ZeroTrust #Microservicios #DevSecOps #API #CloudSecurity #Terraform #Español

</details>

#### 2.7.2 English (Original Audio)

<details>
<summary><strong>English Video Walkthroughs and Podcasts (22 Videos)</strong></summary>
<br>

**1. 01. Vision 2026 Core Architecture Blueprint**
- 🔗 **Link**: [https://www.youtube.com/watch?v=2U952qD5nEI](https://www.youtube.com/watch?v=2U952qD5nEI)
- ⏱️ **Duration**: 07:16
- 📝 **Full Description**:
> 🚀 Module 01: Vision 2026 Core Infrastructure Baseline & Vision
>
> The foundational introduction to the Cloud Enterprise Vision 2026 initiative: modernizing platform engineering through sovereign, code-driven cloud design.
>
> 📌 Key Principles:
> • Zero-ClickOps: If it isn't in code, it does not exist in production.
> • Sovereign Infrastructure: Complete control over keys, identity, and networking.
> • Seamless developer self-service backed by robust security rails.
>
> 🔗 GitHub Repository:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 7:16
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**2. 02. Vision 2026 Cloud Blueprint (English)**
- 🔗 **Link**: [https://www.youtube.com/watch?v=P59Efi8kaBg](https://www.youtube.com/watch?v=P59Efi8kaBg)
- ⏱️ **Duration**: 07:31
- 📝 **Full Description**:
> 📋 Module 02: Vision 2026 Enterprise Cloud Architecture Blueprint
>
> Detailed walkthrough of the reference architecture blueprint for enterprise cloud environments on Microsoft Azure.
>
> 📌 What We Cover:
> • Landing Zone layout and network mesh topology.
> • Centralized identity, logging, and key management services.
> • Declarative IaC pipelines and self-healing cloud design.
>
> 🔗 Source Code & Diagrams:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 7:31
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**3. 03. Vision 2026 Cloud Blueprint Alternative Summary**
- 🔗 **Link**: [https://www.youtube.com/watch?v=MnbGP-SfBe8](https://www.youtube.com/watch?v=MnbGP-SfBe8)
- ⏱️ **Duration**: 07:32
- 📝 **Full Description**:
> 📋 Module 03: Vision 2026 Cloud Blueprint Alternative Executive Summary
>
> High-level summary of the architectural decisions, trade-offs, and design patterns established in the Vision 2026 Cloud Blueprint.
>
> 📌 Highlights:
> • Core architectural trade-offs: Multi-subscription vs resource group isolation.
> • Shift-left security controls and automated policy validation.
> • Cost optimization strategies for enterprise cloud landing zones.
>
> 🔗 Project Repository:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 7:32
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**4. 07. Vision 2026 AppCore and AppCatalog**
- 🔗 **Link**: [https://www.youtube.com/watch?v=QjxZRPTOY5k](https://www.youtube.com/watch?v=QjxZRPTOY5k)
- ⏱️ **Duration**: 08:19
- 📝 **Full Description**:
> 📦 Module 07: Vision 2026 AppCore & Service Catalog Architecture
>
> Architectural blueprint for building reusable enterprise cloud application foundations.
>
> 📌 Key Learnings:
> • Multi-tier separation between foundation infrastructure and workloads.
> • Standardizing container environments (AKS / App Services).
> • Enforcing baseline observability and security configurations automatically.
>
> 🔗 GitHub Repository:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 8:19
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**5. 09. AppUsers Identity Automation**
- 🔗 **Link**: [https://www.youtube.com/watch?v=m5udFEiPd7M](https://www.youtube.com/watch?v=m5udFEiPd7M)
- ⏱️ **Duration**: 07:37
- 📝 **Full Description**:
> 🛡️ Module 09: AppUsers & Workload Identity Automation in Azure
>
> Automating enterprise identity lifecycle management and service principal permissions using Terraform.
>
> 📌 Highlights:
> • Programmatic Entra ID (Azure AD) user and group management.
> • Scoping role definitions and assignments to resource groups.
> • Zero-Trust auditability and compliance enforcement.
>
> 🔗 GitHub Repository:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 7:37
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**6. 11. Demystifying tfvars Logic Engine**
- 🔗 **Link**: [https://www.youtube.com/watch?v=WzlZlkY3FqA](https://www.youtube.com/watch?v=WzlZlkY3FqA)
- ⏱️ **Duration**: 07:45
- 📝 **Full Description**:
> ⚙️ Module 11: Demystifying the tfvars Logic Engine in Terraform
>
> In-depth technical review of managing state, variables, and environment manifests across multi-tenant cloud platforms.
>
> 📌 Key Takeaways:
> • Decoupling environment parameters from core module logic.
> • Dynamic variable mapping and custom validation blocks.
> • Best practices for secure CI/CD parameter injection.
>
> 🔗 GitHub:
> • Source Code: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 7:45
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**7. 13. Vision 2026 Secure MLOps Inference**
- 🔗 **Link**: [https://www.youtube.com/watch?v=RsCyG77uAGI](https://www.youtube.com/watch?v=RsCyG77uAGI)
- ⏱️ **Duration**: 08:23
- 📝 **Full Description**:
> 🤖 Module 13: Vision 2026 Secure MLOps & Private Inference Architecture
>
> Engineering secure, compliant cloud infrastructure for enterprise Machine Learning and AI workloads.
>
> 📌 Session Highlights:
> • Hardening Azure ML endpoints against data exfiltration.
> • Identity-based access without long-lived API tokens.
> • Automated provisioning of GPU/compute clusters with Terraform.
>
> 🔗 Source Code:
> • GitHub: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 8:23
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**8. 15. Vision 2026 Terraform Networking and DNS**
- 🔗 **Link**: [https://www.youtube.com/watch?v=jp6Ia6hR0yo](https://www.youtube.com/watch?v=jp6Ia6hR0yo)
- ⏱️ **Duration**: 08:50
- 📝 **Full Description**:
> 🌐 Module 15: Vision 2026 Terraform Networking & DNS Architecture
>
> Architecture guide covering core virtual networking, subnetting topology, and hybrid DNS resolution in Microsoft Azure.
>
> 📌 What You Will Learn:
> • Enterprise Hub-and-Spoke topology with Azure Virtual WAN / VNet peering.
> • Segmenting network security groups (NSGs) and routing tables.
> • Centralizing DNS forwarding and private endpoints resolution.
>
> 🔗 Source Code:
> • GitHub: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 8:50
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**9. 17. Enterprise Cloud IaC DNS Top Level Domain Module**
- 🔗 **Link**: [https://www.youtube.com/watch?v=dPTQOqUwtbI](https://www.youtube.com/watch?v=dPTQOqUwtbI)
- ⏱️ **Duration**: 07:34
- 📝 **Full Description**:
> 🌐 Module 17: Enterprise Cloud IaC DNS Top-Level Domain Architecture
>
> Deep-dive into designing scalable, automated DNS architectures across enterprise multi-cloud and Azure hybrid footprints.
>
> 📌 Key Highlights:
> • Private DNS resolver architecture and cross-subscription linking.
> • Zero-touch DNS record management via Terraform modules.
> • High availability and fault tolerance for mission-critical name resolution.
>
> 🔗 Source Code:
> • GitHub Repository: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 7:34
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**10. 19. Integration Service Guide**
- 🔗 **Link**: [https://www.youtube.com/watch?v=kjih7kr9Kb8](https://www.youtube.com/watch?v=kjih7kr9Kb8)
- ⏱️ **Duration**: 06:09
- 📝 **Full Description**:
> 📘 Module 19: Enterprise Integration Service Architecture Guide (English)
>
> Comprehensive walkthrough covering enterprise integration services deployed with Terraform on Microsoft Azure.
>
> 📌 Key Topics Covered:
> • Decoupling shared integration components across subscriptions.
> • Infrastructure as Code (IaC) governance and zero-drift pipelines.
> • Managed Identity and Key Vault secretless integration patterns.
>
> 🔗 Project Source Code:
> • GitHub Repository: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 6:09
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**11. Podcast 01: Engineering the Vision 2026 Infrastructure Baseline**
- 🔗 **Link**: [https://www.youtube.com/watch?v=-xpgPfUjr-A](https://www.youtube.com/watch?v=-xpgPfUjr-A)
- ⏱️ **Duration**: 46:27
- 📝 **Full Description**:
> 🎧 Podcast: Engineering the Vision 2026 Infrastructure Baseline on Azure
>
> Architectural masterclass exploring the principles behind zero-clickops infrastructure baselines in Microsoft Azure.
>
> 📌 Key Takeaways:
> • Establishing unbreakable security rails without impacting developer autonomy.
> • Hub-and-Spoke networking, private endpoints, and DNS zone design.
> • Shift-left governance, automated policy validation, and drift remediation.
>
> 🔗 GitHub Repository:
> • https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 46:27
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**12. Podcast 02: Vision 2026 Azure Terraform Blueprint**
- 🔗 **Link**: [https://www.youtube.com/watch?v=gPme_wes-PY](https://www.youtube.com/watch?v=gPme_wes-PY)
- ⏱️ **Duration**: 53:35
- 📝 **Full Description**:
> 🎧 Podcast: Engineering the 2026 Azure Terraform Blueprint – Sovereign Cloud Architecture
>
> Comprehensive deep-dive podcast examining the production architecture of the Vision 2026 Azure Terraform Blueprint.
>
> 📌 Discussion Topics:
> • Designing multi-subscription cloud foundations with sovereign security principles.
> • Passwordless pipelines with Azure DevOps and Workload Identity Federation (OIDC).
> • Advanced tfvars engines and dynamic state isolation across environments.
>
> 🔗 Source Code & Manifests:
> • GitHub: https://github.com/nubenetes/terraform-azure-devops
>
> ⏱️ Duration: 53:35
> #Terraform #Azure #DevOps #IaC #AzureDevOps #CloudArchitecture #ZeroTrust #MLOps #Automation #PlatformEngineering

**13. Short: The Enterprise Blueprint for Terraform Orchestration (English)**
- 🔗 **Link**: [https://www.youtube.com/shorts/Fzop7r1ur_c](https://www.youtube.com/shorts/Fzop7r1ur_c)
- ⏱️ **Duration**: 00:59
- 📝 **Full Description**:
> 🚀 Short: The Enterprise Blueprint for Terraform Orchestration (English)
>
> Designing enterprise-grade Microsoft Azure infrastructure 100% as Code (IaC) without ClickOps or bloated complexity, engineered on Zero-Trust security principles and strict state boundary isolation.
>
> 🎙️ About the Audio:
> • Audio synthesis generated from the official technical and architectural documentation of the project.
> • Language: English 🇬🇧 / 🇺🇸
>
> 📌 Key Architecture Pillars:
> • 🔐 Zero-Trust & Secretless CI/CD: Workload Identity Federation (OIDC) and Managed Identities in Azure DevOps—completely eliminating static credentials and long-lived secrets.
> • 🌐 Hub-and-Spoke Backbone: Enterprise VNet segmentation, Private DNS resolution, and L7 traffic inspection via Azure Application Gateway WAF v2.
> • 💡 GitFlow & Multi-Subscription Isolation: Automated naming convention and resource tiering (prefix 'd' on develop for IaC staging lab vs clean naming on main for Production) across isolated Azure subscriptions.
> • ⚡ Elastic Compute & Microservices: Decoupled orchestration of Azure App Services and AKS (Azure Kubernetes Service) clusters ready for production workloads and MLOps inference.
> • 🔄 Deterministic Pipeline Lifecycle: Multi-stage pipelines in Azure DevOps with manual approval gates, static security scans (Checkov, Trivy), and independent state management (minimizing blast radius).
> • 🤖 The Agentic Evolution: From hand-crafted, battle-tested production IaC to AI-assisted infrastructure modernization.
>
> 🔗 GitHub Repositories:
> • Primary Repository (Production-Tested & Battle-Hardened): https://github.com/nubenetes/terraform-azure-devops
> • Agentic Repository (PoC & v2.0 Modernization with AI Agents): https://github.com/nubenetes/terraform-azure-devops-agentic
>
> ⏱️ Duration: 00:59
> #Shorts #Terraform #Azure #AzureDevOps #DevSecOps #CloudArchitecture #Kubernetes #AKS #ZeroTrust #PlatformEngineering #IaC #TerraformStacks #NotebookLM #AgenticAI #CloudEngineering

**14. Video Overview: Zero Secret Cloud - Secretless Azure Terraform with Workload Identity**
- 🔗 **Link**: [https://www.youtube.com/watch?v=EsBYtWtMTig](https://www.youtube.com/watch?v=EsBYtWtMTig)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/EsBYtWtMTig/edit](https://studio.youtube.com/video/EsBYtWtMTig/edit)
- ⏱️ **Duration**: 07:44
- 📝 **Full Description**:
> 🚀 Video Overview: Zero Secret Cloud - Secretless Azure Terraform with Workload Identity and OIDC
>
> A comprehensive architectural deep dive exploring the complete elimination of static passwords and client secrets in modern Microsoft Azure CI/CD deployments.
>
> 📌 Architecture Pillars Deconstructed:
> • The End of Static Credentials: Why long-lived service principal client secrets represent a major attack surface and how to replace them entirely.
> • Workload Identity Federation: Exchanging short-lived OIDC tokens between Azure DevOps / GitHub Actions and Microsoft Entra ID.
> • Secretless Terraform Provisioning: Authenticating the AzureRM Terraform provider with dynamic, federated identity credentials.
> • Production Hardening: Implementing strict branch and environment filters on federated subject identifiers.
>
> 🔗 GitHub Repositories:
> • Primary Repository: https://github.com/nubenetes/terraform-azure-devops
> • Agentic Repository: https://github.com/nubenetes/terraform-azure-devops-agentic
> • Entra ID Integration Guide: https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/321-MICROSOFT_ENTRA_ID_INTEGRATION.md
>
> ⏱️ Duration: 07:44
> #Terraform #Azure #ZeroTrust #WorkloadIdentity #OIDC #AzureDevOps #CloudSecurity #DevOps #IaC #PlatformEngineering

**15. Video Overview: Azure Digital Vault - Eliminating Expired Service Principal Passwords**
- 🔗 **Link**: [https://www.youtube.com/watch?v=9p4_C9foLho](https://www.youtube.com/watch?v=9p4_C9foLho)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/9p4_C9foLho/edit](https://studio.youtube.com/video/9p4_C9foLho/edit)
- ⏱️ **Duration**: 07:21
- 📝 **Full Description**:
> 🏛️ Video Overview: Azure Digital Vault - Eliminating Expired Service Principal Passwords in Key Vault
>
> Stop waking up in a cold sweat at 2 AM to rotate expired service principal passwords! Discover how modern Azure Key Vault RBAC and Managed Identities establish an unbreakable trust perimeter.
>
> 📌 Discussion Roadmap:
> • Eradicating Password Expiration Outages: How secretless architectures eliminate unexpected pipeline failures caused by expired credentials.
> • Key Vault RBAC vs Access Policies: Modernizing secret management with granular Azure RBAC roles instead of legacy, error-prone access policy lists.
> • User-Assigned Managed Identities: Allowing Azure Application Gateway and compute tiers to pull certificates directly without stored keys.
> • Automated Key Rotation: Implementing automated cryptographic lifecycle governance with Azure Event Grid and Key Vault alerts.
>
> 🔗 GitHub Repositories:
> • Primary Repository: https://github.com/nubenetes/terraform-azure-devops
> • Agentic Repository: https://github.com/nubenetes/terraform-azure-devops-agentic
> • Key Vault Trust Architecture: https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/323-KEY_VAULT_TRUST_ARCHITECTURE.md
>
> ⏱️ Duration: 07:21
> #Azure #KeyVault #Terraform #ZeroTrust #ManagedIdentities #DevSecOps #CloudArchitecture #SRE #PlatformEngineering #AzureDevOps

**16. Video Overview: Vision 2026 Cloud Security - Zero-Trust Perimeter and Least-Privilege IAM**
- 🔗 **Link**: [https://www.youtube.com/watch?v=4D0vReXcbjI](https://www.youtube.com/watch?v=4D0vReXcbjI)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/4D0vReXcbjI/edit](https://studio.youtube.com/video/4D0vReXcbjI/edit)
- ⏱️ **Duration**: 08:22
- 📝 **Full Description**:
> 🛡️ Video Overview: Vision 2026 Cloud Security - Zero-Trust Perimeter, WAF v2 and Least-Privilege IAM
>
> Explore the overarching security architecture of the Vision 2026 blueprint, combining deep network isolation, L7 application firewalling, and strict least-privilege identity governance.
>
> 📌 Core Security Modules:
> • Hub-and-Spoke Network Isolation: Enterprise virtual network topology with dedicated subnets, NSGs, and private DNS zones.
> • Azure Application Gateway WAF v2: Layer 7 traffic inspection, SSL termination, and OWASP Core Rule Set enforcement.
> • Least-Privilege Role-Based Access Control: Granular security groups for AKS cluster administrators, developers, and pipeline runners.
> • End-to-End Encryption: TLS 1.3 in transit and double encryption at rest across storage accounts and managed disks.
>
> 🔗 GitHub Repositories:
> • Primary Repository: https://github.com/nubenetes/terraform-azure-devops
> • Agentic Repository: https://github.com/nubenetes/terraform-azure-devops-agentic
> • Security by Design Checklist: https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/324-SECURITY_BY_DESIGN_CHECKLIST.md
>
> ⏱️ Duration: 08:22
> #Azure #CloudSecurity #ZeroTrust #Terraform #WAF #HubAndSpoke #DevSecOps #Kubernetes #Cybersecurity #PlatformEngineering

**17. Video Overview: Azure Zero-Trust Architecture - Secretless Workload Identity for CI/CD**
- 🔗 **Link**: [https://www.youtube.com/watch?v=c_cVmAG51L4](https://www.youtube.com/watch?v=c_cVmAG51L4)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/c_cVmAG51L4/edit](https://studio.youtube.com/video/c_cVmAG51L4/edit)
- ⏱️ **Duration**: 08:53
- 📝 **Full Description**:
> ⚡ Video Overview: Azure Zero-Trust Architecture - Secretless Workload Identity for Terraform CI/CD
>
> Deconstructing the inner mechanics of Zero-Trust identity federation: how modern cloud workloads authenticate dynamically with Microsoft Entra ID without ever saving a secret on disk.
>
> 📌 Mechanics Analyzed:
> • The OIDC Handshake: Detailed sequence of the token exchange between the CI/CD pipeline agent and the Entra ID security token service (STS).
> • Federated Identity Credentials: How Terraform automates the creation of azuread_application_federated_identity_credential resources.
> • Blast Radius Containment: Scoping federated identity permissions strictly to individual environments (develop vs production).
> • Elimination of Credential Leakage: Preventing accidental commits of secrets to Git repositories and log masking failures.
>
> 🔗 GitHub Repositories:
> • Primary Repository: https://github.com/nubenetes/terraform-azure-devops
> • Agentic Repository: https://github.com/nubenetes/terraform-azure-devops-agentic
> • Pipeline Security Guide: https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/412-AZURE_DEVOPS_PIPELINE_SECURITY_AND_GOVERNANCE.md
>
> ⏱️ Duration: 08:53
> #ZeroTrust #Terraform #Azure #OIDC #WorkloadIdentity #AzureDevOps #DevSecOps #CloudArchitecture #IaC #Automation

**18. Video Overview: Vision 2026 Zero-Trust Blueprint - Identity Governance and Passwordless IaC**
- 🔗 **Link**: [https://www.youtube.com/watch?v=nuWXqnwOM-o](https://www.youtube.com/watch?v=nuWXqnwOM-o)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/nuWXqnwOM-o/edit](https://studio.youtube.com/video/nuWXqnwOM-o/edit)
- ⏱️ **Duration**: 06:53
- 📝 **Full Description**:
> 🌐 Video Overview: Vision 2026 Zero-Trust Blueprint - Identity Governance and Passwordless IaC
>
> How the Vision 2026 enterprise architecture harmonizes identity governance, immutable Infrastructure as Code, and automated compliance into a single cohesive cloud foundation.
>
> 📌 Architectural Keynotes:
> • Identity as Code: Managing Microsoft Entra ID groups, service principals, and app registrations entirely through Terraform.
> • Multi-Tier Resource Governance: Clean separation between Shared Infrastructure (Hub, AKS) and application spoke workloads (App-Core, App-Catalog).
> • GitFlow Automation: Safe drift detection, automated plan generation, and manual promotion gates between staging and production tiers.
> • Agentic Modernization: Transitioning from rigid static scripts to dynamic, AI-assisted platform engineering workflows.
>
> 🔗 GitHub Repositories:
> • Primary Repository: https://github.com/nubenetes/terraform-azure-devops
> • Agentic Repository: https://github.com/nubenetes/terraform-azure-devops-agentic
> • Architecture Blueprint 2026: https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/111-ARCHITECTURE_2026.md
>
> ⏱️ Duration: 06:53
> #Terraform #Azure #ZeroTrust #IdentityGovernance #AzureDevOps #CloudEngineering #DevOps #IaC #PlatformEngineering #AgenticAI

**19. Video Overview: Azure Zero-Trust Identity - Multi-Tenant OAuth2, App Registrations and OBO Flow**
- 🔗 **Link**: [https://www.youtube.com/watch?v=P4okG34YdCQ](https://www.youtube.com/watch?v=P4okG34YdCQ)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/P4okG34YdCQ/edit](https://studio.youtube.com/video/P4okG34YdCQ/edit)
- ⏱️ **Duration**: 07:55
- 📝 **Full Description**:
> 🔑 Video Overview: Azure Zero-Trust Identity - Multi-Tenant OAuth2, App Registrations and OBO Flow
>
> An exhaustive technical session analyzing how the App-Core and App-Catalog modules configure Microsoft Entra ID App Registrations, OAuth 2.0 grant flows, and On-Behalf-Of (OBO) token exchanges with Terraform.
>
> 📌 Advanced OAuth2 Topics Explored:
> • Authorization Code Flow with PKCE: Securing single-page applications (SPAs) without exposing client secrets or access tokens in browsers.
> • On-Behalf-Of (OBO) Token Exchange: How backend APIs use delegated permissions to call Microsoft Graph and Key Vault on behalf of the signed-in user.
> • Pre-Authorization Patterns: Using azuread_application_pre_authorized to enable seamless API access without repetitive consent prompts.
> • Dynamic Client App Registrations: Orchestrating multi-tenant application registrations with Terraform for_each loops.
>
> 🔗 GitHub Repositories:
> • Primary Repository: https://github.com/nubenetes/terraform-azure-devops
> • Agentic Repository: https://github.com/nubenetes/terraform-azure-devops-agentic
> • App-Core OAuth2 Manifests: https://github.com/nubenetes/terraform-azure-devops/tree/develop/App-Core/terraform-manifests/modules/appcore_module
>
> ⏱️ Duration: 07:55
> #OAuth2 #AzureAD #EntraID #OBOFlow #PKCE #Terraform #Azure #DevSecOps #Microservices #CloudSecurity #API

**20. Short: How Workload Identity Federation Eliminates Secrets in Azure Pipelines**
- 🔗 **Link**: [https://www.youtube.com/shorts/SUtLIk2c2OY](https://www.youtube.com/shorts/SUtLIk2c2OY)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/SUtLIk2c2OY/edit](https://studio.youtube.com/video/SUtLIk2c2OY/edit)
- ⏱️ **Duration**: 01:11
- 📝 **Full Description**:
> 🚀 Short: How Workload Identity Federation Eliminates Secrets in Azure Pipelines!
>
> Storing long-lived passwords in CI/CD pipeline settings is a ticking time bomb. One leak or expiration can compromise your cloud or break production!
>
> How Workload Identity Federation solves this:
> • Zero Static Secrets: Eliminates service principal client secrets from Azure DevOps and GitHub Actions forever.
> • Dynamic OIDC Token Exchange: The pipeline requests an ephemeral JWT token from the identity provider.
> • Federated Trust: Microsoft Entra ID validates the token signature and subject, granting temporary least-privilege cloud access.
> • Auto-Expiring Credentials: Tokens expire automatically within minutes, leaving zero credentials for attackers to steal.
>
> 🔗 Explore the Architecture:
> https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/321-MICROSOFT_ENTRA_ID_INTEGRATION.md
>
> #Shorts #Terraform #Azure #WorkloadIdentity #OIDC #AzureDevOps #CloudSecurity #DevSecOps #PlatformEngineering

**21. Short: How AKS Workload Identity Connects Kubernetes Pods to Azure Without Passwords**
- 🔗 **Link**: [https://www.youtube.com/shorts/UwTDlu9bsds](https://www.youtube.com/shorts/UwTDlu9bsds)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/UwTDlu9bsds/edit](https://studio.youtube.com/video/UwTDlu9bsds/edit)
- ⏱️ **Duration**: 01:11
- 📝 **Full Description**:
> ☸️ Short: How AKS Workload Identity Connects Kubernetes Pods to Azure Without Passwords!
>
> Still injecting Azure credentials into Kubernetes Secrets? That is an anti-pattern! Modern AKS clusters use Workload Identity to connect pods directly to Azure resources with zero passwords.
>
> How secretless AKS pod authentication works:
> • Projected ServiceAccount Tokens: Kubernetes projects a signed service account token into the pod volume.
> • OIDC Federation: The AKS cluster acts as an OIDC issuer that Microsoft Entra ID trusts.
> • Direct Token Exchange: Azure Identity SDKs exchange the pod token for an Azure AD access token on the fly.
> • Secretless Access: The pod accesses Azure Key Vault, Storage, or Cosmos DB without a single secret stored in etcd.
>
> 🔗 Check the AKS Terraform Manifests:
> https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/331-AKS_COMPUTE_HUB_AND_ML_ORCHESTRATION.md
>
> #Shorts #Kubernetes #AKS #Azure #WorkloadIdentity #DevOps #CloudNative #DevSecOps #PlatformEngineering

**22. Short: How OIDC Workload Identity Secures Cloud Pipelines Without Static Passwords**
- 🔗 **Link**: [https://www.youtube.com/shorts/EpODytj3mRY](https://www.youtube.com/shorts/EpODytj3mRY)
- 🛠️ **YouTube Studio**: [https://studio.youtube.com/video/EpODytj3mRY/edit](https://studio.youtube.com/video/EpODytj3mRY/edit)
- ⏱️ **Duration**: 01:18
- 📝 **Full Description**:
> 🔐 Short: How OIDC Workload Identity Secures Cloud Pipelines Without Static Passwords!
>
> Why are static API keys and client secrets the number one target for attackers in 2026? Because they never expire on their own and get leaked into repos and pipeline logs!
>
> Why OIDC Workload Identity is the ultimate defense:
> • Cryptographic Handshake: Azure DevOps generates a cryptographically signed OpenID Connect assertion for each job.
> • Ephemeral Authorization: Entra ID validates the pipeline claim and issues a short-lived token valid for that specific job only.
> • Zero Maintenance: No certificate renewal tickets, no password rotation runbooks, and no 2 AM outages.
> • True Zero-Trust: Never trust, always verify every single pipeline stage independently.
>
> 🔗 Explore the Blueprint:
> https://github.com/nubenetes/terraform-azure-devops/blob/develop/docs/412-AZURE_DEVOPS_PIPELINE_SECURITY_AND_GOVERNANCE.md
>
> #Shorts #OIDC #AzureDevOps #DevSecOps #CloudSecurity #Terraform #ZeroTrust #CI_CD #PlatformEngineering

</details>


---

## 3. Network and Access Anonymization Notice

> [!IMPORTANT]
> All networking and access data in this repository has been anonymized to protect architectural confidentiality, while keeping every Terraform manifest **deployable as-is**. The values below are deliberately drawn from the address blocks that standards bodies and cloud vendors reserve for documentation, demos, and PoCs — so they are safe to publish, never collide with a real corporate network, and read naturally to any engineer adapting the blueprint. **Every value is a default in a `variables.tf` and is meant to be overridden via a `.tfvars` file at deployment time** (see the [141. Architecture Adoption and IPAM Guide](./docs/141-ARCHITECTURE_ADOPTION_AND_IPAM_GUIDE.md)).

### Private network ranges (RFC 1918)

Functional, non-secret, and the de-facto standard for Azure VNets:

- **Shared core VNet** (App-Core, App-Catalog, Day2-ops, Shared-Infra):
  - VNet: `10.10.0.0/24` &nbsp;·&nbsp; alternative `10.20.0.0/24` (kept commented for a second region/environment)
  - App-Core workload subnet: `10.10.0.0/26`
  - Other stacks subnet: `10.10.0.0/27`
- **AKS VNet**: `10.0.0.0/8`
  - API server subnet: `10.1.0.0/28`
  - Node subnet: `10.0.32.0/19`
  - Pod subnet: `10.0.64.0/19`
- **AKS service plane** (Kubernetes ranges, separate from the node/pod subnets):
  - `service_cidr`: `10.0.0.0/19`
  - `dns_service_ip`: `10.0.0.10`

### Public access points and whitelists

Replaced with non-routable placeholders so no real management endpoint is exposed:

- **AKS `authorized_ip_ranges`** &nbsp;— commented examples; **substitute your own egress IPs** (VPN, office, CI/CD runners) before enabling public API access:
  - `198.51.100.0/24` (RFC 5737 "TEST-NET-2", reserved for documentation)
  - `0.0.0.0/32`
- **MongoDB Atlas** (`mongodb_atlas_cidr_block`):
  - `0.0.0.0/0` — open by design for the PoC; lock down to your real CIDR for any non-demo use

### Why these ranges?

- **RFC 1918 private space** — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`: non-routable on the Internet and the conventional choice for Azure hub-and-spoke designs, so the topology stays realistic without revealing the production plan.
- **RFC 5737 documentation ranges** — `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`: guaranteed never to route anywhere, ideal stand-ins for *public* IPs in a published repo.
- **Loopback / unspecified** — `127.0.0.0/8` and `0.0.0.0/32`: used where a value must exist but must never reach a real host.

> [!NOTE]
> **Technical Integrity**: although the values are anonymized, all Terraform logic, dependency chains, and orchestration patterns remain 100% functional and faithful to the original production architecture. 👉 **For how to change these values for a real deployment, refer to [141. Architecture Adoption and IPAM Guide](./docs/141-ARCHITECTURE_ADOPTION_AND_IPAM_GUIDE.md)**.

---

## 4. Document Inventory

| Code | Primary Category | Sub-Category | Document | Description |
| :--- | :--- | :--- | :--- | :--- |
| **111** | Foundations and Strategy | Vision | [Architecture Strategy](./docs/111-ARCHITECTURE_2026.md) | Enterprise Architecture Strategy and evolution towards AI-assisted engineering. |
| **112** | Foundations and Strategy | Vision | [Presentation Notebook](./docs/112-PRESENTATION_NOTEBOOK.md) | High-level summary and reference architecture for notebook environments. |
| **121** | Foundations and Strategy | Legal | [Provenance and Legal](./docs/121-PROVENANCE_AND_LEGAL.md) | Code provenance, technical references, and legal disclaimers. |
| **131** | Foundations and Strategy | Platform | [Internal Developer Platform](./docs/131-INTERNAL_DEVELOPER_PLATFORM.md) | Platform Engineering strategy and IDP for elevating Developer Experience. |
| **141** | Foundations and Strategy | Adoption | [IPAM and Adaptation](./docs/141-ARCHITECTURE_ADOPTION_AND_IPAM_GUIDE.md) | Guide for de-obfuscating network CIDRs and adapting the blueprint for production. |
| **211** | IaC Engineering and Patterns | Terraform Architecture | [Module Design Patterns](./docs/211-TERRAFORM_MODULE_DESIGN_PATTERNS.md) | Deep-dive into module philosophy: Composite vs. Atomic patterns. |
| **212** | IaC Engineering and Patterns | Terraform Architecture | [Variable Architecture](./docs/212-TERRAFORM_VARIABLE_ARCHITECTURE_AND_DATA_STRATEGY.md) | Orchestration of variables, dynamic locals, and YAML-driven data. |
| **213** | IaC Engineering and Patterns | Terraform Architecture | [Configuration Inventory](./docs/213-TERRAFORM_ENVIRONMENT_CONFIGURATION_AND_TFVARS_INVENTORY.md) | Inventory of environment configurations (.tfvars), provisioning sequence, and safety standards. |
| **221** | IaC Engineering and Patterns | Visualization | [Visualizations](./docs/221-TERRAFORM_VISUALIZATIONS_AND_DEPENDENCY_GRAPHS.md) | Visualizing infrastructure dependencies and resource graphing. |
| **311** | Infrastructure Pillars | Networking | [Hub-Spoke Backbone](./docs/311-SHARED_INFRA_NETWORKING_HUB_SPOKE_BACKBONE.md) | Hub-Spoke network backbone and shared infrastructure design. |
| **312** | Infrastructure Pillars | Networking | [DNS Ecosystem](./docs/312-NETWORKING_AND_DNS_ECOSYSTEM.md) | Private DNS orchestration and global resolution strategy. |
| **313** | Infrastructure Pillars | Networking | [App Gateway Deep Dive](./docs/313-APP_GATEWAY_DEEP_DIVE.md) | Advanced L7 traffic orchestration and Application Gateway v2. |
| **314** | Infrastructure Pillars | Networking | [Azure WAF Improvements](./docs/314-AZURE_WAF_IMPROVEMENTS.md) | Web Application Firewall policies and edge security hardening. |
| **321** | Infrastructure Pillars | Identity and Security | [Microsoft Entra ID Integration](./docs/321-MICROSOFT_ENTRA_ID_INTEGRATION.md) | Modern Auth, RBAC governance, and Identity Perimeter design. |
| **322** | Infrastructure Pillars | Identity and Security | [Identity Governance Automation](./docs/322-ENTRA_ID_IDENTITY_GOVERNANCE_AUTOMATION.md) | YAML-driven user provisioning and lifecycle automation. |
| **323** | Infrastructure Pillars | Identity and Security | [Key Vault Trust Architecture](./docs/323-KEY_VAULT_TRUST_ARCHITECTURE.md) | Secret management, RBAC vs Access Policies, and Compound Identity. |
| **324** | Infrastructure Pillars | Identity and Security | [Security-by-Design Checklist](./docs/324-SECURITY_BY_DESIGN_CHECKLIST.md) | Technical deep-dive into hardening, Private Link, and DDoS protection. |
| **331** | Infrastructure Pillars | Compute | [AKS Compute Hub](./docs/331-AKS_COMPUTE_HUB_AND_ML_ORCHESTRATION.md) | Managed Kubernetes, specialized node pools, and ML workloads. |
| **332** | Infrastructure Pillars | Compute | [AKS Networking Masterclass](./docs/332-AKS_NETWORKING_MASTERCLASS.md) | CNI, API Server integration, and advanced K8s networking. |
| **341** | Infrastructure Pillars | Data | [Database Architecture](./docs/341-DATABASE_ARCHITECTURE_AND_PERSISTENCE_STRATEGY.md) | Hybrid data orchestration (Atlas vs Cosmos DB). |
| **342** | Infrastructure Pillars | Data | [Storage Governance](./docs/342-STORAGE_GOVERNANCE_AND_LIFECYCLE.md) | Data persistence, isolation, and recovery service vaults. |
| **411** | DevSecOps and Operations | Orchestration and Security | [Azure DevOps Pipelines](./docs/411-AZURE_DEVOPS_PIPELINES_ORCHESTRATION.md) | Global CI/CD orchestration and multi-layer lifecycle management. |
| **412** | DevSecOps and Operations | Orchestration and Security | [Pipeline Security and Governance](./docs/412-AZURE_DEVOPS_PIPELINE_SECURITY_AND_GOVERNANCE.md) | Pipeline hardening, branch policies, and environment gates. |
| **421** | DevSecOps and Operations | Day 2 Ops | [Observability and Day2 Operations](./docs/421-OBSERVABILITY_AND_DAY2_OPERATIONS.md) | Unified monitoring, logging, and self-healing infrastructure. |
| **811** | Analytical and Governance (GRC) | Resilience | [DR and BCP Arch Analysis](./docs/811-DR_BCP_ARCH_ANALYSIS.md) | Disaster Recovery and Business Continuity architectural audit. |
| **821** | Analytical and Governance (GRC) | Economics | [FinOps Arch Analysis](./docs/821-FINOPS_ARCH_ANALYSIS.md) | Cloud financial management and cost reverse engineering. |
| **911** | Reference and Closure | SRE and Runbooks | [Troubleshooting and Runbooks](./docs/911-TROUBLESHOOTING_AND_OPERATIONAL_RUNBOOKS.md) | SRE guide for diagnosing and resolving complex failures. |
| **999** | Reference and Closure | Roadmap and Backlog | [Future Roadmap and Strategic Architectural Backlog](./docs/999-FUTURE_ROADMAP_AND_IMPROVEMENT_BACKLOG.md) | Strategic evolution path and engineering improvement backlog. |


## 5. Foundations and Engineering Onboarding

### 5.1 Engineering Requirements
Before initiating the first deployment, ensure the following prerequisites are met:

| Category | Requirement | Source of Truth |
| :--- | :--- | :--- |
| **Azure** | 2x Enterprise Subscriptions (ENG, PRO) | [Section 7.4](#74-global-environment-and-subscription-matrix) |
| **SCM** | `git` (CLI version `>= 2.40`) | [Git Docs](https://git-scm.com/) |
| **Terraform** | CLI Version `>= 1.5.2` | [`providers.tf`](./App-Core/terraform-manifests/providers.tf) |
| **ADO** | Terraform Extension by Microsoft DevLabs | [Pipelines](./AKS/01-terraform-provision-AKS-pipeline.yml) |
| **Identity** | Global Admin (for initial SPN / OIDC setup) | [Entra ID](./docs/321-MICROSOFT_ENTRA_ID_INTEGRATION.md) |
| **Tools** | `az cli`, `pwsh` (7+), `bash`, `kubelogin`, `kubectl`, `helm` | [`scripts/`](./Shared-Infra/scripts/) |
| **IDE** | `VSCode` + [HashiCorp Terraform Extension](https://marketplace.visualstudio.com/items?itemName=HashiCorp.terraform) | [Section 5.4](#54-engineering-environment-vscode-optimization) |

### 5.2 Global Regions and Carbon-Aware Naming
Naming in this platform is a functional identifier. It encapsulates the geographical footprint, the carbon intensity of the datacenter, and the branch lifecycle status.

| Region Name | Logical Code | Carbon Intensity | Primary Use Case | Source of Truth |
| :--- | :---: | :--- | :--- | :--- |
| **North Europe** | `ne` | Low (Wind/Hydro) | Primary Production & High-Scale Tiers | [`03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) |
| **West Europe** | `we` | Moderate | Disaster Recovery & Staging | [`03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) |
| **East US** | `eus` | High | North American Edge & Global Expansion | [`03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) |

#### 5.2.1 The Nomenclature Logic (prefix 'd')
As detailed in [Section 7.1](#71-iac-engineering-vs-application-tiering), the platform distinguishes between stable and experimental code via branch-based prefixes.
- **Shadow Infrastructure (prefix 'd')**: Automatically prepended when deploying from `develop` (e.g., `stdnedev`). This allows engineers to safely test IaC logic without affecting production-grade resources.
- **Production Sovereignty (no prefix)**: Reserved for resources deployed from `main` (e.g., `stnepro`), ensuring that mission-critical resources follow a clean, immutable naming standard.
- **Logic Verification**: `gitbranch = (var.gitbranch != 'main') ? 'd':''` in [`03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf).


### 5.3 Automation Glossary
- **IaC (Infrastructure as Code)**: The practice of managing and provisioning infrastructure through machine-readable definition files.
- **Idempotency**: A property of our Terraform manifests where multiple executions of the same code result in the same state without side effects.
- **Zero-Trust**: A security framework requiring all users/devices, whether in or out of the network, to be authenticated and authorized.
- **OIDC (OpenID Connect)**: An identity layer on top of OAuth 2.0 used for secretless pipeline authentication.
- **Private Link / Endpoint**: A technology that provides private connectivity between a VNet and an Azure PaaS service, removing public internet exposure.
- **UDR (User Defined Route)**: A manual routing rule used here to force all spoke traffic through the central Firewall.

### 5.4 Engineering Environment: VSCode Optimization
For the best engineering experience, use the following `settings.json` configuration:

```json
{
  "terraform.languageServer": true,
  "terraform.indexing.enabled": true,
  "terraform.validation.enable": true,
  "editor.formatOnSave": true,
  "[terraform]": {
    "editor.defaultFormatter": "hashicorp.terraform"
  }
}
```

## 6. Core Design Principles

### 6.1 Zero-Trust Identity and Compound Auth
We eliminate the concept of "Trusted Networks" by requiring every service interaction to be authenticated.
- **Managed Identities (MSI)**: Microservices use User-Assigned Managed Identities to authenticate against Azure services (Key Vault, Storage) without static secrets.
- **Workload Identity Federation**: Azure DevOps pipelines authenticate to Azure using OIDC, removing long-lived service principal keys.
- **Evidence**: [`15-app-register-service-principals.tf`](./App-Core/terraform-manifests/modules/appcore_module/15-app-register-service-principals.tf) and [`shared-azure-devops-pipeline-vars.yml`](./Shared-Infra/configuration/shared-azure-devops-pipeline-vars.yml).

### 6.2 IaC Sovereignty (100% Terraform)
The infrastructure is treated as software. Any change made via the Azure Portal is considered "Configuration Drift" and is automatically rectified by the next pipeline run.
- **Declarative State**: 100% of resources are defined in HCL.
- **Idempotency**: Rerunning the code with the same inputs produces zero changes, guaranteeing deterministic environments.
- **Evidence**: [`AKS/01-terraform-provision-AKS-pipeline.yml`](./AKS/01-terraform-provision-AKS-pipeline.yml).

### 6.3 Hybrid-First Integration and AppLink Pattern
Seamless connectivity between modern Cloud-Native APIs and legacy On-Premises systems.
- **AppLink Signaling**: A custom pattern that allows secure, mTLS-encrypted tunnels for data exchange across hybrid networks.
- **Evidence**: [`Integration-Service/README.md`](./Integration-Service/README.md) and [`Shared-Infra/terraform-manifests/modules/sharedinfra_dns_module/`](./Shared-Infra/terraform-manifests/modules/sharedinfra_dns_module/).

### 6.4 Observability-by-Design
Infrastructure is "born" with monitoring. No resource exists without telemetry.
- **Evidence**: [`35-log-analytics-workspace.tf`](./App-Core/terraform-manifests/modules/appcore_module/35-log-analytics-workspace.tf) and [`36-application-insights.tf`](./App-Core/terraform-manifests/modules/appcore_module/36-application-insights.tf).

### 6.5 Immutable Infrastructure and Stateless Design
We prioritize resource replacement over patching.
- **Evidence**: [`18-app-service-back-api.tf`](./App-Core/terraform-manifests/modules/appcore_module/18-app-service-back-api.tf).


## 7. Lifecycle Strategy and Environment Matrix

### 7.1 IaC Engineering vs. Application Tiering
It is critical to distinguish between the **Lifecycle of the Infrastructure Code (IaC)** and the **Functional Tiering of the Applications**.

#### 7.1.1 IaC Engineering Phase (Branch: `develop` and prefix `d`)
The **`develop` branch** is the laboratory for the Platform Engineering team. All changes to Terraform manifests and pipelines are developed and tested here first.
- **The "d" Prefix Logic**: When deploying from any branch other than `main` (typically `develop` or feature branches), the Logic Engine automatically prepends a **`d`** to all resource names.
- **Purpose**: This creates a "Shadow Infrastructure" where engineers can test IaC changes across **all tiers** (Dev, QA, and even Pro) without overwriting or impacting the stable, "gold" resources.
- **Evidence**: [`03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) logic: `gitbranch = (var.gitbranch != "main") ? "d":""`.

#### 7.1.2 Stable IaC Execution (Branch: `main`)
The **`main` branch** contains the validated, "Productive" version of the infrastructure code.
- **Clean Naming**: Resources deployed from `main` lack the `d` prefix, representing the official state of the environment.
- **Dual Support**: Both Engineering Tiers (Dev/QA) and Production Tiers (Pro/Demo) use the code from their respective `main` states once validated.

#### 7.1.3 Application Tiering (The Developer's View)
Independent of the IaC branch, the architecture provides two distinct **Subscription Tiers** for application developers:
1.  **Engineering Spoke (ENG)**: Hosting functional environments for day-to-day development: **DEV, QA, UAT, and PRE**.
2.  **Production Spoke (PRO)**: Hosting mission-critical environments: **PRO and DEMO**.

#### 7.1.4 Lifecycle Visualization and Environment Matrix

The following diagram illustrates the flow of code and the separation between the **Engineering of the Code (IaC)** and the **Production of the Resources**.

<details>
<summary><b>Click to expand: Lifecycle Visualization and Environment Matrix</b></summary>

```mermaid
graph TD
    %% Class Definitions
    classDef branch fill:#f9f9f9,stroke:#333,stroke-width:2px
    classDef prefix_d fill:#fff2cc,stroke:#d6b656,stroke-width:2px,stroke-dasharray: 5 5
    classDef prefix_none fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px
    classDef tier fill:#eeeeee,stroke:#333,stroke-width:1px
    subgraph Git_Branches [Git Lifecycle]
        DEV_B["<b>develop branch</b><br/>(IaC Engineering)"]
        MAIN_B["<b>main branch</b><br/>(Stable IaC)"]
    end
    subgraph Resource_Generation [Nomenclature Logic]
        direction LR
        P_D["<b>Prefix 'd'</b><br/>Shadow Infrastructure"]
        P_N["<b>No Prefix</b><br/>Official Resources"]
    end
    subgraph Subscriptions [Azure Tiers]
        direction LR
        subgraph Sub_ENG [Engineering Spoke]
            E1[DEV]
            E2[QA]
            E3[UAT]
        end
        subgraph Sub_PRO [Production Spoke]
            PR1[PRO]
            PR2[DEMO]
        end
    end
    %% Flows
    DEV_B --> P_D
    MAIN_B --> P_N
    P_D -.->|"Test IaC in any Env"| Sub_ENG
    P_D -.->|"Test IaC in any Env"| Sub_PRO
    P_N ===>|"Run stable Apps"| Sub_ENG
    P_N ===>|"Run stable Apps"| Sub_PRO
    class DEV_B,MAIN_B branch
    class P_D prefix_d
    class P_N prefix_none
    class Sub_ENG,Sub_PRO tier
```

</details>

### 7.2 Detailed Infrastructure Lifecycle Matrix
| Dimension | Engineering IaC (develop/d) | Stable IaC (main) |
| :--- | :--- | :--- |
| **Primary Goal** | Test new Terraform logic & patterns | Host production-ready workloads |
| **Naming Prefix** | **`d`** (e.g., `rg-d-appcore-ne-pro`) | **None** (e.g., `rg-appcore-ne-pro`) |
| **Collision Risk** | **Zero** (Isolated by naming) | High (Requires strict PR approval) |
| **Billing Tag** | `Engineering / Sandbox` | `Production / Business` |
| **Environments** | **ANY** (Dev, QA, UAT, PRO, DEMO) | **ANY** (Dev, QA, UAT, PRO, DEMO) |
| **Target Audience** | Platform Engineers / SRE | App Developers / End Users |
| **Evidence** | [`App-Core/03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) | [`AKS/01-provisioning-pipeline.yml`](./AKS/01-terraform-provision-AKS-pipeline.yml) |

### 7.3 Tier Parity Strategy: ENG vs PRO
We enforce strict **Tier Parity** to ensure that code tested in ENG behaves identically in PRO, with the only differences being **Scale** and **Cost**.

| Feature | Engineering (ENG) | Production (PRO) | Code Evidence |
| :--- | :--- | :--- | :--- |
| **App Service SKU** | `B1` or `P1v2` | `P2v2` or `P3v3` | [`variables.tf`](./App-Catalog/terraform-manifests/variables.tf) |
| **AKS Node Pool** | `Standard_DS2_v2` | `Standard_D4s_v3` (Auto-healing) | [`06-aks-cluster.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/06-aks-cluster.tf) |
| **MongoDB Tier** | `M10` (Standard) | `M30+` (High-Availability) | [`15-mongodb.tf`](./App-Catalog/terraform-manifests/modules/appanalysis_module/15-mongodb.tf) |
| **Replication** | LRS (Local) | GRS / ZRS (Geo/Zone) | [`07-storage-account.tf`](./App-Core/terraform-manifests/modules/appcore_module/07-storage-account.tf) |
| **Backup** | 7 Days Retention | 180+ Days Retention | [`10-backup-policy.tf`](./App-Core/terraform-manifests/modules/appcore_module/10-file-share-clients-backup-policy.tf) |

### 7.4 Global Environment and Subscription Matrix
The platform utilizes a **Spoke-Per-Tier** subscription model to ensure absolute billing and quota isolation. **Source of Truth**: Mapping logic in [`App-Core/03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) where `sharedinfra_environment` is calculated.

| Shared-Infra Env | App Env | Subscription Role | Service Connection | SPN Permission Level |
| :--- | :--- | :--- | :--- | :--- |
| **ENG** | DEV, QA, UAT | `Enterprise DevTest` | `svccon-ent-dev` | `Contributor` + `User Access Administrator` |
| **PRO** | PRO, DEMO | `Enterprise Prod` | `svccon-ent-pro` | `Contributor` (Strict JIT required) |

- **Service Connection Isolation**: Each environment tier is bound to a dedicated Azure DevOps Service Connection, preventing a "Dev" pipeline from accidentally touching "Prod" resources.
- **Quota Management**: By separating ENG and PRO into different subscriptions, we avoid AKS core-limit exhaustion during heavy testing phases.

## 8. The Architecture Wiring: DRY Logic and Referential Linking

This repository transcends traditional IaC by implementing a **Custom Logic Engine**. It ensures that high-level architectural intent is automatically translated into hundreds of low-level Azure resources, enforcing organizational standards without duplicating a single line of code.

### 8.1 Multi-Layer Logic Lifecycle

The following diagram illustrates how raw inputs are processed by the Engine (`locals.tf`) to produce a deterministic environment.

<details>
<summary><b>Click to expand: Multi-Layer Logic Lifecycle</b></summary>

```mermaid
graph TD
    %% Class Definitions
    classDef input fill:#f9f9f9,stroke:#333,stroke-width:1px
    classDef engine fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    classDef resource fill:#dae8fc,stroke:#6c8ebf,stroke-width:1px
    subgraph Inputs ["Stage 1: Intent Definition"]
        direction LR
        TFVARS["env-main.tfvars<br/>(Region, Environment)"]
        PARAM["Pipeline Parameters<br/>(Git Branch)"]
    end
    subgraph Engine ["Stage 2: The Logic Engine (locals.tf)"]
        direction TB
        B_A["<b>Branch Awareness</b><br/>If Branch != main<br/>then prefix = 'd'"]
        I_G["<b>Instance Generator</b><br/>{prefix}-{region}-{env}"]
        TAG["<b>Global Tagging</b><br/>Product, Dept,<br/>Team, CostCenter"]
    end
    subgraph Output ["Stage 3: Composite Modules"]
        direction TB
        NET["Network Fabric<br/>(VNet, Snet, UDR)"]
        COMP["Compute Tier<br/>(AKS, AppService)"]
        SEC["Security Silos<br/>(KeyVault, IAM)"]
    end
    TFVARS --> Engine
    PARAM --> Engine
    B_A --> I_G
    I_G --> NET
    I_G --> COMP
    I_G --> SEC
    TAG -.-> Output
    class TFVARS,PARAM input
    class B_A,I_G,TAG engine
    class NET,COMP,SEC resource
```

</details>

### 8.2 Logic Transformation Matrix: Module-Specific Evidence

The Engine is distributed across specialized `locals.tf` files. Each module handles its own logic transformations to maintain strict encapsulation while adhering to global standards.

| Logical Domain | Primary Responsibility | Key Files (Source of Truth) |
| :--- | :--- | :--- |
| **Global Environment** | Branch awareness (`d` prefix) and global tag synthesis. | [`App-Core/03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) |
| **AKS Cluster** | Naming for clusters, registries, and AD groups. | [`AKS/locals.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/locals.tf) |
| **Network & DNS** | Calculation of FQDNs and DNS Zone resource groups. | [`Shared-Infra/locals.tf`](./Shared-Infra/terraform-manifests/modules/dns_top_level_domain_module/locals.tf) |
| **Day2 Ops** | Mapping of operational tools and monitoring prefixes. | [`Day2-ops/locals.tf`](./Day2-ops/terraform-manifests/modules/day2_ops_module/locals.tf) |
| **User Identity** | Dynamic YAML mapping for user provisioning. | [`App-Users/06-locals.tf`](./App-Users/terraform-manifests/06-locals.tf) |

### 8.3 The "Instance Generator" Core Logic: Deep-Dive

The **Environment Instance Generator** is the deterministic function that defines the "DNA" of the stack. It synthesizes inputs to ensure environment parity and cost isolation, strictly adhering to the **IaC Engineering vs. Application Tiering** strategy defined in Section 7.1.

#### 8.3.1 Logic Transformation Matrix: Branch and Nomenclature Strategy

The Logic Engine applies distinct transformation rules based on the resource category. A critical feature is the **Branch Awareness** logic, which automatically segregates Engineering from Production resources.

| Resource Category | Logic Applied | Naming Pattern (ENG vs PRO) | Evidence (Source of Truth) |
| :--- | :--- | :--- | :--- |
| **Foundation** | RG naming follows the instance identity. | `rg-appcore-dne-dev` vs `rg-appcore-ne-pro` | [`03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) |
| **SaaS/PaaS** | Storage accounts lack dashes and use restricted lengths. | `stdnedev` vs `stnepro` | [`07-storage-account.tf`](./App-Core/terraform-manifests/modules/appcore_module/07-storage-account.tf) |
| **Compute** | App Services include the framework and branch context. | `app-back-dnedev` vs `app-back-nepro` | [`18-app-service-back-api.tf`](./App-Core/terraform-manifests/modules/appcore_module/18-app-service-back-api.tf) |
| **Identity** | Automated Service Principal mapping. | `appr-appcore-back-dnedev` | [`12-app-register-back-api.tf`](./App-Core/terraform-manifests/modules/appcore_module/12-app-register-back-api.tf) |
| **DNS** | Child zones are generated based on branch status. | `deng.enterprise.com` vs `apps.enterprise.com` | [`Shared-Infra/locals.tf`](./Shared-Infra/terraform-manifests/modules/dns_top_level_domain_module/locals.tf) |

#### 8.3.2 Branch Awareness and The "d" Prefix Logic (IaC Lab Mode)
The master switch for nomenclature is the Git branch detection.

- **High-Level Intent**: Ensure that IaC development work (in `develop` or feature branches) never conflicts with stable production naming, regardless of the target subscription.
- **Low-Level Implementation**:
  ```hcl
  # Source: App-Core/terraform-manifests/modules/appcore_module/03-locals.tf
  # This switch enables "Lab Mode" by adding a 'd' prefix for any branch other than main
  gitbranch = (var.gitbranch != "main") ? "d" : "" # d = develop branch , "" = main branch
  ```

  When the pipeline runs on the `develop` branch, every resource name starts with `d`, such as `stdnedev` (Engineering Storage) vs `stnepro` (Production Storage).

  This creates a **Shadow Infrastructure** (e.g., `stdnedev`) that mirrors the structure of official resources (`stnepro`) for testing purposes.

#### 8.3.3 Shared Infrastructure Mapping: Tier Segregation
The engine distinguishes between **Engineering (ENG)** and **Production (PRO)** Shared-Infra tiers, including non-standard environments.

- **PRO-Grade**: Environments `pro`, `dem` (Demo), and `res` (Research) are treated as **Production**.
- **ENG-Grade**: Environments `dev`, `qa`, `uat`, and `pre` are treated as **Engineering**.

- **High-Level Intent**: Apply production-grade security standards (Firewall, WAF, Private Link) to Demo and Research environments by mapping them to the PRO Shared-Infra tier.
- **Low-Level Implementation**:
  ```hcl
  # Source: App-Core/terraform-manifests/modules/appcore_module/03-locals.tf
  # PRO, DEM (Demo), and RES (Research) are treated as PRODUCTION-grade tiers
  sharedinfra_environment = (var.environment != "pro" && var.environment != "dem" && var.environment != "res") ? "eng" : "pro"
  ```

  **DNS Child Zone Dynamics:**
  ```hcl
    # Source: Day2-ops/terraform-manifests/modules/day2_ops_module/locals.tf
    dns_child_zone = (var.environment != "pro") ? "${local.gitbranch}eng":"${local.gitbranch}apps"
  ```

#### 8.3.4 Dynamic App Registration and FQDN Naming
To prevent identity collisions, even **Entra ID App Registrations** and **DNS Zones** follow the branch-aware logic.

- **Naming Pattern**: `appr-{product}-{service}-{prefix}{region}{env}`
- **DNS Pattern**: `${dns_prefix}${gitbranch}{env}.enterprise.com`
- **Technical Evidence**: Defined via the `suffix_name` and `appcore_dns_name` variables in [`App-Core/03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf). This ensures that an engineer testing a new AAD permission in `develop` branch creates a separate App Registration (`appr-...-dnedev`) rather than modifying the stable one.

### 8.4 Multi-Region Fan-Out: The Regional Logic
The architecture is designed for global scale, allowing for the independent activation of geographical footprints via Terraform "Feature Flags".

- **Activation Flags**: Managed in `.tfvars` files.
    - `deploy_Europe = true`: Activates the European stack.
    - `deploy_United_States = true`: Activates the North American stack.
- **Regional Nomenclature**:
  The Logic Engine synthesizes regional codes into every resource name to prevent global namespace collisions.

#### 8.4.1 Regional Short-Notation Matrix
| Region | Short Code | DNS Prefix | Example Resource |
| :--- | :---: | :---: | :--- |
| **North Europe** | `ne` | `ne` | `stdnedev` |
| **East US** | `us` | `us` | `stuspro` |
| **West Europe** | `we` | `we` | `stwedev` |

## 9. Architecture Blueprint: Visualizations and Deep-Dives

### 9.1 High-Fidelity Infrastructure Visualization and Traffic Flow

<details>
<summary><b>Click to expand: High-Fidelity Infrastructure Visualization and Traffic Flow</b></summary>

```mermaid
graph LR
    %% Class Definitions
    classDef hub fill:#1f4e79,stroke:#fff,stroke-width:2px,color:#fff
    classDef eng fill:#c55a11,stroke:#fff,stroke-width:2px,color:#fff
    classDef pro fill:#548235,stroke:#fff,stroke-width:2px,color:#fff
    classDef security fill:#7b7b7b,stroke:#fff,stroke-width:2px,color:#fff
    classDef storage fill:#2e75b6,stroke:#fff,stroke-width:1px,color:#fff
    classDef atlas fill:#4db33d,stroke:#fff,stroke-width:2px,color:#fff
    subgraph Hub ["Hub: Shared-Infra<br/><br/>(vnet-sharedinfra-pro)"]
        direction TB
        FW["Azure Firewall<br/>Premium"]
        DNS["Private DNS<br/>Resolver"]
        VPN["VPN Gateway"]
        subgraph HubSubnets ["Hub Subnets"]
            S_FW["AzureFirewallSubnet"]
            S_GW["GatewaySubnet"]
        end
    end
    subgraph ENG ["Engineering Spoke: ENG<br/><br/>(vnet-appcore-dnedev)"]
        direction TB
        subgraph VNet_ENG ["VNet-ENG"]
            AKS_E["aks-dnedev<br/>(Cluster)"]
            AS_Plan_E["plan-appcore-dnedev<br/>(Premium V3)"]
            subgraph Apps_ENG [App Services]
                direction TB
                APP_FRONT_E["app-front-dnedev<br/>(Angular)"]
                APP_BACK_E["app-back-dnedev<br/>(NestJS)"]
            end
            subgraph ENGSubnets [ENG Subnets]
                S_AKS_E["snet-aks-dnedev"]
                S_APP_E["snet-app-dnedev"]
                S_PE_E["snet-pe-dnedev"]
            end
            RT_E["rt-force-fw-dnedev<br/>(UDR: 0.0.0.0/0)"]
        end
        KV_E["kv-client-dnedev"]
    end
    subgraph PRO ["Production Spoke: PRO<br/><br/>(vnet-appcore-nepro)"]
        direction TB
        subgraph VNet_PRO ["VNet-PRO"]
            AKS_P["aks-nepro<br/>(Cluster)"]
            AS_Plan_P["plan-appcore-nepro<br/>(Premium V3)"]
            WAF["appgw-nepro<br/>+ WAF v2"]
            subgraph Apps_PRO [App Services]
                direction TB
                APP_FRONT_P["app-front-nepro<br/>(Angular)"]
                APP_BACK_P["app-back-nepro<br/>(NestJS / Java)"]
            end
            subgraph PROSubnets [PRO Subnets]
                S_AKS_P["snet-aks-nepro"]
                S_APP_P["snet-app-nepro"]
                S_AGW_P["snet-agw-nepro"]
                S_PE_P["snet-pe-nepro"]
            end
            subgraph PEndpoints_P [Private Endpoints]
                PE_DB_P["pe-cosmosdb-nepro"]
                PE_KV_P["pe-keyvault-nepro"]
                PE_SA_P["pe-storage-nepro"]
            end
            RT_P["rt-force-fw-nepro<br/>(UDR: 0.0.0.0/0)"]
        end
        KV_P["kv-client-nepro"]
    end
    subgraph Atlas ["External Cloud: MongoDB Atlas"]
        direction TB
        subgraph Atlas_ENG [Project: appcore-dnedev]
            DB_E["Cluster: appcore-dnedev"]
        end
        subgraph Atlas_PRO [Project: appcore-nepro]
            DB_P["Cluster: appcore-nepro"]
        end
    end
    VPN --- S_GW
    FW --- S_FW
    HubSubnets <==>|"VNet Peering"| VNet_ENG
    HubSubnets <==>|"VNet Peering"| VNet_PRO
    RT_E ==>|"Force Tunneling"| FW
    RT_P ==>|"Force Tunneling"| FW
    WAF -.->|"L7 / mTLS"| Apps_PRO
    WAF -.->|"L7 Routing"| AKS_P
    Apps_ENG -- "Internet Egress" --> DB_E
    Apps_PRO -- "Internet Egress" --> DB_P
    class Hub,HubSubnets,S_FW,S_GW,FW,DNS,VPN hub
    class ENG,VNet_ENG,AKS_E,AS_Plan_E,Apps_ENG,S_AKS_E,S_APP_E,S_PE_E,RT_E eng
    class PRO,VNet_PRO,AKS_P,AS_Plan_P,Apps_PRO,RT_P,S_AKS_P,S_APP_P,S_AGW_P,S_PE_P pro
    class KV_P,KV_E storage
    class WAF security
    class Atlas,Atlas_ENG,Atlas_PRO,DB_E,DB_P atlas
```

</details>

- **Strategic Overview (High-Level)**:
  This architecture implements a **Symmetrical Hub-Spoke model** to achieve absolute environment isolation while centralizing egress security. The Hub (Shared-Infra) acts as the single inspection point for all internet-bound traffic, enforcing a **Zero-Trust** posture. By mirroring the Engineering (ENG) and Production (PRO) spokes, we eliminate configuration drift and ensure environment parity across the delivery lifecycle.

- **Technical Implementation (Low-Level)**:
  - **Forced Tunneling (UDR)**: Workload subnets (`snet-aks-*`, `snet-app-*`) are associated with Route Tables that implement a `0.0.0.0/0` route with the **Azure Firewall Premium** IP as the next hop. This is evidenced in [`05-vnet.tf`](./App-Core/terraform-manifests/modules/appcore_module/05-vnet.tf).
  - **Naming Convention Synergy**: Resources use the `d` prefix for ENG (e.g., `vnet-appcore-dnedev`) and clean naming for PRO (e.g., `vnet-appcore-nepro`), as defined in [`03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf).
  - **Edge Security**: The **Application Gateway WAF v2** terminates SSL and routes traffic to Spokes over peering links, ensuring L7 protection for all public-facing services.

### 9.2 Global Traffic Engineering and Regional Failover

<details>
<summary><b>Click to expand: Global Traffic Engineering and Regional Failover</b></summary>

```mermaid
graph TB
    classDef global fill:#f5f5f5,stroke:#333,stroke-width:2px,color:#333
    classDef regional fill:#dae8fc,stroke:#6c8ebf,stroke-width:1px,color:#333
    classDef user fill:#eeeeee,stroke:#333,stroke-width:1px,color:#333
    USER((👤 Global User))
    AFD["<b>Azure Front Door Premium</b><br/>(Global Entry Point)"]
    subgraph EU_Stack ["European Stack (ne)"]
        AGW_EU["App Gateway + WAF v2<br/>(North Europe)"]
        APP_EU["App Service / AKS"]
    end
    subgraph US_Stack ["USA Stack (us)"]
        AGW_US["App Gateway + WAF v2<br/>(East US)"]
        APP_US["App Service / AKS"]
    end
    USER ==>|"HTTPS (Anycast)"| AFD
    AFD -- "Health Probe" --> AGW_EU
    AFD -- "Health Probe" --> AGW_US
    AFD -.->|"Route: Latency"| AGW_EU
    AFD -.->|"Route: Failover"| AGW_US
    AGW_EU --- APP_EU
    AGW_US --- APP_US
    class USER user
    class AFD global
    class EU_Stack,US_Stack,AGW_EU,AGW_US regional
```

</details>

### 9.3 App Service and Microservices Ecosystem

Detailed view of the polyglot application ecosystem (Angular, NestJS, Java) and its secure integration with MongoDB Atlas.

<details>
<summary><b>Click to expand: App Service and Microservices Ecosystem</b></summary>

```mermaid
graph LR
    %% Class Definitions
    classDef angular fill:#dd0031,stroke:#333,stroke-width:2px,color:#fff
    classDef nest fill:#e0234e,stroke:#333,stroke-width:2px,color:#fff
    classDef java fill:#007396,stroke:#333,stroke-width:2px,color:#fff
    classDef plan fill:#e1f5fe,stroke:#1f4e79,stroke-width:1px
    classDef atlas fill:#4db33d,stroke:#fff,stroke-width:2px,color:#fff
    classDef security fill:#fff2cc,stroke:#d6b656,stroke-width:1px
    %% PRODUCTION ENVIRONMENT
    subgraph PRO_Tier ["PRODUCTION ENVIRONMENT"]
        direction TB
        PLAN_P("<b>App Service Plan (PRO)</b><br/>plan-appcore-nepro")
        subgraph PRO_Apps ["Microservices (PRO)"]
            SPA_P["app-front-nepro<br/>(Angular / TS)"]
            API_P["app-back-nepro<br/>(NestJS / Node)"]
            INTEG_P["integration-svc-nepro<br/>(Java / SpringBoot)"]
        end
        KV_P{{"<b>Key Vault (PRO)</b><br/>kv-client-nepro"}}
        PLAN_P --- PRO_Apps
        API_P -.->|"Get Secret"| KV_P
    end
    %% ENGINEERING ENVIRONMENT
    subgraph ENG_Tier ["ENGINEERING ENVIRONMENT"]
        direction TB
        PLAN_E("<b>App Service Plan (ENG)</b><br/>plan-appcore-dnedev")
        subgraph ENG_Apps ["Microservices (ENG)"]
            SPA_E["app-front-dnedev<br/>(Angular / TS)"]
            API_E["app-back-dnedev<br/>(NestJS / Node)"]
            INTEG_E["integration-svc-dnedev<br/>(Java / SpringBoot)"]
        end
        KV_E{{"<b>Key Vault (ENG)</b><br/>kv-client-dnedev"}}
        PLAN_E --- ENG_Apps
        API_E -.->|"Get Secret"| KV_E
    end
    %% EXTERNAL DATA - MONGODB ATLAS
    subgraph Atlas_Cloud ["External Cloud:<br/>MongoDB Atlas"]
        direction TB
        subgraph Proj_PRO ["Project: appcore-nepro"]
            C_PRO[("Cluster: appcore-nepro")]
            AUTH_P["DB User Auth<br/>+ IP Whitelist"]
        end
        subgraph Proj_ENG ["Project: appcore-dnedev"]
            C_ENG[("Cluster: appcore-dnedev")]
            AUTH_E["DB User Auth<br/>+ IP Whitelist"]
        end
        AUTH_P --- C_PRO
        AUTH_E --- C_ENG
    end
    %% Logical Connections (Securized)
    API_P ==>|"1. Secure Egress"| AUTH_P
    INTEG_P ==>|"1. Secure Egress"| AUTH_P
    API_E ==>|"1. Secure Egress"| AUTH_E
    INTEG_E ==>|"1. Secure Egress"| AUTH_E
    %% Assign Classes
    class SPA_P,SPA_E angular
    class API_P,API_E nest
    class INTEG_P,INTEG_E java
    class PLAN_P,PLAN_E plan
    class Atlas_Cloud,Proj_PRO,Proj_ENG,C_PRO,C_ENG atlas
    class KV_P,KV_E,AUTH_P,AUTH_E security
```

</details>

- **Strategic Overview (High-Level)**:
  The ecosystem is built on a **Polyglot Microservices** philosophy. By using specialized frameworks (**NestJS** for orchestration and **Java/SpringBoot** for core integration), we optimize developer productivity while maintaining a consistent **Angular** frontend. The architecture ensures that each service is horizontally scalable and independently deployable.

- **Technical Implementation & Security (Low-Level)**:
  - **Runtime & Isolation**: All applications are deployed as **Linux Docker Containers** on **Premium V3 App Service Plans** ([`18-app-service-back-api.tf`](./App-Core/terraform-manifests/modules/appcore_module/18-app-service-back-api.tf)). Segregation between **PRODUCTION** and **ENGINEERING** tiers is enforced at the Service Plan level to prevent resource contention.
  - **MongoDB Atlas Securization**:
    - **Isolation**: Each Azure environment is mapped to a dedicated **MongoDB Atlas Project** (e.g., `appcore-nepro`).
    - **Authentication**: Backends authenticate using database users with secrets stored and rotated in **Azure Key Vault** ([`23-key-vault-clients.tf`](./App-Core/terraform-manifests/modules/appcore_module/23-key-vault-clients.tf)).
    - **Network Security**: Connection is restricted via **IP Whitelisting** (IP Access List) in Atlas, allowing traffic only from the NAT Gateways or Public IPs of the corresponding Azure Spokes.
  - **Identity Propagation**: User identity is maintained via **MSAL** on the frontend and the **OAuth 2.0 OBO (On-Behalf-Of) Flow** on the backend to propagate the security context to downstream services.

### 9.4 AKS and Machine Learning Inference Ecosystem

This sub-architecture details the high-performance compute layer dedicated to **ML Model Inference** within the AKS cluster, including its strict network isolation and DevSecOps integrations.

<details>
<summary><b>Click to expand: AKS and Machine Learning Inference Ecosystem</b></summary>

```mermaid
graph LR
    %% Class Definitions
    classDef k8s fill:#326ce5,stroke:#fff,stroke-width:2px,color:#fff
    classDef ai fill:#7030a0,stroke:#fff,stroke-width:2px,color:#fff
    classDef net fill:#eeeeee,stroke:#333,stroke-width:1px
    classDef security fill:#fff2cc,stroke:#d6b656,stroke-width:1px,color:#333
    subgraph VNet ["VNet: vnet-appcore-nepro"]
        direction LR
        subgraph AKS ["AKS Cluster: aks-nepro"]
            direction TB
            P_SYS("<b>System Node Pool</b><br/>Ingress / Core DNS")
            P_ML("<b>ML Node Pool (User)</b><br/>appspool002 (GPU/High-Mem)")
            P_SYS -.->|"L7 Routing"| P_ML
        end
        subgraph Subnets ["Network Isolation"]
            direction TB
            S_AKS["Subnet: aks-node-subnet"]
            S_PE["Subnet: pe-subnet"]
        end
    end
    subgraph Security ["DevSecOps and Data Silos"]
        direction TB
        ACR["<b>Azure Container Registry</b><br/>(Private ML Images)"]
        KV["<b>Azure Key Vault</b><br/>(Model Secrets/Keys)"]
        SA["<b>Azure Storage</b><br/>(Model Weights/Data)"]
    end
    %% Network mapping
    AKS --- S_AKS
    S_PE --- Security
    %% DevSecOps and Data Flows
    P_ML -.->|"1. AcrPull<br/>(Managed Identity)"| ACR
    P_ML ==>|"2. Get Secret<br/>(Workload Identity)"| KV
    P_ML ==>|"3. Fetch Weights<br/>(Private Link)"| SA
    class AKS,P_SYS k8s
    class P_ML ai
    class VNet,Subnets,S_AKS,S_PE net
    class Security,ACR,KV,SA security
```

</details>

- **Strategic Overview (High-Level)**:
  By segregating ML inference workloads into dedicated, purpose-built node pools (High-Memory or GPU-enabled), we ensure that resource-intensive AI models do not cause compute contention for core business APIs. The architecture enforces a strict **Zero-Trust** boundary: models are pulled from private registries, secrets are fetched dynamically via identity, and datasets are accessed exclusively through the Azure network backbone.

- **Technical Implementation & Security (Low-Level)**:
  - **Dedicated Node Pools (Compute Isolation)**: The ML pool (`appspool002`) is configured as a `User` mode pool utilizing powerful VMs (e.g., `Standard_E8as_v4` or N-Series GPU instances) with `enable_auto_scaling = true` (Min: 0, Max: 6). It is labeled with `"app" = "mljobs"` to ensure precise pod scheduling ([`08-aks-cluster-nodepool-002-enterprise-ml-jobs.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/08-aks-cluster-nodepool-002-enterprise-ml-jobs.tf)).
  - **Network Fabric**: The nodes and pods are injected directly into dedicated subnets (`vnet_subnet_id = azurerm_subnet.aks_nodes_data_plane.id` and `pod_subnet_id = azurerm_subnet.aks_pods_data_plane.id`), ensuring all egress traffic is subject to the UDR forcing it through the Azure Firewall Premium.
  - **DevSecOps Integration (Registry)**: The AKS cluster's Kubelet Managed Identity is programmatically granted the `AcrPull` RBAC role over the private Azure Container Registry (`acr-{env}`). This eliminates the need to manage Kubernetes ImagePullSecrets manually ([`14-rbac.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/14-rbac.tf)).
  - **Secure Data & Secrets (Private Link)**: When an ML pod spins up, it uses **Workload Identity** to securely authenticate against Azure Key Vault to retrieve decryption keys or external API tokens. It then fetches multi-gigabyte model weights from Azure Blob Storage via a **Private Endpoint**, guaranteeing that sensitive AI assets are never exposed to the public internet.

### 9.5 Scaling Intelligence: Autoscale and Elasticity

This architecture implements a **Four-Tier Scaling Model** to handle massive enterprise throughput while optimizing cost during idle periods.

- **Strategic Overview (High-Level)**:
  This architecture implements a **Multi-Layer Scaling Strategy** designed to handle unpredictable enterprise workloads. By combining automatic cluster expansion with fine-grained pod-level scaling, we ensure high availability during traffic spikes and extreme cost-efficiency during idle hours (GreenOps).

- **Technical Implementation (Low-Level - Reverse Engineering):**

#### 9.5.1 Cluster Autoscaler (CA) - The Compute Backbone
The AKS cluster is configured to automatically adjust the number of nodes in the system node pool based on resource requests.
- **Master Switch**: `enable_auto_scaling = true` in [`06-aks-cluster.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/06-aks-cluster.tf).
- **Profile Tuning**:
  - `expander = "most-pods"`: Logic that prioritizes nodes capable of scheduling the largest number of pending pods.
  - `scale_down_utilization_threshold = 0.5`: Triggers node removal when the average load drops below 50%, optimized for cost.

#### 9.5.2 Workload Scaling (HPA and VPA)
- **Horizontal Pod Autoscaler (HPA)**: Enforced via Helm values for core components like Nginx Ingress.
  - **Logic**: `targetCPUUtilizationPercentage = 50`, ensuring that new replicas are spawned before the existing ones reach exhaustion.
- **Vertical Pod Autoscaler (VPA)**: Utilized in the [`kube-prometheus-stack`](./Day2-ops/terraform-manifests/helm/kube-prometheus-stack/values.yaml) to automatically size monitoring pods based on historical metrics.

#### 9.5.3 App Service Elasticity
App Service Plans are configured with metric-based autoscale rules.
- **Evidence**: [`16-app-service-plan.tf`](./App-Core/terraform-manifests/modules/appcore_module/16-app-service-plan.tf).
- **Rules**: Scale-out triggered by **CPU > 70%** or **RAM > 80%**, maintaining a minimum of 2 instances in PRO for high availability.

#### 9.5.4 Scaling Strategy Comparison Matrix
| Tier | Component | Method | Metric | Source of Truth |
| :--- | :--- | :--- | :--- | :--- |
| **Compute (Nodes)** | AKS | **Autoscaler (CA)** | Pending Pods | [`06-aks-cluster.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/06-aks-cluster.tf) |
| **Compute (Pods)** | AKS | **HPA / VPA** | CPU / RAM / Metrics | [`Day2-ops/helm/`](./Day2-ops/terraform-manifests/helm/) |
| **PaaS (Web)** | App Service | **Scale-Out** | CPU > 70% | [`16-app-service-plan.tf`](./App-Core/terraform-manifests/modules/appcore_module/16-app-service-plan.tf) |
| **Edge (WAF)** | App Gateway | **Autoscale Units** | Throughput | [`21-app-gateway.tf`](./App-Core/terraform-manifests/modules/appcore_module/21-app-gateway.tf) |

### 9.6 Global CI/CD Pipeline Orchestration: The IaC Lifecycle

The repository acts as the **Central Control Plane** for the entire enterprise cloud estate. Infrastructure is deployed through a multi-tiered pipeline strategy that ensures architectural consistency, security compliance, and zero-drift environments.

- **High-Level Intent**: Automate the full lifecycle of the Hub-Spoke ecosystem, from foundational networking to application-level microservices, using a "Plan-First, Verify-Always" approach.

#### 9.6.1 Pipeline Architecture and Dependency Flow

Infrastructure must be provisioned in a specific order to satisfy network and identity dependencies. The following diagram illustrates the **Sequential Provisioning Logic**:

<details>
<summary><b>Click to expand: Pipeline Architecture and Dependency Flow</b></summary>

```mermaid
graph TD
    %% Class Definitions
    classDef foundation fill:#1f4e79,stroke:#fff,stroke-width:2px,color:#fff
    classDef platform fill:#5835CC,stroke:#fff,stroke-width:2px,color:#fff
    classDef workload fill:#548235,stroke:#fff,stroke-width:2px,color:#fff
    classDef ops fill:#7b7b7b,stroke:#fff,stroke-width:2px,color:#fff
    subgraph Tier1 [Layer 1: Foundation]
        P1["<b>1. Shared-Infra</b><br/>Hub, DNS, Firewall"]
    end
    subgraph Tier2 [Layer 2: Platform]
        P2["<b>2. AKS Cluster</b><br/>Control Plane, Nodepools"]
        P3["<b>3. App-Users</b><br/>Entra ID Groups and IAM"]
    end
    subgraph Tier3 [Layer 3: Workload]
        P4["<b>4. App-Core</b><br/>APIs, SPA, WAF, Cosmos"]
        P5["<b>5. App-Catalog</b><br/>Metadata Services"]
    end
    subgraph Tier4 [Layer 4: Operations]
        P6["<b>6. Day2-Ops</b><br/>Prometheus, Grafana, Helm"]
    end
    P1 ==> P2
    P1 ==> P4
    P2 ==> P4
    P2 ==> P6
    P3 -.-> P4
    class P1 foundation
    class P2,P3 platform
    class P4,P5 workload
    class P6 ops
```

</details>

#### 9.6.2 Pipeline Inventory and Matrix (IaC Lifecycle Order)

| Order | Pipeline Name | Responsibility | Orchestrator YAML (Source of Truth) |
| :--- | :--- | :--- | :--- |
| **1** | **Shared-Infra** | Foundational Hub-Spoke networking, Private DNS Zones, and Azure Firewall Premium. | [`Shared-Infra/01-terraform-provision-sharedinfra-pipeline.yml`](./Shared-Infra/01-terraform-provision-sharedinfra-pipeline.yml) |
| **2** | **AKS** | Managed Kubernetes Clusters (ENG/PRO), system/user node pools, and OIDC issuer setup. | [`AKS/01-terraform-provision-AKS-pipeline.yml`](./AKS/01-terraform-provision-AKS-pipeline.yml) |
| **3** | **App-Users** | Lifecycle management of Entra ID (Azure AD) users, security groups, and administrative roles. | [`App-Users/01-terraform-provision-appcore-users-pipeline.yaml`](./App-Users/01-terraform-provision-appcore-users-pipeline.yaml) |
| **4** | **App-Core** | Core Business Microservices (Angular/NestJS), Application Gateways (WAF v2), and Persistence. | [`App-Core/01-terraform-provision-appcore-pipeline.yml`](./App-Core/01-terraform-provision-appcore-pipeline.yml) |
| **5** | **App-Catalog** | Dynamic catalog services and metadata management for client analysis. | [`App-Catalog/01-terraform-provision-catalog3-pipeline.yml`](./App-Catalog/01-terraform-provision-catalog3-pipeline.yml) |
| **6** | **Day2-Ops** | Post-deployment orchestration: Helm-based monitoring stacks, Ingress controllers, and Dashboards. | [`Day2-ops/01-terraform-provision-day2ops-pipeline.yml`](./Day2-ops/01-terraform-provision-day2ops-pipeline.yml) |

#### 9.6.3 The "Immutable Deployment" Execution Flow

Every pipeline follows a strict **four-stage gate** to ensure that production is never compromised by unverified changes.

<details>
<summary><b>Click to expand: Immutable Deployment Execution Flow</b></summary>

```mermaid
sequenceDiagram
    autonumber
    participant Eng as 👤 Platform Engineer
    participant ADO as 🚀 Azure DevOps
    participant Azure as ☁️ Azure Cloud
    participant State as 💾 TF State (Blob)
    rect rgb(240, 240, 240)
        Note over Eng, State: STAGE 1: VALIDATION (Static Analysis)
        Eng->>ADO: Commit to Branch
        ADO->>ADO: terraform validate and fmt
    end
    rect rgb(232, 245, 233)
        Note over Eng, State: STAGE 2: PLAN (Deterministic Design)
        ADO->>State: Lease Lock
        ADO->>Azure: terraform plan -out=tfplan
        Azure-->>ADO: Plan Artifact Created
        ADO->>State: Release Lock
    end
    rect rgb(255, 243, 224)
        Note over Eng, State: STAGE 3: APPROVAL GATE (Manual Review)
        ADO->>Eng: Notification: "Plan ready for Review"
        Eng->>ADO: Approve Plan (ManualValidation@0)
    end
    rect rgb(225, 245, 254)
        Note over Eng, State: STAGE 4: APPLY (Immutable Change)
        ADO->>State: Lease Lock
        ADO->>Azure: terraform apply tfplan
        Azure-->>ADO: Resources Provisioned
        ADO->>State: Final State Push and Unlock
    end
```

</details>

### 9.7 Secure Secret Management and Pipeline Integration

This architecture implements a **Zero-Secret Pipeline** model, where credentials are never stored in the repository, hardcoded in YAML, or persistent on build agents. Secrets are treated as ephemeral assets retrieved *Just-In-Time* (JIT).

#### 9.7.1 The "Zero-Secret" Trust Fabric

<details>
<summary><b>Click to expand: Zero-Secret Trust Fabric</b></summary>

```mermaid
graph TB
    %% Class Definitions
    classDef vault fill:#f4b183,stroke:#333,stroke-width:2px,color:#333
    classDef ado fill:#0078d7,stroke:#fff,stroke-width:2px,color:#fff
    classDef agent fill:#eeeeee,stroke:#333,stroke-width:1px,color:#333
    classDef security fill:#fff2cc,stroke:#d6b656,stroke-width:1px,color:#333
    subgraph Security_Tier [Security Tier: Azure Cloud]
        direction TB
        KV["Azure Key Vault<br/>(kv-sharedinfra-pro)"]
        subgraph Secrets [Sensitive Data Silos]
            S1["KubeConfig Certs"]
            S2["DB Connection Strings"]
            S3["API Passwords"]
        end
    end
    subgraph Control_Plane [Control Plane: Azure DevOps]
        direction TB
        SC["Service Connection<br/>(Workload Identity / OIDC)"]
        VG["Variable Group<br/>(Link to KV enabled)"]
    end
    subgraph Build_Runtime [Execution Tier: Pipeline Agent]
        direction TB
        ENV["Environment Variables<br/>(Runtime Only)"]
        MASK["Log Scrubber<br/>(Secret Masking)"]
        TF["Terraform / Kubectl"]
    end
    %% Flow
    SC ==>|"1. Authenticate"| KV
    KV --- Secrets
    Secrets -.->|"2. Map JIT"| VG
    VG ==>|"3. Inject"| ENV
    ENV --- TF
    TF -.->|"4. Execution Logs"| MASK
    %% Assign Classes
    class KV,Secrets security
    class SC,VG ado
    class Build_Runtime,ENV,MASK,TF agent
```

</details>

#### 9.7.2 Secret Access and Governance Matrix

| Secret Category | Storage Location | Access Protocol | Source of Truth |
| :--- | :--- | :--- | :--- |
| **Pipeline Secrets** | `kv-sharedinfra-pro` | Workload Identity (OIDC) | [`Shared-Infra/01-pipeline.yml`](./Shared-Infra/01-terraform-provision-sharedinfra-pipeline.yml) |
| **Application Secrets** | `kv-{client}-{env}` | On-Behalf-Of (OBO) Flow | [`23-key-vault-clients.tf`](./App-Core/terraform-manifests/modules/appcore_module/23-key-vault-clients.tf) |
| **K8s Credentials** | `kv-sharedinfra-pro` | Azure AD RBAC | [`06-aks-cluster.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/06-aks-cluster.tf) |

#### 9.7.3 AKS "Triad" Certificate Provisioning and Day2 Lifecycle

A critical security bridge in this architecture is the manual/automated transition from **AKS Provisioning** to **AKS Configuration (Day2 Ops)**. Because the CI/CD agent needs cluster-admin rights to deploy Helm charts, we use a **Triple Certificate Auth** pattern.

1.  **Extraction**: Upon AKS creation, the `client-cert`, `client-key`, and `ca-cert` are extracted from the kubeconfig.
2.  **Vaulting**: These are stored as individual secrets in the Shared-Infra Key Vault.
3.  **Consumption**: Pipelines for [**Day2-ops**](./Day2-ops) and [**App-Catalog**](./App-Catalog) retrieve these JIT to authenticate the Helm and Kubernetes providers.

### 9.8 Automated Secret and Certificate Rotation

- **High-Level Strategic Intent**: Eliminate "Static Credential Risk" by ensuring that no password or certificate lives long enough to be effectively exploited.

#### 9.8.1 Secret Rotation Inventory Matrix

| Secret Type | Rotation Mechanism | Frequency | Evidence |
| :--- | :--- | :--- | :--- |
| **AAD App Passwords** | Terraform `time_rotating` | **7 Days** | [`14-app-register-secrets.tf`](./App-Core/terraform-manifests/modules/appcore_module/14-app-register-secrets.tf) |
| **TLS/SSL Certs** | KV Versionless Reference | Automatic | [`28-rbac-azurerm-clients.tf`](./App-Core/terraform-manifests/modules/appcore_module/28-rbac-azurerm-clients.tf) |
| **Service Tokens** | OAuth 2.0 Short-Lived JWT | **1 Hour** | [`App-Core/03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf) |

### 9.9 Backup, DR and Business Continuity Plan (BCP)

#### 9.9.1 Multi-Region Data Resiliency: Atlas vs. Cosmos DB (POC)

To ensure business continuity across geographical boundaries, the persistence layer utilizes a multi-cloud and multi-region replication strategy.

<details>
<summary><b>Click to expand: Multi-Region Data Resiliency: Atlas vs. Cosmos DB (POC)</b></summary>

```mermaid
graph LR
    %% Class Definitions
    classDef primary fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px,color:#333
    classDef poc fill:#fff3e0,stroke:#e65100,stroke-width:1px,color:#333,stroke-dasharray: 5 5
    classDef atlas fill:#4db33d,stroke:#fff,stroke-width:2px,color:#fff
    subgraph Atlas_Global ["Current Standard: MongoDB Atlas"]
        direction LR
        P_EU["Project: appcore-nepro<br/>(Cluster: NE)"]
        P_US["Project: appcore-uspro<br/>(Cluster: US)"]
        P_EU == "Cross-Project Sync" ==> P_US
    end
    subgraph Azure_POC ["POC Tier: Cosmos DB"]
        direction TB
        C_DB[("Cosmos DB Account<br/>(POC-Lab)")]
        C_REP[("Secondary Replica<br/>(Geo-Failover)")]
        C_DB -. "Internal Replication" .-> C_REP
    end
    class P_EU,P_US,Atlas_Global atlas
    class Azure_POC,C_DB,C_REP poc
```

</details>

### 9.10 Business Continuity Implementation Details
The architecture enforces data survival through automated vaulting and regional redundancy.
- **Persistence Backup**: Managed via **Azure Recovery Services Vault** ([`10-backup-policy.tf`](./App-Core/terraform-manifests/modules/appcore_module/10-file-share-clients-backup-policy.tf)), providing daily snapshots for client data shares.
- **Failover Sovereignty**: Cosmos DB (POC) and MongoDB Atlas are configured with multi-region write/read capabilities and **Automatic Failover** enabled.

## 10. Terraform Module Architecture: Domain-Driven Composition

### 10.1 Categorization: Why "Composite" over "Atomic"?

| Feature | Composite Architecture (This Repo) | Atomic Architecture (AVM) |
| :--- | :--- | :--- |
| **Speed of Delivery** | 🚀 High (One module call = Full Tier) | 🐢 Medium (Requires 10-20 calls) |
| **Standardization** | ✅ Strict (Standards baked into logic) | ⚠️ Loose (Depends on caller inputs) |
| **Maintenance** | 🛠 Focused (Update domain logic once) | 🔄 Heavy (Update dozens of dependencies) |
| **Business Fit** | **Agile Mid/Large Multinational** | **Fragmented Giant Enterprise** |

### 10.2 Master Ecosystem Inventory and Deployment Order

The following table serves as the **Source of Truth** for the entire ecosystem, mapping logical tiers to physical folders and defining their primary responsibilities and mandatory deployment sequence.

| Tier | Azure DevOps Repo | Mono-Repo Folder (Physical) | Logical Role & Primary Responsibility |
| :---: | :--- | :--- | :--- |
| **1** | `Shared-Infra` | [`/Shared-Infra`](./Shared-Infra/terraform-manifests/modules/) | **Foundation Backbone**: Private DNS Hub, Global Security (Defender) & Hub Log Analytics. |
| **1.5** | `App-Users` | [`/App-Users`](./App-Users/terraform-manifests/) | **Identity Governance**: Entra ID Users, Groups, Conditional Access & YAML-driven RBAC. |
| **2** | `AKS` | [`/AKS`](./AKS/terraform-manifests/modules/) | **Platform Hub**: Hardened AKS Clusters, ACR (Registry), VNets & Specialized Nodepools (ML/Spot). |
| **3** | `App-Catalog` | [`/App-Catalog`](./App-Catalog/terraform-manifests/modules/) | **Service Registry**: Metadata Catalog, PDF Renderers & MongoDB Atlas (Catalog). |
| **3** | `App-Core (POC)`| [`/App-Core/poc-cosmosdb-mongo`](./App-Core/poc-cosmosdb-mongo/) | **Next-Gen Data**: Cosmos DB for MongoDB API & Private Link (Network-Sovereign). |
| **3** | `App-Core` | [`/App-Core`](./App-Core/terraform-manifests/modules/) | **Business Workload**: WAF Traffic (AppGW), Backend APIs, Portal SPAs & MongoDB Atlas (Business). |
| **4** | `Day2-ops` | [`/Day2-ops`](./Day2-ops/terraform-manifests/modules/) | **Observability & Ingress**: Prometheus, Grafana, Kubecost, Nginx Ingress & K8s Dashboards. |
| **4** | `Integration-Service` | [`/Integration-Service`](./Integration-Service/) | **Hybrid Connectivity**: AppLink Signaling, mTLS Tunnels and Legacy On-Premise Links. |

### 10.3 Architectural Dependency Chain (Logical Hierarchy)

Although this repository uses isolated Terraform states for safety (Blast Radius control), it follows a strict **3-Tier Logical Hierarchy** derived from the inventory above. Each tier provides the "hook points" required by the next layer.

#### 10.3.1 Dependency Visualization

<details>
<summary><b>Click to expand: Dependency Visualization</b></summary>

```mermaid
graph TD
    classDef foundation fill:#1f4e79,stroke:#fff,stroke-width:2px,color:#fff
    classDef platform fill:#5835CC,stroke:#fff,stroke-width:2px,color:#fff
    classDef workload fill:#548235,stroke:#fff,stroke-width:2px,color:#fff
    classDef link fill:#f9f9f9,stroke:#333,stroke-width:1px,stroke-dasharray: 5 5
    subgraph Hierarchy ["Infrastructure Value Chain"]
        direction TB
        M1["<b>1. Foundation Hub</b><br/>(Network and DNS)"]
        M2["<b>2. Platform (AKS)</b><br/>(Compute and Orchestration)"]
        M3["<b>3. Workload (Apps)</b><br/>(APIs and Frontend)"]
        M1 ==>|"VNet and Subnet Hooks"| M2
        M2 ==>|"OIDC and Identity Hooks"| M3
        M1 -.->|"DNS and Cert Hooks"| M3
    end
    class M1 foundation
    class M2 platform
    class M3 workload
```

</details>

##### **Why this hierarchy?**
This "Stacking" approach allows for **Partial Lifecycle Management**. For example, you can perform maintenance on the `App-Core` layer (Tier 3) without risk of locking or impacting the `Shared-Infra` (Tier 1) backbone, ensuring maximum availability.

---


### 10.4 Internal Execution Flow (High-Fidelity Diagram)

Every major module in this repository follows a deterministic **5-Stage Execution Lifecycle**. This pattern ensures that logic is separated from provisioning, and that security is wired into the resource at the moment of creation.

#### 10.4.1 The 5-Stage Lifecycle Breakdown

1.  **Input Transformation (The Logic Engine)**: 
    Raw variables are ingested and transformed using `locals.tf`. This is where complex logic (like the `"d"` prefix for branches) is calculated before any resource is touched.
    *   **Evidence**: [`03-locals.tf`](./App-Core/terraform-manifests/modules/appcore_module/03-locals.tf).

2.  **Identity Generation (The Trust Anchor)**: 
    User-Assigned Managed Identities (MSI) and Entra ID (AAD) Applications are created. These serve as the "security context" for the subsequent resources.
    *   **Evidence**: [`11-app-register-front-spa.tf`](./App-Core/terraform-manifests/modules/appcore_module/11-app-register-front-spa.tf).

3.  **Networking Fabric (The Perimeter)**: 
    VNet integrations, subnets, and Private Endpoints are wired. No compute resource is deployed until its networking boundaries are defined.
    *   **Evidence**: [`05-vnet.tf`](./App-Core/terraform-manifests/modules/appcore_module/05-vnet.tf).

4.  **Resource Provisioning (The Core)**: 
    The primary resources (App Services, AKS Clusters, Databases) are instantiated, referencing the identities and networking defined in the previous stages.
    *   **Evidence**: [`18-app-service-back-api.tf`](./App-Core/terraform-manifests/modules/appcore_module/18-app-service-back-api.tf).

5.  **Access & RBAC Wiring (The Final Lock)**: 
    Role assignments and Key Vault access policies are applied to grant the newly created resources the minimum necessary permissions to operate.
    *   **Evidence**: [`27-rbac-azurerm.tf`](./App-Core/terraform-manifests/modules/appcore_module/27-rbac-azurerm.tf).

##### **Technical Lifecycle Visualization:**

<details>
<summary><b>Click to expand: Technical Lifecycle Visualization</b></summary>

```mermaid
graph TD
    classDef logic fill:#fff2cc,stroke:#d6b656,stroke-width:2px,color:#333
    classDef security fill:#f8cecc,stroke:#b85450,stroke-width:2px,color:#333
    classDef infra fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px,color:#333
    L1["<b>1. Input Transformation</b><br/>(Logic Engine / locals.tf)"]
    L2["<b>2. Identity Generation</b><br/>(MSI / App Registration)"]
    L3["<b>3. Networking Fabric</b><br/>(Subnets / Endpoints)"]
    L4["<b>4. Resource Provisioning</b><br/>(App Services / DBs)"]
    L5["<b>5. Access and RBAC Wiring</b><br/>(IAM / Vault Policies)"]
    L1 ==> L2
    L2 ==> L3
    L3 ==> L4
    L4 ==> L5
    class L1 logic
    class L2,L5 security
    class L3,L4 infra
```

</details>

---


### 10.5 Referential Attribute Linking

In this repository, we strictly avoid hardcoding resource IDs or names. Instead, we utilize **Referential Attribute Linking**—the practice of passing the output attribute of one resource directly as the input of another.

This principle is what we call **IaC Sovereignty**: the HCL code is the single source of truth that defines its own relationships, making the infrastructure self-contained and portable.

##### **Why it matters:**
1.  **Implicit Dependency Graph**: Terraform automatically calculates the execution order. It knows it must create the `Subnet` before the `App Service` because the latter requires the `subnet_id` attribute.
2.  **State Integrity**: By referencing attributes (like `.id` or `.name`), we ensure that if a resource name changes or is recreated, all dependent resources are updated automatically without manual intervention.
3.  **No "Data Source" Spaghetti**: Within the same module, we never use `data` blocks to lookup resources we just created. This reduces API calls and prevents "Chicken and Egg" deployment errors.

##### **Comparative Visualization (Bad vs Good Practice):**

<details>
<summary><b>Click to expand: Comparative Visualization (Bad vs Good Practice)</b></summary>

```mermaid
graph TD
    subgraph Bad_Practice ["❌ Hardcoding (Fragile)"]
        H1["Resource: AppService"]
        H2["'Hardcoded_Subnet_ID'"]
        H1 -.->|Manual Link| H2
        note1["Risk: Link breaks if<br/>ID changes in Azure"]
    end
    subgraph Good_Practice ["✅ Referential Linking (Sovereign)"]
        R1["Resource: Subnet"]
        R2["Resource: AppService"]
        R2 ==>|"subnet_id = azurerm_subnet.net.id"| R1
        note2["Benefit: Terraform manages<br/>the lifecycle link"]
    end
    classDef bad fill:#f8cecc,stroke:#b85450,color:#333
    classDef good fill:#d5e8d4,stroke:#82b366,color:#333
    class Bad_Practice bad
    class Good_Practice good
```

</details>

### 10.6 Real-World Code Evidence
*   **App Service Plan Link**: In [`18-app-service-back-api.tf`](./App-Core/terraform-manifests/modules/appcore_module/18-app-service-back-api.tf), the `service_plan_id` is linked directly to the plan's attribute: `service_plan_id = azurerm_service_plan.appcore_service_plan.id`.
*   **WAF Policy Link**: In [`21-app-gateway.tf`](./App-Core/terraform-manifests/modules/appcore_module/21-app-gateway.tf), the Application Gateway references the WAF Policy ID and the Public IP ID dynamically.
*   **Identity Wiring**: Managed Identities and Role Assignments (RBAC) are wired using `.principal_id` and `.id` attributes in [`27-rbac-azurerm.tf`](./App-Core/terraform-manifests/modules/appcore_module/27-rbac-azurerm.tf).

##### **Validated References:**
*   **[Terraform: Resource Attributes](https://developer.hashicorp.com/terraform/language/resources/syntax#resource-attributes)**
*   **[Terraform: Implicit Dependencies](https://developer.hashicorp.com/terraform/language/resources/behavior#dependencies)**
*   **[Azure: App Service VNet Integration Logic](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration)**

### 10.7 Orchestration Strategy

The repository transitions from an **External Orchestration** model (Legacy) to a **Native HCL Orchestration** model (2026 Standard).

##### **A. Current Implementation (Pipeline-Driven)**
Dependencies are managed externally via Azure DevOps. Each layer is isolated, requiring sequential execution and remote data lookups.

<details>
<summary><b>Click to expand: Current Implementation (Pipeline-Driven)</b></summary>

```mermaid
graph LR
    classDef ados fill:#dae8fc,stroke:#6c8ebf,stroke-width:1px
    classDef state fill:#f5f5f5,stroke:#666,stroke-width:1px,stroke-dasharray: 5 5
    ADO["<b>Azure DevOps</b><br/>(External Orchestrator)"]
    S1[("State: Shared")]
    S2[("State: AKS")]
    S3[("State: Apps")]
    ADO --- P1["Step 1: Infra"]
    ADO --- P2["Step 2: AKS"]
    ADO --- P3["Step 3: Apps"]
    P1 ==> S1
    P2 ==> S2
    P3 ==> S3
    S2 -.->|data lookup| S1
    S3 -.->|data lookup| S2
    class ADO ados
    class S1,S2,S3 state
```

</details>

##### **B. Future Vision (Native Terraform Stacks)**
Dependencies are natively understood by Terraform. A single logic object orchestrates all components with automatic parallelization and unified planning.

<details>
<summary><b>Click to expand: Future Vision (Native Terraform Stacks)</b></summary>

```mermaid
graph LR
    classDef stack fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    TS{"<b>Terraform Stack</b><br/>(Native HCL Engine)"}
    C1[Component: Shared]
    C2[Component: AKS]
    C3[Component: Apps]
    TS ==> C1
    TS ==> C2
    TS ==> C3
    C1 -- "direct link" --> C2
    C2 -- "direct link" --> C3
    class TS stack
```

</details>

For a deep-dive technical analysis of this shift, refer to:
👉 **[Doc 01: Enterprise Architecture Strategy 2026 - Section 6](./docs/111-ARCHITECTURE_2026.md#5-deep-dive-terraform-stacks-2026-vs-pipeline-orchestration)**

### 10.8 Advanced Architectural Patterns

#### 10.8.1 Data Transformation: YAML-Driven IaC
The platform goes beyond simple variable inputs by utilizing **YAML-Driven Orchestration** for complex identity management.
- **The Logic**: Instead of defining each user manually, the `App-Users` module ingests structured YAML files.
- **Reverse Engineering Evidence**: In [`App-Users/06-locals.tf`](./App-Users/terraform-manifests/06-locals.tf), we utilize nested `flatten()` functions to parse multi-layered user objects.
- **Strategic Benefit**: This allows the "Business" (e.g., HR or Security departments) to manage user access via simple YAML commits without touching core Terraform logic.

#### 10.8.2 Advanced RBAC Matrixing and Granular Control
The repository implements a **Decoupled Identity Mapping** strategy to manage permissions at scale.
- **Implicit Standardization**: Role assignments are derived from the **Logical Tiers**. For example, the Kubelet identity of the AKS cluster is programmatically granted `AcrPull` on the registry without human intervention.
- **Evidence**: [`14-rbac.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/14-rbac.tf).
  ```hcl
  resource "azurerm_role_assignment" "aks_acr_pull" {
    principal_id                     = azurerm_kubernetes_cluster.aks.kubelet_identity[0].object_id
    role_definition_name             = "AcrPull"
    scope                            = azurerm_container_registry.acr.id
  }
  ```
- **Impact**: This "Self-Healing Identity" pattern ensures that every new cluster is automatically wired to its registry, fulfilling the Zero-Trust requirement of **Automatic Least Privilege**.

#### 10.8.3 Collection-Driven Scaling Logic
The repository utilizes advanced HCL patterns to handle enterprise-scale workloads.
- **Dynamic Orchestration**: Every backend pool, listener, and rule in the Application Gateway is generated via **Dynamic Blocks** iterating over client collections.
- **Evidence**: [`21-app-gateway.tf`](./App-Core/terraform-manifests/modules/appcore_module/21-app-gateway.tf).

### 10.9 Repository Engineering Metrics and Analytics

| Domain / Stack | Terraform Resources | YAML Pipelines | TFVars Files | Total Files |
| :--- | :---: | :---: | :---: | :---: |
| **`App-Core`** | 133 | 23 | 14 | 146 |
| **`App-Catalog`** | 43 | 13 | 10 | 61 |
| **`AKS Hub`** | 27 | 20 | 4 | 49 |
| **`Shared-Infra`** | 22 | 19 | 4 | 57 |
| **`Day2 Ops`** | 26 | 43 | 4 | 78 |
| **`Integration`** | 0 | 37 | 0 | 106 |
| **`Identity (Users)`** | 8 | 18 | 0 | 38 |
| **`TOTAL`** | **259** | **173** | **36** | **535** |

#### 10.9.1 Visual Distribution Analysis
| 1. Terraform Resources | 2. YAML Pipelines | 3. Total Files |
| :---: | :---: | :---: |
| See Chart Below | See Chart Below | See Chart Below |

##### . Terraform Resources
<details>
<summary><b>Click to expand: Resource Distribution Analysis</b></summary>

```mermaid
pie title "Resources"
    "App-Core" : 133
    "App-Catalog" : 43
    "AKS Hub" : 27
    "Shared-Infra" : 22
    "Others" : 34
```

</details>

##### . YAML Pipelines
<details>
<summary><b>Click to expand: Pipeline Distribution Analysis</b></summary>

```mermaid
pie title "Pipelines"
    "Day2 Ops" : 43
    "Integration" : 37
    "App-Core" : 23
    "AKS Hub" : 20
    "Others" : 50
```

</details>

##### . Total Files
<details>
<summary><b>Click to expand: File Distribution Analysis</b></summary>

```mermaid
pie title "Total Files"
    "App-Core" : 146
    "Integration" : 106
    "Day2 Ops" : 78
    "App-Catalog" : 61
    "Others" : 144
```

</details>

## 11. Engineering Strategy: Federated Multi-Repo vs. Mono-Repo

This repository implements a **Hybrid Repository Strategy**. While presented as a **Mono-Repo** on GitHub, it was designed using a **Federated Multi-Repo** architecture.

### 11.1 The "Enterprise Stack" Pattern
In production, each tier defined in the **[Master Inventory (Section 10.2)](#102-master-ecosystem-inventory-and-deployment-order)** exists as a separate repository to ensure isolation.

<details>
<summary><b>Click to expand: Enterprise Stack Pattern</b></summary>

```mermaid
graph LR
    classDef repo fill:#f9f9f9,stroke:#333,stroke-width:2px
    SI["<b>Repo: Shared-Infra</b><br/>(Network Backbone)"] ==> AKS["<b>Repo: AKS</b><br/>(Compute Hub)"]
    AKS ==> CORE["<b>Repo: App-Core</b><br/>(Business APIs)"]
    CORE -.-> CAT["<b>Repo: App-Catalog</b><br/>(Metadata)"]
    class SI,AKS,CORE,CAT repo
```

</details>

### 11.2 Architecture Comparison Matrix

| Feature | Federated Multi-Repo (Production) | Mono-Repo (GitHub/Distribution) |
| :--- | :--- | :--- |
| **RBAC** | Fine-grained (Identity team only manages `App-Users`) | All-or-nothing access |
| **State Lock** | Independent per stack (No team blocking) | Potential for global state contention |
| **Blast Radius** | Minimized (Pipelines are isolated) | High (One typo can affect global CI) |
| **CI/CD Speed** | Fast (Only changed stack runs) | Slower (Requires complex filtering) |
| **Versioning** | Semantic tags per component | Global versioning |
| **Context** | Harder to see the "Big Picture" | **Excellent** (Total architectural visibility) |

**Conclusion**: We use **Multi-Repo** for development to ensure security and isolation, but we publish as a **Mono-Repo** to provide a "Single Pane of Glass" for architects to understand the entire ecosystem.

### 11.3 Implementation Evidence: The Decoupling Logic

- **State Decoupling**: Each stack maintains its own `terraform.tfstate` file stored in a centralized, locked Azure Storage Container. This prevents a single lock from blocking the entire engineering team.
- **Referential Integrity**: Downstream stacks (like `App-Core`) consume outputs from upstream stacks (like `Shared-Infra`) via **Data Sources** or **Pipeline Variables**, ensuring network IDs are always consistent.
- **Cross-Repo Promotion**: Changes are promoted through versioned module tags, allowing for "Canary Infrastructure" deployments.

## 12. DevSecOps: Identity, Secrets and OAuth Flow

### 12.1 Governance-First Identity Model
We move beyond basic secret management into a **Governance-First** model where identity is the primary perimeter.

#### 12.1.1 OAuth 2.0 and OBO Flow Deep-Dive

To protect downstream databases (MongoDB Atlas), we utilize the **On-Behalf-Of (OBO)** flow. The backend API never uses a "Master Service Account"; instead, it exchanges the user's JWT for a scoped token.

<details>
<summary><b>Click to expand: OAuth 2.0 and OBO Flow Deep-Dive</b></summary>

```mermaid
sequenceDiagram
    participant User as 👤 End User
    participant AAD as 🔑 Microsoft Entra ID
    participant API as ⚙️ Backend API
    participant KV as 🔐 Key Vault
    User->>AAD: Login Request
    AAD-->>User: JWT (Scp: user_impersonation)
    User->>API: Request with JWT
    API->>AAD: Exchange JWT for OBO Token
    AAD-->>API: OBO Token (impersonating User)
    API->>KV: Secret Retrieval (Compound ID check)
    KV-->>API: Secret (MongoDB ConnString)
    API-->>User: Response
```

</details>

#### 12.1.2 Advanced DevSecOps: The Compound Identity Model
Access to client-specific sensitive data is governed by a **Dual-Lock mechanism** known as **Compound Identity** (Application-plus-User).

- **The Logic**: A Key Vault secret is only released if the request satisfies TWO conditions simultaneously:
  1. **The Caller**: Must be the authorized **App-Core Backend API** Managed Identity (`application_id`).
  2. **The User**: Must be a human user belonging to a specific **Security Principal Group** (`object_id`).
- **Implementation**: This is enforced via `azurerm_key_vault_access_policy` where both `application_id` and `object_id` are defined. This prevents "Identity Theft" by a rogue application or "Direct Access" by an unauthorized user.
- **Evidence**: [`23-key-vault-clients.tf`](./App-Core/terraform-manifests/modules/appcore_module/23-key-vault-clients.tf).
  ```hcl
  resource "azurerm_key_vault_access_policy" "compound_identity" {
    key_vault_id   = azurerm_key_vault.client.id
    application_id = azuread_service_principal.api.application_id # Condition 1
    object_id      = azuread_group.authorized_users.object_id     # Condition 2
    secret_permissions = ["Get", "List"]
  }
  ```

### 12.2 Identity Flow and OAuth Deep-Dive
The [**On-Behalf-Of (OBO)**](./App-Core/terraform-manifests/modules/appcore_module/12-app-register-back-api.tf) flow ([MS Ref](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)) is the cornerstone of our multi-tenant security.

### 12.3 Token Comparison Table
| Token Type | Issuer | Life | Scope | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **ID Token** | Entra ID | 1hr | [`openid`](./App-Core/terraform-manifests/modules/appcore_module/11-app-register-front-spa.tf) ([MS Ref](https://learn.microsoft.com/en-us/entra/identity-platform/scopes-oidc#openid-connect-scopes)), [`profile`](./App-Core/terraform-manifests/modules/appcore_module/11-app-register-front-spa.tf) ([MS Ref](https://learn.microsoft.com/en-us/entra/identity-platform/scopes-oidc#profile-scope)) | User Identification (Frontend) |
| **Access Token** | Entra ID | 1hr | [`user_impersonation`](./App-Core/terraform-manifests/modules/appcore_module/12-app-register-back-api.tf) ([MS Ref](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)) | Calling Backend API |
| **OBO Token** | Entra ID | 1hr | [`https://vault.azure.net/.default`](./App-Core/terraform-manifests/modules/appcore_module/12-app-register-back-api.tf) ([MS Ref](https://learn.microsoft.com/en-us/azure/key-vault/general/authentication#authentication-in-a-backend-service)) | Backend calling Key Vault as User |

### 12.4 Technical Flow Constraints
- **Application ID URI**: Must be unique per environment (`api://appcore-back-dnedev`).
- **Claim Validation**: The backend validates the `iss` (Issuer) and `aud` (Audience) claims before requesting the OBO exchange.

## 13. Zero-Trust Identity and OIDC Flow (Secretless CI/CD)

We eliminate the most common attack vector in CI/CD: **Long-lived Service Principal Secrets**. By implementing **OpenID Connect (OIDC)**, the pipeline "trades" a short-lived token from Azure DevOps for an Azure access token.

### 13.1 The Workload Identity Trust Chain

<details>
<summary><b>Click to expand: Workload Identity Trust Chain</b></summary>

```mermaid
sequenceDiagram
    participant ADO as 🚀 Azure DevOps
    participant Entra as 🔑 Microsoft Entra ID
    participant Azure as ☁️ Azure Resource
    ADO->>Entra: 1. Request Token (OIDC JWT)
    Entra->>Entra: 2. Validate Federated Identity Subject
    Entra-->>ADO: 3. Ephemeral Access Token (60 min)
    ADO->>Azure: 4. Execute Terraform Apply
    Azure-->>ADO: 5. Provisioned / Updated
```

</details>

### 13.2 Workload Identity Federation (OIDC) Evidence
The platform enforces `use_oidc = true` across all core providers to ensure that build agents are always secretless.

> [!NOTE]
> The `use_oidc = true` configuration below illustrates the target Vision 2026 pattern implemented in **[nubenetes/terraform-azure-devops-agentic](https://github.com/nubenetes/terraform-azure-devops-agentic)**. The `.tf` manifests and YAML pipelines in this baseline repository (`nubenetes/terraform-azure-devops`) preserve the original ~2023 Service Principal configuration for historical fidelity.

- **Trust Subject Pattern**: `sc://{organization}/{project}/{service_connection}`.
- **Terraform Provider Configuration**:
  ```hcl
  # providers.tf
  provider "azurerm" {
    use_oidc = true # Enables OIDC JIT Authentication
  }
  ```

## 14. Security-by-Design Checklist

This repository undergoes automated security scanning to ensure compliance with the **Enterprise Security Guardrails**. For a high-fidelity technical deep-dive into the implementation of these controls (Private Link, Forced Egress, CMK, DDoS), please refer to the dedicated document:

👉 **[Doc 15: Security-by-Design Checklist](./docs/324-SECURITY_BY_DESIGN_CHECKLIST.md)**


## 15. GreenOps and Sustainability

Sustainability is treated as a first-class citizen through **Carbon-Aware Engineering**.

- **AKS Scale-to-Zero**: User node pools (ML/Jobs) are configured with `min_count = 0`, ensuring we consume zero energy when inference jobs are not running.
- **Spot Instances**: Integration of **Azure Spot VMs** in [`11-aks-cluster-nodepool-004-spot.tf`](./AKS/terraform-manifests/modules/sharedinfra_aks_module/11-aks-cluster-nodepool-004-spot.tf) for non-critical pods, utilizing "waste" capacity at a 70-90% discount.
- **Log Retention Governance**: Granular retention policies (30 days vs 90 days) reduce the "Cold Storage" energy footprint in Azure datacenters.
- **Geographical Selection**: Prioritizing regions like **North Europe** and **West Europe** which have high availability of renewable energy sources.

---

## 16. Validated Reference Library (Official and Community)

This library provides a curated list of authoritative resources that form the technical and strategic foundation of this architecture.

### 16.1 Foundational and Governance
*   **[Microsoft Cloud Adoption Framework (CAF)](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/)**: Best practices for cloud adoption.
*   **[Azure Well-Architected Framework (WAF)](https://learn.microsoft.com/en-us/azure/architecture/framework/)**: Five pillars of architectural excellence.
*   **[Enterprise-Scale Landing Zones](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/enterprise-scale/)**: Design principles for large-scale Azure environments.

### 16.2 Infrastructure as Code (Terraform)
*   **[Terraform Standard Module Structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)**: Official guidance on module design.
*   **[Terraform Stacks (Vision 2026)](https://developer.hashicorp.com/terraform/cloud-docs/stacks)**: The future of native HCL orchestration.
*   **[Azure Verified Modules (AVM)](https://azure.github.io/Azure-Verified-Modules/)**: Industry-standard library for Azure resources.
*   **[Terraform Best Practices](https://www.terraform-best-practices.com/)**: Community-driven guide for scalable IaC.
*   **[nubenetes/terraform-azure-devops-agentic](https://github.com/nubenetes/terraform-azure-devops-agentic)**: Modernized 2026 agentic edition (`Terraform ~> 1.15.0`, `azurerm ~> 4.67.0`, secretless OIDC, Microsoft CAF Dec-2026 without AVM, and 5-Pillar Azure WAF Dec-2026).

### 16.3 Security and Zero-Trust Identity
*   **[Microsoft Zero Trust Model](https://www.microsoft.com/en-us/security/business/zero-trust)**: Principles of verify explicitly, least privilege, and assume breach.
*   **[OAuth 2.0 On-Behalf-Of (OBO) Flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)**: Securing multi-tier service calls.
*   **[Workload Identity Federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)**: Eliminating secrets in AKS and CI/CD.
*   **[OWASP Top 10 Security Risks](https://owasp.org/www-project-top-ten/)**: Essential guide for web application security.

### 16.4 Networking and Traffic Orchestration
*   **[Hub-Spoke Topology in Azure](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/hybrid-networking/hub-spoke)**: Standard reference for regional network design.
*   **[Azure Private Link Deep-Dive](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview)**: Keeping traffic within the Microsoft backbone.
*   **[WAF Policy Orchestration](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview)**: Managing edge protection at scale.

### 16.5 Compute and Kubernetes (AKS)
*   **[AKS Baseline Architecture](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/containers/aks/baseline-aks)**: Production-ready cluster design.
*   **[Azure CNI Overlay](https://learn.microsoft.com/en-us/azure/aks/azure-cni-overlay)**: Advanced networking for high-density pod environments.
*   **[Helm: The Package Manager for Kubernetes](https://helm.sh/docs/)**: Managing complex K8s application lifecycles.

### 16.6 SRE, FinOps and Sustainability
*   **[The Google SRE Book](https://sre.google/sre-book/table-of-contents/)**: Foundational principles of Site Reliability Engineering.
*   **[Azure Monitor Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)**: Centralized observability for Azure resources.
*   **[FinOps Foundation](https://www.finops.org/)**: Cloud financial management best practices.
*   **[Infracost: Cloud Cost Estimates for Terraform](https://www.infracost.io/)**: Integrating cost visibility into CI/CD pipelines.
*   **[Green Software Foundation](https://greensoftware.foundation/)**: Carbon-aware engineering standards.


### 16.7 Community and Expert Influences
Special recognition to the experts whose architectural patterns influenced this repository:
*   **[John Savill](https://www.youtube.com/@ntfaqguy)**: Masterclass in Azure Networking and Identity.
*   **[Kalyan Reddy Daida](https://stacksimplify.com/)**: Founder of **StackSimplify** and author of the foundational AKS Masterclass patterns. Source code available at **[GitHub/stacksimplify](https://github.com/stacksimplify)**.
*   **[Sam Cogan](https://samcogan.com/)**: Azure governance and Multi-subscription strategies.
*   **[Chris Pietschmann](https://build5nines.com/)**: Terraform Feature Flag patterns.
*   **[Mark Tinderholt](https://medium.com/@marktinderholt)**: Principal Architect at Microsoft and creator of **Azure Terraformer**. Author of the book *[Mastering Terraform](https://marktinderholt.com/books/mastering-terraform)*. A leading expert in Azure IaC automation, sharing deep technical analysis via **[marktinderholt.com](https://marktinderholt.com)**, **[YouTube](https://www.youtube.com/@AzureTerraformer)**, **[LinkedIn](https://www.linkedin.com/in/marktinderholt/)**, and **[X.com](https://x.com/MarkTinderholt)**.
*   **[Ned Bellavance](https://www.nedinthecloud.com/)**: Founder of **Ned in the Cloud LLC**, Microsoft MVP, and HashiCorp Ambassador. Author of the *[Terraform Certified Associate Preparation Guide](https://www.nedinthecloud.com/books/)* and creator of dozens of Pluralsight courses. A recognized voice in the IaC community, sharing expert insights via **[YouTube](https://www.youtube.com/c/NedintheCloud)**, **[LinkedIn](https://www.linkedin.com/in/ned-bellavance-ba68a52)**, and his podcast **Day Two Cloud**.


[➡️ Next: Architecture Strategy 2026](./docs/111-ARCHITECTURE_2026.md)

---

*Technical Documentation: Enterprise Cloud Infrastructure and DevSecOps Patterns | Vision 2026 Architectural Guide*

---