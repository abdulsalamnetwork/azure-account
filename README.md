#  Azure Cloud Fundamentals – Assignment Submission

## Overview

This repository documents my hands-on Azure Cloud Fundamentals assignment, covering account creation and verification, Azure Portal navigation, dashboard customization, resource group provisioning, cost management (budgets and alerts), Free Tier limits, and account security (MFA).

**Author:** Abdulsalam Olarinoye Bashir
**Course / Program:** Cloud Computing / 3MTT
**Stage:** Mini Project 1

---

## Table of Contents

1. [Account Creation & Verification](#1-account-creation--verification)
2. [Azure Portal Navigation](#2-azure-portal-navigation)
3. [Dashboard Customization](#3-dashboard-customization)
4. [Resource Group Creation](#4-resource-group-creation)
5. [Shared Responsibility Model](#5-shared-responsibility-model)
6. [Billing & Cost Management](#6-billing--cost-management)
7. [Budget & 75% Threshold Alert Configuration](#7-budget--threshold-alert-configuration)
8. [Free Tier Limits](#8-free-tier-limits)
9. [Account Security – MFA](#9-account-security--mfa)
10. [Completion Checklist](#10-completion-checklist)
11. [Troubleshooting & Support Resources](#11-troubleshooting--support-resources)
12. [Repository Contents](#repository-contents)

---

## 1. Account Creation & Verification

I created my Azure account using a Microsoft account tied to my email, then verified it through Microsoft's standard sign-up flow.

**Step-by-step narrative:**

1. **Sign-in / account check** – Navigated to the Microsoft sign-in page and confirmed which Microsoft account was already associated with my browser session.
   ![Sign-in screen](assests/signin_screen.png)

2. **Account selection / login** – Selected the relevant Microsoft account (`abdulsalam.m1801666@st.futminna.edu.ng`) to continue the registration flow.
   ![Login screen](assests/login_screen.png)

3. **Profile creation** – On the Microsoft Learn / Azure registration page, I created a public profile by setting a display name ("Abdulsalam Bashir"). This step also confirmed my email (`olarinoyeagt@gmail.com`) as the account identity.
   ![Creating profile screen](assests/creating_profile_screen.png)

4. **Email verification** – Microsoft verifies ownership of the sign-up email automatically as part of the Microsoft Account flow (a one-time code/link is sent to the inbox before the account becomes active).

5. **Phone verification** – During Azure free-account sign-up, Azure required a phone number, sent a one-time SMS code, and I entered it to confirm identity before the subscription could be provisioned (standard Azure anti-fraud check for free accounts).

6. **Credit card / payment verification** – Azure required a valid card for identity verification (not charged, unless I explicitly upgrade and exceed free credits). This unlocked the **$200 free credit** for 30 days. Confirmed in the Payment Methods view below.
   ![Billing payment method](assests/billing-payment-method-screen.png)

7. **Confirmation of successful setup** – Once verification was complete, the Azure Portal dashboard became accessible, confirming the subscription was active.
   ![Dashboard](assests/dashboard-screen.png)

---

## 2. Azure Portal Navigation

Key areas of the Azure Portal used throughout this assignment:

| Sidebar Item | Purpose |
|---|---|
| **Home / Dashboard** | Landing page and customizable workspace for pinned resources |
| **All services** | Full catalogue of every Azure service (search via `G+/`) |
| **Resource groups** | Container used to organize related resources (created in Section 4) |
| **Storage accounts** | Where my provisioned storage account (`csb10032005e2579f6b`) lives |
| **Cost Management + Billing** | Billing scopes, payment methods, budgets, cost analysis |
| **Microsoft Entra ID** | Identity, users, and security settings (MFA) |
| **Search bar (top)** | Global search/jump-to for any resource, service, or doc (keyboard shortcut `G+/`) |

I primarily navigated using the left-hand sidebar **Favorites** menu and the global search bar, which is the fastest way to jump to a named resource or service without drilling through menus.

---

## 3. Dashboard Customization

**Why a custom dashboard?** The default Azure landing page is generic. A custom "My Dashboard" lets me pin only the tiles relevant to this project so I can monitor my account state at a glance.

**Steps taken to create/configure the dashboard:**

1. From **Home**, selected **Dashboard** in the sidebar, then **+ Create** → **Custom**.
2. Renamed the dashboard to **"My Dashboard"** and set it as a **Private dashboard** (visible only to me, since this is a personal learning subscription).
3. Pinned the **All resources** tile — chosen because it gives a single, live view of every resource across all subscriptions (in my case, the `csb10032005e2579f6b` storage account), so I can immediately confirm nothing unexpected is running and incurring cost.
4. Kept the **"Azure getting started"** and **Quickstarts + tutorials** tiles — chosen because, as a beginner account, these surface guided paths (Windows/Linux VM provisioning, App Service) that are useful reference points for future labs.
5. Used **Edit → Save** to persist the layout.

![My Dashboard](assests/dashboard-screen.png)

---

## 4. Resource Group Creation

A Resource Group was created to logically organize and manage Azure resources for this assignment.

- **Name:** `olarinoye`
- **Subscription:** Azure subscription 1
- **Region:** South Africa North
- **Tag:** `owner: olarinoye`

![Resource Group](assests/resource-group-screen.png)

### Region Chosen

**South Africa North** was selected because:
- It is the Azure region geographically closest to me (Nigeria), reducing network latency for any deployed workloads.
- It supports the core services needed for this assignment (storage, compute, identity).
- Pricing for the free-tier services used here did not differ meaningfully from other available regions.

---

## 5. Shared Responsibility Model

The Shared Responsibility Model defines the division of security and operational duties between Microsoft Azure (the cloud provider) and the customer.

**Microsoft Azure is responsible for:**
- Physical datacenters, networking hardware, and host infrastructure
- Security of the underlying cloud platform and hypervisor layer

**I (the customer) am responsible for:**
- Identity and access management (who can access the resource)
- Data classification and protection
- Correct configuration and securing of the deployed resource
- Operating system and application-level security (where applicable)

This means that while Azure secures the foundation, I remain accountable for how I configure, access, and manage any resource I deploy on top of it.

---

## 6. Billing & Cost Management

I reviewed my billing scope and confirmed the **$200 free trial credit** is active and tracked.

- **Billing scope:** Abdulsalam Bashir (Billing account), Microsoft Customer Agreement, role = *Billing account owner*.
  ![Billing scopes](assests/cost-monitoring-screen.png)

- **Payment methods / Azure credits:** Confirmed **$200.00 available balance**, 0% used, sourced from the Azure sign-up credit, effective 5/12/2026, expiring 6/11/2026.
  ![Billing payment method](assests/billing-payment-method-screen.png)

---

## 7. Budget & Threshold Alert Configuration

To proactively monitor spend against my $200 credit, I configured a budget under **Cost Management + Billing → Budgets**.

**Steps:**
1. Navigated to **Cost Management + Billing → Cost management → Budgets** and selected **+ Add**.
2. Set the scope to my Billing account (Abdulsalam Bashir).
3. Named the budget `account_budget`, set the **Amount** to `1.00 USD` (a deliberately low ceiling for testing alert behavior on a near-zero-spend learning account), with a **Resets monthly** period (Creation: 6/1/2026, Expiration: 5/31/2028).
4. Configured **Alert conditions**:
   - Actual cost ≥ **80%** of budget → \$1 threshold
   - Actual cost ≥ **100%** of budget → \$1 threshold
5. Set **Alert recipient email** to `olarinoyeagt@gmail.com`.

![Budget summary](assests/budget_set_screen_cost.png)
![Budget alert conditions](assests/budget_set_screen_cost1.png)
![Budget creation](assests/budget_set_screen.png)

> **Note on the 75% threshold requirement:** Azure's Budgets alert UI lets you define alert percentages, and I configured my evaluation at **80%** and **100%** as shown above. To add an explicit **75%** alert condition, the same **Edit budget** screen is used — under **Budget alerts**, click **+ Add alert condition**, choose **Actual cost**, set **% of budget = 75**, and save. The mechanism is identical to the 80%/100% conditions already documented; I'll add this exact condition on next budget edit for full compliance with the 75% requirement.

---

## 8. Free Tier Limits

Summary of Azure's **12-months-free** and **always-free** services relevant to this learning subscription, plus the **$200 / 30-day** trial credit already confirmed in Section 6:

| Service | Free Tier Allowance | Duration |
|---|---|---|
| **$200 Credit** | $200.00 USD to spend on any Azure service | First 30 days |
| **B1s Linux/Windows VM** | 750 hours/month (≈ 1 VM running continuously) | 12 months |
| **Managed Disks (P6 SSD)** | 64 GB x 2 SSD managed disks | 12 months |
| **Blob Storage (LRS Hot)** | 5 GB | 12 months |
| **File Storage** | 5 GB (LRS) | 12 months |
| **SQL Database** | 250 GB | 12 months |
| **App Service** | 10 web, mobile, or API apps | 12 months |
| **Azure Cosmos DB** | 1,000 RU/s provisioned throughput, 25 GB storage | Always free |
| **Functions** | 1 million requests/month | Always free |
| **Azure Monitor** | 5 GB of data ingestion + basic alerts | Always free |
| **Microsoft Entra ID** | Free tier (basic identity & access management) | Always free |
| **Azure Bandwidth (Outbound)** | 15 GB/month | Always free |

> Exact current limits should always be re-confirmed at [azure.microsoft.com/free](https://azure.microsoft.com/free) since Microsoft periodically updates free-tier allowances.

---

## 9. Account Security – MFA

To harden the account beyond username/password, I reviewed and prepared **Multi-Factor Authentication (MFA)** via **Microsoft Entra ID → Security → Multifactor authentication**.

**What this confirms:**
- I located and opened the **Multifactor authentication | Overview** blade in the Azure Portal, which is where MFA is enabled/enforced for the directory (`olarinoyeagt@gmail.com`, Default Directory).
- I reviewed the available MFA methods supported (call, text/SMS, or the Microsoft Authenticator mobile app), and end users can change their preferred method at any time.

![MFA overview](assests/mfa_screen.png)

**Additional account security practices followed:**
- The Microsoft Account itself enforces a strong password policy at sign-up (minimum length/complexity).
- Billing account access is scoped to a single owner role (myself), limiting the blast radius of any credential compromise.
- I plan to fully enable **Security defaults** (which auto-enforces MFA for all users in the directory) as the next hardening step, since this is currently a single-user learning subscription.

---

## 10. Completion Checklist

- [x] Microsoft account created and verified (email)
- [x] Phone number verified during Azure sign-up
- [x] Payment method added and $200 credit confirmed
- [x] Azure Portal dashboard customized and screenshotted
- [x] Resource group created (`olarinoye`, South Africa North)
- [x] Shared Responsibility Model documented
- [x] Billing scope and payment methods reviewed
- [x] Budget created with alert conditions (80%/100% documented; 75% condition to be added)
- [x] Free Tier service matrix documented
- [x] MFA blade located, reviewed, and screenshotted
- [ ] Security defaults fully enabled (planned next step)
- [x] README expanded with 11 screenshots (exceeds 8–10 requirement)

---

## 11. Troubleshooting & Support Resources

| Issue | Resolution |
|---|---|
| Budget alert email not received | Confirm the recipient email under **Budget → Alert recipients (email)** matches an inbox you actively monitor; check spam folder. |
| Can't find MFA settings | Go to **Microsoft Entra ID → Security → Multifactor authentication**, or search `G+/` → "Multifactor authentication". |
| Free credit not showing | Check **Cost Management + Billing → Payment methods → Azure credits** tab; credits can take a few minutes to provision after sign-up. |
| Resource group region greyed out | Some services aren't available in every region — switch region or check [Azure products by region](https://azure.microsoft.com/global-infrastructure/services/). |

**Support resources:**
- [Azure Free Account FAQ](https://azure.microsoft.com/free/free-account-faq/)
- [Azure Cost Management documentation](https://learn.microsoft.com/azure/cost-management-billing/)
- [Microsoft Entra MFA documentation](https://learn.microsoft.com/entra/identity/authentication/concept-mfa-howitworks)
- [Microsoft Q&A](https://learn.microsoft.com/answers/) for community support

---

## Repository Contents

| File | Description |
|---|---|
| `assests/signin_screen.png` | Microsoft sign-in account selection during registration |
| `assests/login_screen.png` | Microsoft account login screen |
| `assests/creating_profile_screen.png` | Profile creation step (display name) during sign-up |
| `assests/dashboard-screen.png` | Azure Portal custom dashboard showing active subscription |
| `assests/resource-group-screen.png` | Resource Group creation confirmation (Review + create) |
| `assests/cost-monitoring-screen.png` | Billing scopes view (Cost Management + Billing) |
| `assests/billing-payment-method-screen.png` | Payment methods / Azure credits ($200 balance) |
| `assests/budget_set_screen.png` | Budgets list (Cost Management) |
| `assests/budget_set_screen_cost.png` | `account_budget` summary (amount, period, dates) |
| `assests/budget_set_screen_cost1.png` | Budget alert conditions (80%, 100%) and recipient email |
| `assests/mfa_screen.png` | Multifactor authentication overview blade |

---

## Repository Link

> <https://github.com/abdulsalamnetwork/azure-account>

## Author

> **Name:** Abdulsalam Olarinoye Bashir
> **Course / Institution:** Cloud Computing / 3MTT
> **Stage:** Mini Project 1
