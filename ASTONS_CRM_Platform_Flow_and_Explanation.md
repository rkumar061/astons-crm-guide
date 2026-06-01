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

![LEAD JOURNEY](images/lead_journey.svg)


---

## 3. Core Business Concepts & Domain Models

To understand the ASTONS platform, it is essential to align on two fundamental structural paradigms: **Sites** and **Client Profiles**.

### 3.1. The "Site" Model (The Root Opportunity)
In typical CRMs, a lead is treated as a person. In the ASTONS CRM, **every lead is treated as a "Site"**.
* A **Site** represents a unique physical location, customer opportunity, or specific project (e.g., *Sharma Residence*, *Baner Apartment Project*, or *Commercial Spa Project*).
* A Site acts as the master container. All transactional data, communication records, and technical evaluations are bound directly to the Site.

![DOMAIN MODEL](images/domain_model.svg)

### 3.2. Client Profiles (Multi-Contact Relational Model)
A single project or purchase decision in bathware rarely involves just one person. Therefore, each Site can contain **multiple associated Client Profiles**.
* A site profile links decision-makers together (e.g., the **Owner** who pays, their **Wife/Husband** who chooses the aesthetics, and the hired **Architect/Interior Designer** or **Builder/Contractor** who handles installation).
* All contacts participate in communication and decision-making, ensuring that the sales team has a holistic view of the stakeholders.

### 3.3. Conceptual Entity-Relationship Diagram

Below is the platform's logical data model, showing how the `Site` serves as the central anchor for all customer and operational data.

![SEQUENCE FLOW](images/sequence_flow.svg)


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

![PRODUCT CONFIGURATION](images/product_configuration.svg)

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

![PAYMENT AUDITING](images/payment_auditing.svg)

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

![STATE TRANSITION](images/state_transition.svg)

### Phase 5: Project Delivery & Retention
10. **Project Completion & Feedback:**
    Upon final payment and successful delivery/installation, the status changes to "Completed". The system automatically triggers a WhatsApp "Thank You" message and a feedback/review link, securing valuable customer testimonials and measuring NPS.


---

## 6. Comprehensive Lead Status Lifecycle & Funnel

The system moves leads through **14 defined status stages**, providing a granular funnel for sales pipeline analysis.

### 6.1. Lead State Transition Diagram

Below is the state machine diagram tracking the exact validation rules and sequential transitions allowed in the ASTONS platform, including alternative exits like "Closed Lost".

![WHATSAPP TRIGGER](images/whatsapp_trigger.svg)


---

## 7. Automated WhatsApp Engine

The CRM has a built-in, event-triggered **WhatsApp Business API Engine** that operates seamlessly behind the scenes, dispatching targeted templates at milestones.

### 7.1. WhatsApp Notification Trigger Architecture

The following diagram tracks the automated transactional updates pushed to customers and internal technicians.

![DIAGRAM 8](images/diagram_8.svg)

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
