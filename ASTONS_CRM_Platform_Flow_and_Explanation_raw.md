# ASTONS CRM & Lead Management System: Complete Platform Guide
*Version 1.0 — System Blueprint & Operational Flow*

---

## 1. Executive Summary & Objective

The **ASTONS CRM & Lead Management System** is a centralized, modular, and scalable software platform engineered specifically for **ASTONS Bathware & Bathtubs**. 

The core objective of the platform is to streamline, automate, and manage the entire customer lifecycle—from the moment a lead is acquired down to project completion, final payment collection, and post-delivery feedback. By centralizing operations, the platform:
* Eliminates fragmented coordination between reception, site technicians, sales managers, and administrators.
* Automates customer communication and data ingestion via deep WhatsApp integration.
* Provides real-time visibility into sales pipelines, pending site visits, receivables, and overall team performance.

---

## 2. Visual Lead Journey & Platform Flow

The core of the ASTONS platform is the **Lead Lifecycle**. Below is a comprehensive, step-by-step visual representation of how a lead progresses through the system, transitioning ownership between key roles at critical milestones, accompanied by real-world examples at every stage.

```mermaid
graph TD
    %% Define Roles/swimlanes via colors or styling
    classDef intake fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef tech fill:#efebe9,stroke:#5d4037,stroke-width:2px;
    classDef sales fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    classDef admin fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    classDef auto fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    %% Steps & Stages
    A["1. Lead Created <br/><i>(By Admin, Reception, or Sales)</i><br/><u>Example:</u> 'Sharma Residence'"]:::intake --> B{"Who Added <br/>the Lead?"};
    
    B -- "Sales Manager <br/>(Adds Lead)" --> C1["2. Automatic Self-Assignment <br/><i>(System skips Admin assignment)</i><br/><u>Example:</u> Owner = Added Sales Mgr"]:::sales;
    B -- "Admin or Reception <br/>(Adds Lead)" --> C2["2. Check Lead Source <br/><i>(Website, Justdial, Walk-In)</i>"]:::intake;
    
    C1 --> D{"Is Automated <br/>Digital Source?"};
    C2 --> D;
    
    D -- "Yes <br/><i>(e.g., Justdial / Google Ads)</i>" --> E["3. WhatsApp Questionnaire Sent <br/><i>(Auto WhatsApp API Link)</i><br/><u>Example:</u> Scoping questions link"]:::auto;
    E --> F["4. Questionnaire Submitted <br/><i>(Profile auto-updates in CRM)</i><br/><u>Example:</u> Client selects 'Premium Acrylic Bathtub'"]:::auto;
    F --> G["5. Qualification Call <br/><i>(Verify needs, identify stakeholders)</i><br/><u>Example:</u> Budget is ₹2.5L; spouse involved"]:::intake;
    
    D -- "No <br/><i>(e.g., Walk-In / Manual Entry)</i>" --> G;
    
    G --> H["6. Schedule Site Visit <br/><i>(Set Date, Time & Technician)</i><br/><u>Example:</u> Assign Tech 'Rahul' for Tuesday 10AM"]:::intake;
    H --> I["7. Technical Assessment <br/><i>(Take measurements & check feasibility)</i><br/><u>Example:</u> Upload bathroom blueprints & pipe photos"]:::tech;
    
    I --> J{"Was Lead Already <br/>Self-Assigned?"};
    
    J -- "No" --> K["8. Sales Assignment <br/><i>(Admin reviews tech report & assigns SM)</i><br/><u>Example:</u> Handover to Sales Mgr 'Siddharth'"]:::admin;
    J -- "Yes" --> L["9. Quotation Building <br/><i>(Build v1, v2, v3 in Product Catalog)</i><br/><u>Example:</u> Add Acrylic Tub + Jacuzzi Pump"]:::sales;
    
    K --> L;
    
    L --> M["10. Negotiations & Follow-Ups <br/><i>(Configure automated reminders)</i><br/><u>Example:</u> Set call task for next Thursday at 3 PM"]:::sales;
    M --> N{"Client Decision <br/>on Quote?"};
    
    N -- "Accepted <br/>(Signs Proposal)" --> O["11. Payment Collection <br/><i>(Admin logs receivables & payments)</i><br/><u>Example:</u> Customer pays ₹95K UPI; Admin settles"]:::admin;
    N -- "Rejected" --> P["Closed Lost <br/><i>(Mandatory lost reason entered)</i><br/><u>Example:</u> Mismatch - wanted custom black marble"]:::sales;
    
    O --> Q["12. Project Delivery & NPS Survey <br/><i>(Auto-send Thank You & Feedback Form)</i><br/><u>Example:</u> Client gives 5-star rating on delivery"]:::auto;

    %% Click/Role legends
    subgraph Legend / Role Ownership
        style Legend_Reception fill:#e1f5fe,stroke:#0288d1
        style Legend_Technician fill:#efebe9,stroke:#5d4037
        style Legend_Sales fill:#e8f5e9,stroke:#388e3c
        style Legend_Admin fill:#fff3e0,stroke:#f57c00
        style Legend_Automated fill:#f3e5f5,stroke:#7b1fa2
        
        Legend_Reception[Reception / Intake Agent]
        Legend_Technician[Technician Field Team]
        Legend_Sales[Sales Manager]
        Legend_Admin[System Administrator]
        Legend_Automated[System/WhatsApp Automation]
    end
```


---

## 3. Core Business Concepts & Domain Models

To understand the ASTONS platform, it is essential to align on two fundamental structural paradigms: **Sites** and **Client Profiles**.

### 3.1. The "Site" Model (The Root Opportunity)
In typical CRMs, a lead is treated as a person. In the ASTONS CRM, **every lead is treated as a "Site"**.
* A **Site** represents a unique physical location, customer opportunity, or specific project (e.g., *Sharma Residence*, *Baner Apartment Project*, or *Commercial Spa Project*).
* A Site acts as the master container. All transactional data, communication records, and technical evaluations are bound directly to the Site.

```mermaid
graph TD
    classDef site fill:#fff3e0,stroke:#f57c00,stroke-width:2px,font-weight:bold;
    classDef child fill:#e1f5fe,stroke:#0288d1,stroke-width:1.5px;

    Site["🏢 Site Container: Sharma Residence<br/><i>(The Master Opportunity)</i>"]:::site
    
    Site --> CP["👥 Client Profiles<br/>• Owner (e.g. Alok Sharma)<br/>• Spouse (Decision Maker)<br/>• Hired Architect/Designer<br/>• General Contractor"]:::child
    Site --> SA["📐 Site Assessment Report<br/>• Physical measurements<br/>• Plumbing & spacing photos<br/>• Installation constraints<br/>• Feasibility recommendations"]:::child
    Site --> Q["📄 Quotations (V1, V2, V3)<br/>• Products & variants chosen<br/>• Premium add-on modules<br/>• Detailed vs Summary formats"]:::child
    Site --> P["💳 Payments & Invoices<br/>• Total receivable status<br/>• UPI/Cash collection receipts<br/>• Admin discount logs"]:::child
    Site --> AT["⏳ Immutable Timeline<br/>• Chronological system logs<br/>• User activity logs<br/>• Lead status progression"]:::child
    Site --> D["📂 Document Storage<br/>• Structural blueprints<br/>• Purchase contracts<br/>• Signed delivery receipts"]:::child
```

### 3.2. Client Profiles (Multi-Contact Relational Model)
A single project or purchase decision in bathware rarely involves just one person. Therefore, each Site can contain **multiple associated Client Profiles**.
* A site profile links decision-makers together (e.g., the **Owner** who pays, their **Wife/Husband** who chooses the aesthetics, and the hired **Architect/Interior Designer** or **Builder/Contractor** who handles installation).
* All contacts participate in communication and decision-making, ensuring that the sales team has a holistic view of the stakeholders.

### 3.3. Conceptual Entity-Relationship Diagram

Below is the platform's logical data model, showing how the `Site` serves as the central anchor for all customer and operational data.

```mermaid
erDiagram
    SITE {
        int site_id PK
        string site_name "e.g., Sharma Residence"
        string site_address
        string city
        string pincode
        string lead_source "Google Ads, Walk-In"
        string lead_status "Quotation Sent"
        datetime created_at
    }
    CLIENT_PROFILE {
        int profile_id PK
        int site_id FK "Links to Site"
        string name "e.g., Alok Sharma"
        string mobile_number
        string email
        string tag "Owner, Wife, Architect, Builder"
        string notes
    }
    SITE_ASSESSMENT {
        int assessment_id PK
        int site_id FK "Links to Site"
        datetime visit_date
        string technician_name
        string measurements "e.g., 1800mm x 800mm"
        string installation_constraints "Narrow entryway"
        string recommended_variants
        string photos_links
    }
    QUOTATION {
        int quote_id PK
        int site_id FK "Links to Site"
        string version "V1, V2, V3"
        string type "Detailed, Summary"
        decimal grand_total
        string status "Draft, Sent, Archived"
    }
    PAYMENT_SUMMARY {
        int summary_id PK
        int site_id FK "Links to Site"
        decimal total_receivable
        decimal total_paid
        decimal balance_amount
    }
    PAYMENT_ENTRY {
        int payment_id PK
        int site_id FK "Links to Site"
        datetime payment_date
        decimal amount
        string mode "UPI, Bank, Cash, Cheque"
        string ref_number
    }
    ACTIVITY_TIMELINE {
        int activity_id PK
        int site_id FK "Links to Site"
        datetime timestamp
        string action "Lead Created, SMS Sent"
        string description
        boolean is_immutable "Always True"
    }

    SITE ||--|{ CLIENT_PROFILE : "contains multiple"
    SITE ||--|| SITE_ASSESSMENT : "assessed by"
    SITE ||--|{ QUOTATION : "has multiple"
    SITE ||--|| PAYMENT_SUMMARY : "tracks financial total"
    SITE ||--|{ PAYMENT_ENTRY : "contains multiple payments"
    SITE ||--|{ ACTIVITY_TIMELINE : "logs events sequentially"
```


---

## 4. User Architecture & Permission Matrix

The system implements a **Unified User Model**. Every stakeholder (Admin, Reception, Sales Manager, and future portals for Clients/Technicians) has an account created from day one. Access is governed dynamically through granular system permissions, enabling future scaling without complex migrations.

### 4.1. Permission Matrix Table

| Feature / Action | Admin | Reception | Sales Manager | Client (V2) | Technician (V2) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **System Settings & Config** | ✓ | ✗ | ✗ | ✗ | ✗ |
| **User & Team Management** | ✓ | ✗ | ✗ | ✗ | ✗ |
| **Lead Creation / Intake** | ✓ | ✓ | **✓ (Self-Assigned)** | ✗ | ✗ |
| **Lead Deletion** | ✓ | ✗ | ✗ | ✗ | ✗ |
| **Client Profile Management**| ✓ | ✓ | ✓ | ✗ | ✗ |
| **Site Visit Scheduling** | ✓ | ✓ | ✗ | ✗ | ✗ |
| **Technical Assessment Submission**| ✓ | ✗ | ✗ | ✗ | ✓ |
| **Lead/Sales Assignment** | ✓ | ✗ | ✗ | ✗ | ✗ |
| **Quotation Creation & Send** | ✓ | ✗ | ✓ (Assigned Only) | ✗ | ✗ |
| **Payments & Invoicing** | ✓ | ✗ | ✗ (Read-Only Status) | ✗ (Read-Only) | ✗ |
| **Settle Final Settlements & Discounts**| ✓ | ✗ | ✗ | ✗ | ✗ |
| **Lead Status Transitions** | ✓ | ✓ | ✓ (Assigned Only) | ✗ | ✗ |
| **Delete Activity Timeline Log**| ✗ (Immutable) | ✗ (Immutable) | ✗ (Immutable) | ✗ (Immutable) | ✗ (Immutable) |

> [!IMPORTANT]
> **Key Operational Enforcements:**
> * **Universal Lead Creation (Anyone Can Create):** Leads can be created by the Admin, Reception, or Sales Managers. 
> * **Automatic Self-Assignment Rule:** If a **Sales Manager** adds a new lead directly to the platform, the system skips the Admin assignment queue and **automatically self-assigns** the lead's ownership to that Sales Manager. The Sales Manager immediately gains full read/write rights over this lead.
> * **Reception Restrictions:** Reception is the intake team. They *cannot* delete any records, manage financial payments, or mark a lead as closed.
> * **Sales Manager Isolation:** Sales Managers can only view and interact with leads explicitly assigned to them or self-created by them. They cannot access unassigned leads or modify payment/pricing records.


---

## 5. Detailed Step-by-Step Lead Journey

Below is a sequence flowchart illustrating how tasks and responsibilities flow between the **Customer**, **Reception**, **Technician**, **Admin**, and **Sales Manager** over the lifecycle.

```mermaid
sequenceDiagram
    autonumber
    actor Cust as Customer
    actor Rec as Reception
    actor Tech as Technician
    actor Adm as Admin
    actor SM as Sales Manager

    Note over Cust, SM: Phase 1: Lead Ingestion & Qualification
    alt Added by Sales Manager
        SM->>SM: Create Lead in CRM
        Note over SM: Auto Self-Assigns Ownership
    else Added by Admin or Reception
        Rec->>Rec: Log Lead (e.g. Google Ads/Manual)
    end

    alt Digital Auto-Source
        Rec-->>Cust: Auto-send WhatsApp Questionnaire Link
        Cust-->>Rec: Submit Questionnaire (Property, Timeline, Budget)
    end
    
    Rec->>Cust: Qualification Call (Identify Spouse, Designer, Budget details)

    Note over Cust, SM: Phase 2: Technical Site Assessment
    Rec->>Tech: Schedule Site Visit (Assign Tech & Set Date)
    Tech->>Cust: Visit Site & Take Physical Measurements
    Tech->>Tech: Upload Photos & Structural Feasibility Report to Site Record
    
    Note over Cust, SM: Phase 3: Assignment & Custom Quotation
    alt Manual Assignment Needed
        Adm->>SM: Review Technical Feasibility & Assign Lead Owner
    end
    SM->>SM: Review Measurements & Configure Custom Products (Acrylic Bathtub + Jacuzzi)
    SM->>Cust: Generate & Send Quotation (V1 Detailed or Summary PDF)
    
    Note over Cust, SM: Phase 4: Follow-up & Financial Settlement
    SM->>Cust: Follow-ups (Reminders for Calls/Meetings)
    Cust->>SM: Accepts Proposal
    Adm->>Adm: logs Payments (UPI/Cheque) & Applies Settlement Discounts
    
    Note over Cust, SM: Phase 5: Delivery & Review
    Adm->>Cust: Delivery Completed & Auto-Triggers WhatsApp NPS Survey
```

### Phase 1: Lead Ingestion & Profile Building
1. **Lead Ingestion:**
   Leads can be entered into the CRM by **anyone** (Admins, Reception, or Sales Managers).
   * **Universal Creation & Self-Assignment:** To maximize agility, if a **Sales Manager** adds a lead directly (e.g., they receive a direct personal referral while visiting a dealer), the system **automatically self-assigns** the lead's ownership to them. This bypasses the Admin review queue and allows the Sales Manager to immediately run the process.
   * **Ingestion Channels:** Leads are collected from various channels: *Justdial, Google Ads, Meta Ads, Referral networks, Company Website, Walk-Ins, or Manual Phone Inquiries*.
2. **WhatsApp Questionnaire (Automated Data Ingestion):**
   * If a lead arrives via automated digital channels (Justdial, Website, Ads), the CRM immediately triggers a friendly WhatsApp message containing a structured questionnaire link.
   * **Not Applicable For:** Manual entries (where information is captured directly during a call).
   * **Information Captured:** Property Type, Project Type, Construction Stage, Product Requirements, Budget Range, Timeline, and City.
   * **Impact:** Customer submission dynamically updates the Site profile in real-time, removing manual data-entry delays.

### Phase 2: Qualification & Field Assessment
3. **Qualification Call:**
   Reception or the Sales Team conducts a detailed call to flesh out the customer's needs, capturing critical context:
   * Identification of key decision-makers.
   * Professional contacts (Architect & Interior Designer details).
   * Detailed budget expectations, purchase timeline, and specific product interests.
4. **Site Visit Scheduling:**
   Admin or Reception schedules a site visit, assigning a technician, setting the visit date, and linking relevant site details.
5. **Technical Site Assessment:**
   The technician visits the location and uploads a comprehensive site report directly into the CRM:
   * **Site Measurements** (critical for bathtubs/bathware installations).
   * **Site Photos** showing spatial layout and plumbing points.
   * **Installation Constraints** (e.g., narrow entryways, plumbing layout limitations).
   * **Product Feasibility & Recommendations** (feasible variants and models).

### Phase 3: Sales Pitching & Quotation
6. **Sales Assignment & Ownership Handover:**
   Once the site is assessed, if the lead was created by Reception/Admin, the Admin reviews the technician's report and assigns a dedicated **Sales Manager** to own the account. Ownership formally transfers, and the Sales Manager becomes accountable for negotiation, follow-ups, and conversion.
7. **Quotation Generation:**
   The Sales Manager uses the integrated Product Catalog to build highly tailored quotes. 

```mermaid
graph LR
    P[Product Category: Bathtub] --> V[Variant: Acrylic]
    V --> A1[Add-on: Jacuzzi Pump]
    V --> A2[Add-on: Water Heater]
    V --> A3[Add-on: LED Lighting]
    V --> A4[Add-on: Installation Kit]
    
    A1 & A2 & A3 & A4 --> Q["Quotation Version (V1 / V2 / V3)"]
    Q --> Q1[Detailed Quote: Full price breakdown displayed]
    Q --> Q2[Summary Quote: Price breakdowns hidden, Package total shown]
```

   * **Hierarchical Product Structure:** `Product ➔ Variant ➔ Add-ons` (e.g., *Bathtub* ➔ *Acrylic Variant* ➔ *Jacuzzi System + Heater + LED Lights add-ons*).
   * **Quotation Versioning:** The system must support V1, V2, V3 iterations as negotiation progresses. Original configurations are archived rather than overwritten to preserve historical negotiation details.
   * **Quotation Types:**
     1. **Detailed Quotation:** Shows full granular breakdown (Item Name, Variant, Quantity, Unit Price, Add-ons, Line Totals, and Grand Total).
     2. **Summary Quotation:** Displays only the final package and grand total, hiding itemized breakdowns—ideal for premium client proposals where itemized pricing is sensitive.

### Phase 4: Follow-up & Financial Settlement
8. **Follow-ups & Reminders:**
   Sales Managers utilize a specialized follow-up scheduler to track calls, WhatsApp messages, meetings, and physical touchpoints. Automated reminders ensure no opportunities fall through the cracks.
9. **Final Payment & Settlement (Admin Only):**
   When a quotation is accepted, the project moves to "Payment in Progress". The Admin handles all payments:
   * Tracks Total Receivable, Total Paid, and Balance (calculated dynamically as `Receivable - Paid`).
   * Logged fields include Payment Date, Amount, Reference Number, Notes, and Attachments (Receipt/Screenshot) across UPI, Bank Transfer, Cheque, or Cash.
   * **Discount & Settlement Auditing Flow:**
     The Admin has exclusive authority to perform final settlements (e.g., applying round-offs or special discounts). The system strictly logs the original contract value alongside the final adjusted settlement to preserve a clean audit history.

```mermaid
graph TD
    A[Contract Accepted] --> B[Receivable logged e.g. ₹100,000]
    B --> C[Payments Received logged e.g. UPI ₹95,000]
    C --> D{Outstanding Balance}
    D -->|Remaining ₹5,000| E[Admin Final Settlement Option]
    E --> F[Apply Discount & Settle Settlement e.g. ₹5,000]
    F --> G[Dynamic Calculation: Balance = 0]
    G --> H["Audit Record Created: <br/>Original Receivable: ₹100,000 <br/>Discount Applied: ₹5,000 <br/>Final Collected: ₹95,000 <br/>Closing Remarks: 'Final settlement'"]
```

### Phase 5: Project Delivery & Retention
10. **Project Completion & Feedback:**
    Upon final payment and successful delivery/installation, the status changes to "Completed". The system automatically triggers a WhatsApp "Thank You" message and a feedback/review link, securing valuable customer testimonials and measuring NPS.


---

## 6. Comprehensive Lead Status Lifecycle & Funnel

The system moves leads through **14 defined status stages**, providing a granular funnel for sales pipeline analysis.

### 6.1. Lead State Transition Diagram

Below is the state machine diagram tracking the exact validation rules and sequential transitions allowed in the ASTONS platform, including alternative exits like "Closed Lost".

```mermaid
stateDiagram-v2
    [*] --> New_Lead : Lead Ingested
    
    state New_Lead {
        [*] --> Digital : Digital Campaign Source
        [*] --> Manual : Manual Phone / Walk-In
    }
    
    Digital --> Questionnaire_Sent : Auto WhatsApp Trigger
    Questionnaire_Sent --> Questionnaire_Completed : Customer Submits Form
    Questionnaire_Completed --> Qualification_Call_Completed : Call Logged
    
    Manual --> Qualification_Call_Completed : Call Logged
    
    Qualification_Call_Completed --> Site_Visit_Scheduled : Reception schedules Tech
    Site_Visit_Scheduled --> Site_Visit_Completed : Technician uploads Assessment
    Site_Visit_Completed --> Sales_Assigned : Admin assigns Sales SM (Or Auto SM)
    
    Sales_Assigned --> Quotation_Draft : Sales SM configures Products
    Quotation_Draft --> Quotation_Sent : Sent V1 to Client
    
    state Negotiation_Process {
        Quotation_Sent --> Negotiation : Client Negotiates
        Negotiation --> Quotation_Draft : Revise Quote (V2/V3)
    }
    
    Negotiation_Process --> Payment_In_Progress : Client Accepts Quote
    Payment_In_Progress --> Completed : Full Payment Received (Admin settled)
    
    %% Alternative Terminal Exits
    New_Lead --> Closed_Lost : Lost
    Qualification_Call_Completed --> Closed_Lost : Lost
    Site_Visit_Completed --> Closed_Lost : Lost
    Negotiation_Process --> Closed_Lost : Lost
    Payment_In_Progress --> Closed_Lost : Defaulted / Cancelled
    
    Closed_Lost --> Archived : Admin archives record
    Completed --> Archived : Admin archives record
    
    state Closed_Lost {
        [*] --> Budget_Issue : "Price too high"
        [*] --> Competitor_Selected : "Bought elsewhere"
        [*] --> Project_Delayed : "Client postponed"
        [*] --> Product_Mismatch : "Colors/Variants unavailable"
        [*] --> No_Response : "Client ghosted"
        [*] --> Other_Reason : "Mandatory comments required"
    }
```


---

## 7. Automated WhatsApp Engine

The CRM has a built-in, event-triggered **WhatsApp Business API Engine** that operates seamlessly behind the scenes, dispatching targeted templates at milestones.

### 7.1. WhatsApp Notification Trigger Architecture

The following diagram tracks the automated transactional updates pushed to customers and internal technicians.

```mermaid
graph TD
    classDef client fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef staff fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    
    E1[Event: New Digital Lead Ingested] --> T1[Trigger: Scoping Link]:::client
    E2[Event: Site Visit Confirmed] --> T2[Trigger: Appointment SMS]:::client
    E2 --> T3[Trigger: Technician Schedule Alert]:::staff
    E3[Event: SM Publishes Quotation] --> T4[Trigger: PDF Proposal Link]:::client
    E4[Event: Follow-up Reminder Due] --> T5[Trigger: Nudge Notification]:::client
    E5[Event: Admin Logs Payment] --> T6[Trigger: Instant Receipt & Balance Confirmation]:::client
    E6[Event: Project Set to Completed] --> T7[Trigger: Thank You & Feedback Form]:::client

    subgraph Customer Templates
        T1 --> M1["'Welcome to ASTONS! To custom fit your bathtub, please tap here: [Link]'"]
        T2 --> M2["'Your Site Assessment is scheduled for [Date] with Rahul: [Phone]'"]
        T4 --> M4["'Siddharth has created your premium proposal. View your PDF link here: [Link]'"]
        T5 --> M5["'Hi! We are checking in regarding your custom tub. Let us know if you have questions.'"]
        T6 --> M6["'Payment Received! We logged ₹95,000. Your remaining balance is ₹0.'"]
        T7 --> M7["'Delivery successful! We hope you love your new bathware. Rate your experience here: [Link]'"]
    end
    
    subgraph Technician Templates
        T3 --> M3["'New Job Assigned: Visit Sharma Residence on Tuesday 10AM: [Address]'"]
    end
```

### 7.2. Trigger Event Specifications

| Trigger Event | Audience | WhatsApp Message Content |
| :--- | :--- | :--- |
| **New Lead Ingested** | Customer | Personalized Welcome Message + Dynamic link to the scoping questionnaire. |
| **Questionnaire Submitted** | Customer | Instant confirmation and thank you message, setting expectations for a follow-up. |
| **Site Visit Scheduled** | Customer & Tech | Appointment confirmation details (date, technician name, and phone contact). |
| **Quotation Finalized** | Customer | PDF Quotation dynamically attached/linked for immediate mobile review. |
| **Reminder Scheduled** | Sales/Customer | Follow-up prompts or payment reminders. |
| **Payment Logged** | Customer | Real-time payment confirmation and updated outstanding balance receipt. |
| **Project Completed** | Customer | Handover notification + request to fill out a brief feedback questionnaire. |


---

## 8. Dashboard Analytics & Reports

### 8.1. Persona-Based Dashboards
To ensure operational efficiency, the interface is customized for three main dashboard users:
* **Admin Dashboard:** Focused on high-level financial health and pipeline conversions (Total Leads, Active Projects, Outstanding Receivables, Collections, Revenue Generated, and Conversion Metrics).
* **Reception Dashboard:** Structured for daily tactical coordination (New Leads, Pending Questionnaire Completions, Pending Qualification Calls, and Scheduled Site Visits).
* **Sales Dashboard:** Focused on conversion pipeline (Assigned Leads, Pending Quotations, Active Negotiations, Scheduled Follow-ups, and Revenue Pipeline forecasting).

### 8.2. Key Report Categories
* **Lead Analytics:** Reports segmented by Lead Source (which ad campaign yields the most revenue) and City/Location.
* **Sales Analytics:** Reviewing conversion rates, closed deals, and revenue contributions per Sales Manager.
* **Payment Analytics:** Outstanding balance aging reports, collection logs, and applied discount write-offs.
* **Product Analytics:** Identifies the "Most Quoted Products" and calculates conversion rates per product category, giving the inventory team valuable demand forecasts.

---

## 9. Non-Functional Requirements & Security Standards

To support a premium enterprise standard, the platform must satisfy the following non-functional benchmarks:

* **Performance & Speed:** Ultra-responsive user interface with average page load times **under 2 seconds**. Database architecture must seamlessly scale to comfortably handle over **50,000+ active leads** without latency.
* **Immutable Activity Timeline:** Every activity, status change, and log entry is read-only and **cannot be edited or deleted** once committed. This maintains a perfect, manipulation-proof history of every client project.
* **Role-Based Access Control (RBAC):** Users can only access tools, pages, and data fields defined by their role. Authentication is fully encrypted.
* **Multi-City & Multi-Branch Readiness:** The logical database schema is structured to scale to multiple branches and city-specific pipelines in future expansion.
* **Integration Preparedness:** Architected with robust APIs to connect with:
  * WhatsApp Business API.
  * Email Services (SMTP).
  * SMS & Payment Gateways.
  * ERP Systems (for inventory synchronization).
  * Google Maps API (for site coordinates and technician route optimization).

---

## 10. Future Modular Roadmap (Phase 2 & Beyond)

The system is designed with high modularity to plug in subsequent portals and workflows without refactoring core code:

1. **Client Portal:** Enable clients to log in securely, view their current quotation history (V1/V2), track project milestones, view drawings, upload proof of payment, and access product warranties.
2. **Technician Portal:** A specialized mobile-friendly interface for technicians to view assigned site evaluations, submit measurements, and upload real-time photos directly from the job site.
3. **Installation Management Module:** Streamlines delivery dispatching, schedules installation technicians, and tracks installation milestones and checklist completions.
4. **Service & AMC Module:** Manages post-sales customer complaints, schedules routine bathtub/jacuzzi maintenance visits, and tracks Annual Maintenance Contracts (AMC).
5. **Referral Management Network:** A dedicated module to track referrals from partner Architects, Interior Designers, and Builders, calculating referral commissions automatically upon final client payment.
