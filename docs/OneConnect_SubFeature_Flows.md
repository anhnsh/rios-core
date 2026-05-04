# OneConnect Operation Mid-office — Sub-feature Interaction Flows

> **Purpose:** Internal documentation showing how sub-features across 5 pillars interact in real business scenarios.
> **Reference:** PVI Digital Channel Distribution Solution deck (Apr 2026), companion to `OneConnect_Operation_MidOffice_SubFeatures.xlsx`.
> **Notation:** Numbers in parentheses (e.g., `1.1`, `2.4`) reference sub-feature IDs in the Excel workbook.

---

## Table of Contents

1. [End-to-End Customer Journey: First Purchase](#1-end-to-end-customer-journey-first-purchase)
2. [Product Setup Flow: From Concept to Sellable Product](#2-product-setup-flow-from-concept-to-sellable-product)
3. [Quotation & Policy Issuance Flow](#3-quotation--policy-issuance-flow)
4. [Renewal Lifecycle](#4-renewal-lifecycle)
5. [Sales Campaign Execution](#5-sales-campaign-execution)
6. [Customer 360: Data Sources & Consumers](#6-customer-360-data-sources--consumers)
7. [Cross-Pillar Architecture: Big Picture](#7-cross-pillar-architecture-big-picture)

---

## 1. End-to-End Customer Journey: First Purchase

Shows how a new customer flows through the system from marketing touch to active policy — touching all 5 pillars.

```mermaid
flowchart TD
    Start([Customer sees Tet promo ad]) --> Land[4.5 Landing page H5]
    Land --> Lead{Customer interested?}
    Lead -->|No| Exit([Drop off, tracked in 4.7])
    Lead -->|Yes| KYC[5.2 KYC verification<br/>CCCD + selfie + liveness]

    KYC --> KYCResult{KYC pass?}
    KYCResult -->|Fail| ManualReview[Manual review queue]
    KYCResult -->|Pass| CustomerCreate[5.1 Create C360 profile]

    CustomerCreate --> Consent[5.7 Capture consent<br/>marketing/data/sharing]
    Consent --> Quote[2.4 Real-time quote calc]
    Quote --> Promo{4.2 Promo code<br/>TET2026 applied?}
    Promo -->|Yes| Discount[2.6 Apply discount]
    Promo -->|No| Tax
    Discount --> Tax[2.8 Calculate VAT]
    Tax --> Breakdown[2.5 Premium breakdown<br/>per coverage]

    Breakdown --> Customer{Customer accepts?}
    Customer -->|No| SaveQuote[2.10 Save quote<br/>for follow-up]
    Customer -->|Yes| UW[1.10 Underwriting rules]

    UW --> UWResult{Auto-approve?}
    UWResult -->|Refer| HumanUW[Human underwriter review]
    UWResult -->|Approve| Bind[3.1 Bind policy]

    Bind --> CoverNote[3.2 Generate cover note<br/>for immediate use]
    CoverNote --> PolicyDoc[3.3 Generate policy PDF]
    PolicyDoc --> Audit[3.12 Audit trail entry]
    Audit --> Tier[5.10 Update tier status<br/>Bronze → Silver?]
    Tier --> Track[4.7 Track conversion<br/>vs campaign budget]
    Track --> End([Customer onboarded<br/>active policy])

    HumanUW --> UWResult
    ManualReview --> KYCResult
    SaveQuote --> Recontact[5.6 Log to comm history<br/>follow-up scheduled]
    Recontact --> End2([Pipeline lead])

    classDef pillar1 fill:#FFE5D4,stroke:#C0392B
    classDef pillar2 fill:#D4EDDA,stroke:#27AE60
    classDef pillar3 fill:#D1ECF1,stroke:#0C5460
    classDef pillar4 fill:#FFF3CD,stroke:#856404
    classDef pillar5 fill:#E2D4F0,stroke:#6F42C1

    class UW pillar1
    class Quote,Discount,Tax,Breakdown,SaveQuote pillar2
    class Bind,CoverNote,PolicyDoc,Audit pillar3
    class Land,Promo,Track pillar4
    class KYC,CustomerCreate,Consent,Tier,Recontact pillar5
```

**Color legend:** 🟧 Pillar 1 Product Factory · 🟩 Pillar 2 Quotation · 🟦 Pillar 3 Policy Admin · 🟨 Pillar 4 Sales Campaign · 🟪 Pillar 5 Customer Management

---

## 2. Product Setup Flow: From Concept to Sellable Product

Shows the internal workflow that happens BEFORE any customer can buy — pure Pillar 1 with handoff to Pillar 2.

```mermaid
flowchart LR
    Idea([Product Manager has idea<br/>'EV Auto Insurance']) --> Template{1.5 Use template?}

    Template -->|Yes| Clone[Clone existing template]
    Template -->|No| FromScratch[Start from scratch]

    Clone --> Step1
    FromScratch --> Step1

    Step1[1.6 Step 1<br/>General Info] --> Step2[1.6 Step 2<br/>Insurance Protection]
    Step2 --> Hierarchy[1.1 Define 5-level hierarchy<br/>Basic → Coverage Class →<br/>Item → Plan → Sales Product]

    Hierarchy --> Clauses[1.2 Pull from clause library<br/>primary + riders]
    Clauses --> Scope[1.3 Define scope & exclusion]
    Scope --> SumIns[1.4 Set sum insured per coverage]

    SumIns --> Step4[1.6 Step 4<br/>Quotation Rule] --> Formula[2.1 Define premium formula]
    Formula --> Factors[2.2 Pick rating factors<br/>from 100+ library]
    Factors --> RateTable[2.3 Configure rate tables]

    RateTable --> Step5[1.6 Step 5<br/>Insurance Rules] --> UWRules[1.10 Configure UW rules<br/>auto-approve / refer / reject]

    UWRules --> Step6[1.6 Step 6<br/>Renewal Rules] --> Lang[1.8 Translate to VN/EN]
    Lang --> Approval[1.7 Approval workflow<br/>Compliance → Actuary → Legal → Director]

    Approval --> ApprovalGate{Approved?}
    ApprovalGate -->|Reject| Revise[Back to PM for revision]
    Revise --> Step1
    ApprovalGate -->|Approve| Active[1.9 Set lifecycle = Active]

    Active --> Sellable([Product available<br/>across all channels])

    classDef pillar1 fill:#FFE5D4,stroke:#C0392B
    classDef pillar2 fill:#D4EDDA,stroke:#27AE60

    class Template,Clone,FromScratch,Step1,Step2,Hierarchy,Clauses,Scope,SumIns,Step4,UWRules,Step5,Step6,Lang,Approval,Active pillar1
    class Formula,Factors,RateTable pillar2
```

**Key insight:** Steps 4 of the product builder (`1.6`) bridges into Pillar 2 — the Quotation engine is built ON TOP of the rates and factors defined here. They're not independent modules.

---

## 3. Quotation & Policy Issuance Flow

Detailed flow from quote request to bound policy. Shows decision branches and rollback paths.

```mermaid
flowchart TD
    Req([Quote request<br/>web/app/agent/API]) --> Customer{5.1 Customer<br/>exists in C360?}

    Customer -->|No| NewCust[Create profile + 5.2 KYC]
    Customer -->|Yes| ExistingCust[Load profile + history]

    NewCust --> Merge[Merge into quote context]
    ExistingCust --> Merge

    Merge --> Segment[5.3 Apply segment tags<br/>VIP? At-risk? New?]
    Segment --> Formula[2.1 Run premium formula]

    Formula --> Factors[2.2 Apply rating factors<br/>vehicle age, driver age, region...]
    Factors --> RateLookup[2.3 Lookup rate tables]
    RateLookup --> NCDCalc[2.7 Calculate NCD<br/>from 5.4 policy history]

    NCDCalc --> BasePrem[Base premium]
    BasePrem --> Discount{2.6 Promo code?}
    Discount -->|Yes| ApplyPromo[Apply promo discount]
    Discount -->|No| TierCheck
    ApplyPromo --> TierCheck{5.10 Tier discount?}

    TierCheck -->|Gold/Platinum| TierDisc[Apply tier discount]
    TierCheck -->|Bronze/Silver| Tax
    TierDisc --> Tax[2.8 Add VAT 10%]

    Tax --> Currency{2.9 Multi-currency<br/>requested?}
    Currency -->|VND| Breakdown
    Currency -->|USD/HKD| Convert[FX conversion] --> Breakdown
    Breakdown[2.5 Itemized breakdown]

    Breakdown --> Validity[2.11 Set validity period]
    Validity --> SaveQuote[2.10 Save to quote history]
    SaveQuote --> Display([Display quote to customer])

    Display --> Decision{Customer accepts?}
    Decision -->|No| Track[Track abandonment in 4.7]
    Decision -->|Yes| UW[1.10 Run underwriting rules]

    UW --> UWGate{Approval result?}
    UWGate -->|Reject| RejectMsg[Reject with reason] --> Track
    UWGate -->|Refer| HumanUW[Human underwriter] --> UWGate
    UWGate -->|Approve| Bind[3.1 Bind policy]

    Bind --> CoverNote[3.2 Cover note]
    CoverNote --> Doc[3.3 Policy PDF]
    Doc --> Status[3.9 Status = Active]
    Status --> Trail[3.12 Audit log]
    Trail --> Done([Policy issued])

    classDef pillar1 fill:#FFE5D4,stroke:#C0392B
    classDef pillar2 fill:#D4EDDA,stroke:#27AE60
    classDef pillar3 fill:#D1ECF1,stroke:#0C5460
    classDef pillar4 fill:#FFF3CD,stroke:#856404
    classDef pillar5 fill:#E2D4F0,stroke:#6F42C1

    class UW pillar1
    class Formula,Factors,RateLookup,NCDCalc,BasePrem,Discount,ApplyPromo,Tax,Currency,Convert,Breakdown,Validity,SaveQuote pillar2
    class Bind,CoverNote,Doc,Status,Trail pillar3
    class Track pillar4
    class Customer,NewCust,ExistingCust,Merge,Segment,TierCheck,TierDisc pillar5
```

---

## 4. Renewal Lifecycle

Pillar 3 driven, but pulls from all other pillars. Shows the T-45 to T+30 timeline.

```mermaid
flowchart TD
    T45([T-45 days<br/>before expiry]) --> GenQuote[3.5 Generate renewal quote]
    GenQuote --> ReprIce[2.4 Re-price with current rates]
    ReprIce --> NCDUpdate[2.7 Update NCD<br/>+1 year claim-free?]
    NCDUpdate --> ReUW[1.10 Re-run UW rules<br/>still eligible?]

    ReUW --> EligGate{Eligible?}
    EligGate -->|No| Refuse[3.5 Refuse renewal<br/>notify customer T-45]
    Refuse --> Lapse([Customer lapses])

    EligGate -->|Yes| Notice1[3.7 Send T-45 notice<br/>email + SMS]
    Notice1 --> CommLog1[5.6 Log to comm history]
    CommLog1 --> Wait1[Wait 15 days]

    Wait1 --> T30([T-30]) --> Notice2[3.7 Reminder #2]
    Notice2 --> Wait2[Wait 15 days]

    Wait2 --> T15([T-15]) --> Notice3[3.7 Reminder #3<br/>+ agent task created]
    Notice3 --> CallTask[Agent calls customer<br/>logged in 5.6]
    CallTask --> Wait3[Wait 7 days]

    Wait3 --> T7([T-7]) --> AutoCheck{Auto-renewal<br/>pre-authorized?}
    AutoCheck -->|Yes| AutoCharge[Auto-charge payment]
    AutoCheck -->|No| ManualRenew{Customer renews?}

    AutoCharge --> Bind[3.1 Issue new policy]
    ManualRenew -->|Yes| Bind
    ManualRenew -->|No| GraceCheck{T+30 grace?}

    GraceCheck -->|Within grace| Reinstate[Reinstatement option]
    Reinstate --> ManualRenew
    GraceCheck -->|Past grace| FinalLapse[3.9 Status = Lapsed]
    FinalLapse --> SegmentUpdate[5.3 Tag as 'lapsed'<br/>for win-back campaign]
    SegmentUpdate --> Lapse

    Bind --> NewDoc[3.3 New policy doc]
    NewDoc --> Audit[3.12 Audit trail]
    Audit --> Track[CLV update 5.9<br/>tenure +1 year]
    Track --> TierCheck{5.10 Tier upgrade?}
    TierCheck -->|Yes| Notify[Notify customer of new tier]
    TierCheck -->|No| Done
    Notify --> Done([Renewed])

    classDef pillar1 fill:#FFE5D4,stroke:#C0392B
    classDef pillar2 fill:#D4EDDA,stroke:#27AE60
    classDef pillar3 fill:#D1ECF1,stroke:#0C5460
    classDef pillar5 fill:#E2D4F0,stroke:#6F42C1

    class ReUW pillar1
    class ReprIce,NCDUpdate pillar2
    class GenQuote,Refuse,Notice1,Notice2,Notice3,Bind,NewDoc,Audit,FinalLapse pillar3
    class CommLog1,CallTask,SegmentUpdate,Track,TierCheck,Notify pillar5
```

---

## 5. Sales Campaign Execution

Pillar 4 driven flow with deep integration into Pillars 2 and 5.

```mermaid
flowchart LR
    subgraph Setup [Campaign Setup Phase]
        Brief([Marketing brief<br/>'Tet 2026 Promo']) --> Create[4.1 Create campaign]
        Create --> Budget[4.9 Set budget cap<br/>5B VND in discounts]
        Budget --> Segment[4.4 Build target segments<br/>via 5.3 segmentation]
        Segment --> Promo[4.2 Generate promo codes<br/>TET2026, GRAB2026, VIP2026]
        Promo --> Discount[4.3 Configure discount rules<br/>10%/5%/15%]
        Discount --> Landing[4.5 Build H5 landing page]
        Landing --> ABSetup[4.8 Setup A/B variants<br/>subject lines + CTAs]
    end

    subgraph Launch [Campaign Launch Phase]
        ABSetup --> Distrib[4.6 Multi-channel distribution<br/>email/SMS/Zalo/app push]
        Distrib --> Touch{Customer touches?}
        Touch -->|Email open| Track1[4.7 Track open rate]
        Touch -->|Click landing| Track2[4.7 Track CTR]
        Touch -->|Quote request| Quote[2.4 Real-time quote<br/>w/ promo code applied]
        Touch -->|No engagement| Detractor[5.3 Tag 'unengaged'<br/>for re-targeting]
    end

    subgraph Convert [Conversion Phase]
        Quote --> ApplyDisc[2.6 Apply discount]
        ApplyDisc --> Buy{Customer buys?}
        Buy -->|Yes| Bind[3.1 Bind policy<br/>w/ promo code stored]
        Buy -->|No| SaveQuote[2.10 Save quote<br/>+ schedule follow-up]
        Bind --> Track3[4.7 Track conversion + revenue]
        SaveQuote --> Track4[4.7 Track abandoned quote]
    end

    subgraph Optimize [Mid-Campaign Optimization]
        Track1 --> Dashboard[4.7 Real-time dashboard]
        Track2 --> Dashboard
        Track3 --> Dashboard
        Track4 --> Dashboard
        Dashboard --> Spend{4.9 Budget burn rate?}
        Spend -->|>80%| Pause[Pause channels manually]
        Spend -->|Healthy| Continue[Continue distribution]
        Dashboard --> ABResult{4.8 A/B winner clear?}
        ABResult -->|Yes| Promote[Promote winning variant]
        ABResult -->|No| ContinueAB[Continue testing]
    end

    subgraph Close [Post-Campaign Phase]
        Continue --> EndDate([Campaign end date])
        Promote --> EndDate
        Pause --> EndDate
        ContinueAB --> EndDate
        EndDate --> Final[4.9 Calculate final ROI<br/>5B spent → 18B revenue]
        Final --> Insights[Document insights<br/>for next campaign]
        Insights --> RefProg[4.10 Promoters → referral program]
    end

    classDef pillar2 fill:#D4EDDA,stroke:#27AE60
    classDef pillar3 fill:#D1ECF1,stroke:#0C5460
    classDef pillar4 fill:#FFF3CD,stroke:#856404
    classDef pillar5 fill:#E2D4F0,stroke:#6F42C1

    class Quote,ApplyDisc,SaveQuote pillar2
    class Bind pillar3
    class Create,Budget,Promo,Discount,Landing,ABSetup,Distrib,Track1,Track2,Track3,Track4,Dashboard,Spend,Pause,Continue,ABResult,Promote,ContinueAB,Final,Insights,RefProg pillar4
    class Segment,Detractor pillar5
```

---

## 6. Customer 360: Data Sources & Consumers

Shows how `5.1 C360` is the central data hub — what feeds INTO it, and what reads FROM it.

```mermaid
flowchart LR
    subgraph Sources [Data Sources INTO C360]
        S1[5.2 KYC system<br/>identity, demographics]
        S2[5.4 Policy admin<br/>policies owned]
        S3[5.5 Claims system<br/>claims history]
        S4[5.6 Comm log<br/>email/SMS/call]
        S5[5.7 Consent records]
        S6[5.10 Tier status]
        S7[5.11 NPS scores]
        S8[Billing system<br/>payment history]
        S9[Behavior tracking<br/>app usage, web visits]
    end

    C360{{5.1 Customer 360<br/>UNIFIED PROFILE}}

    S1 --> C360
    S2 --> C360
    S3 --> C360
    S4 --> C360
    S5 --> C360
    S6 --> C360
    S7 --> C360
    S8 --> C360
    S9 --> C360

    subgraph Consumers [Consumers READING from C360]
        C1[2.1 Quote engine<br/>customer factors]
        C2[2.7 NCD calc<br/>claim history]
        C3[1.10 Underwriting<br/>risk profile]
        C4[3.5 Renewal mgmt<br/>tenure, history]
        C5[4.4 Campaign segments<br/>target audiences]
        C6[5.3 Segmentation<br/>re-tag based on data]
        C7[5.8 Cross-sell engine<br/>coverage gaps]
        C8[5.9 CLV calculation<br/>predict value]
        C9[Customer service rep<br/>full context view]
        C10[5.12 Self-service portal<br/>customer self-view]
    end

    C360 --> C1
    C360 --> C2
    C360 --> C3
    C360 --> C4
    C360 --> C5
    C360 --> C6
    C360 --> C7
    C360 --> C8
    C360 --> C9
    C360 --> C10

    classDef hub fill:#F26B2C,stroke:#C0392B,color:#fff,font-weight:bold
    classDef source fill:#E2D4F0,stroke:#6F42C1
    classDef consumer fill:#D4EDDA,stroke:#27AE60

    class C360 hub
    class S1,S2,S3,S4,S5,S6,S7,S8,S9 source
    class C1,C2,C3,C4,C5,C6,C7,C8,C9,C10 consumer
```

**Key insight:** C360 is not just a UI screen — it's a data integration hub. Quality of every other feature depends on C360 data completeness and freshness.

---

## 7. Cross-Pillar Architecture: Big Picture

High-level view of how 5 pillars interconnect. Use this as orientation slide for new team members.

```mermaid
flowchart TB
    subgraph P1 [🟧 Pillar 1: Product Factory]
        direction TB
        P1_1[1.1-1.4 Product Definition<br/>hierarchy/clauses/scope/sum insured]
        P1_2[1.5-1.6 Product Builder<br/>templates + 6-step no-code]
        P1_3[1.7-1.10 Product Lifecycle<br/>versioning/lang/states/UW rules]
    end

    subgraph P2 [🟩 Pillar 2: Quotation]
        direction TB
        P2_1[2.1-2.3 Pricing Engine<br/>formula/factors/rate tables]
        P2_2[2.4-2.5 Calculation<br/>real-time + breakdown]
        P2_3[2.6-2.9 Adjustments<br/>promo/NCD/tax/FX]
        P2_4[2.10-2.12 Quote Mgmt<br/>history/validity/bulk]
    end

    subgraph P3 [🟦 Pillar 3: Policy Admin]
        direction TB
        P3_1[3.1-3.3 Issuance<br/>bind/cover note/doc]
        P3_2[3.4-3.7 Lifecycle<br/>endorsement/renewal/cancel]
        P3_3[3.8-3.12 Operations<br/>search/status/export/audit]
    end

    subgraph P4 [🟨 Pillar 4: Sales Campaign]
        direction TB
        P4_1[4.1-4.3 Setup<br/>campaign/promo/discount]
        P4_2[4.4-4.6 Targeting<br/>segments/landing/channels]
        P4_3[4.7-4.10 Performance<br/>tracking/AB/ROI/loyalty]
    end

    subgraph P5 [🟪 Pillar 5: Customer Mgmt]
        direction TB
        P5_1[5.1-5.3 Profile<br/>C360/KYC/segmentation]
        P5_2[5.4-5.7 History<br/>policy/claims/comm/consent]
        P5_3[5.8-5.12 Engagement<br/>cross-sell/CLV/tier/NPS/portal]
    end

    P1 -->|Products feed prices| P2
    P2 -->|Quotes become policies| P3
    P5 -->|Customer data feeds rates| P2
    P5 -->|Customer data feeds UW| P1
    P3 -->|Policies update history| P5
    P4 -->|Campaigns drive quotes| P2
    P4 -->|Campaigns target segments| P5
    P5 -->|Segments enable campaigns| P4
    P3 -->|Renewal data drives| P4

    classDef pillar1 fill:#FFE5D4,stroke:#C0392B
    classDef pillar2 fill:#D4EDDA,stroke:#27AE60
    classDef pillar3 fill:#D1ECF1,stroke:#0C5460
    classDef pillar4 fill:#FFF3CD,stroke:#856404
    classDef pillar5 fill:#E2D4F0,stroke:#6F42C1

    class P1,P1_1,P1_2,P1_3 pillar1
    class P2,P2_1,P2_2,P2_3,P2_4 pillar2
    class P3,P3_1,P3_2,P3_3 pillar3
    class P4,P4_1,P4_2,P4_3 pillar4
    class P5,P5_1,P5_2,P5_3 pillar5
```

---

## How to Use This Document

| Audience | Recommended Section |
|----------|---------------------|
| New team member orientation | Section 7 (big picture) → Section 1 (end-to-end journey) |
| Product team designing new product | Section 2 (product setup flow) |
| Tech lead estimating implementation | Sections 3, 4, 5 (detailed flows) |
| Marketing planning campaign | Section 5 (campaign execution) |
| Data architect mapping integrations | Section 6 (C360 data flow) |
| Vendor evaluation Q&A with OneConnect | All sections + Excel action items |

## Notes

- **Mermaid version:** Diagrams use standard Mermaid syntax compatible with GitHub, GitLab, Confluence, Notion, and most wiki tools
- **Sub-feature IDs** in parentheses (e.g., `2.4`) cross-reference the Excel workbook for full detail and source citations
- **Color coding** is consistent across all diagrams — same pillar = same color
- **Update cadence:** Re-validate flows after each OneConnect Q&A session; mark assumptions that are confirmed/invalidated
