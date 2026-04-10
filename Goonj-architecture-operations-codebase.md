# Goonj CRM — Architecture, Operations & Codebase

| | |
|---|---|
| **Project** | Goonj CRM (CiviCRM on WordPress) |
| **Client** | Goonj (Pan-India NGO) |
| **Prepared by** | Tarun (Developer & Technical Lead, ColoredCow) |
| **Date** | April 2026 |

System architecture, operational flows, and codebase structure in one reference.

---

## Part 1: System Architecture

The Goonj CRM is built in six layers. The diagram below shows how they connect:

![goonj_crm_system_architecture (1)](https://github.com/user-attachments/assets/efad555a-4539-46e4-99e3-114e922a756d)


### Layer 1 — WordPress (CMS Layer)
- goonj-crm custom block theme (Full Site Editing, Dart Sass)
- goonj-blocks plugin (volunteer action forms, `/actions/*` URL routes)
- WP Offload Media (AWS S3 storage)
- WP Mail SMTP (email via AWS SES)

### Layer 2 — CiviCRM Core (WordPress Plugin)
- Contacts (~4 lakh) · Activities · CiviContribute · CiviMail
- CiviCampaign · CiviReport · Search Kit (376 active) · Groups · Tags

### Layer 3 — Custom Extensions (Built by ColoredCow)
- **goonjcustom** — core business logic (30 service classes, 4 CiviRules actions, QR codes, tokens, 52+ CLI scripts)
- **civiglific** — Glific/WhatsApp integration (contact sync, monetary receipt delivery)
- **civirazorpay** — Razorpay payment processor (online donations)

### Layer 4 — Third-Party CiviCRM Extensions
- CiviRules (automation engine) · Mosaico (email template builder) · theisland (UI theme)
- ECK (custom entities) · AWS SES extensions (bounce handling + sending)
- Contact Layout · Firewall · City Selector · CiviCalendar · API Key

### Layer 5 — MySQL Database
- Single database: `goonj`
- WordPress tables (`wp_*`) + CiviCRM tables (`civicrm_*`) + `civicrm_city` + `GlificGroupMap`

### Layer 6 — External Services
- AWS S3 (media storage) · AWS SES (email delivery) · Razorpay (payment processing)
- Glific (WhatsApp messaging) · Cashfree (PAN card verification)

---

### goonjcustom — Service Classes by Functional Area

![goonjcustom_services_map (1)](https://github.com/user-attachments/assets/66b4eb1a-bcd5-4237-ba3d-51def66e0733)


**Collection Operations:** `CollectionCampService`, `CollectionCampOutcomeService`, `CollectionCampVolunteerFeedbackService`, `CollectionBaseService`

**Dropping Centers:** `DroppingCenterService`, `DroppingCenterFeedbackService`, `GoonjActivitiesService`

**Institution / Corporate Partner Flows:** `InstitutionService`, `InstitutionCampaignService`, `InstitutionCollectionCampService`, `InstitutionDroppingCenterService`, `InstitutionGoonjActivitiesService`, `InstitutionMaterialContributionService`

**Volunteer Management:** `InductionService`, `UrbanPlannedVisitService`, `RuralPlannedVisitService`, `Team5000SubscriptionReminderService`

**Monetary & Receipts:** `MaterialContributionService`, `GenerateMaterialReceiptService`, `InstitutionReceiptGenerationService`

**Shared & Support:** `HelperService`, `ContactSummaryViewService`, `NavigationPermissionService`, `PanVerificationService`

**CiviRules Automation Actions:** `CreateEventForContact`, `CreateUserFromContact`, `GenerateQrCodeForContact`, `PopulateInductionSummaryForContact`

---

## Part 2: Operational Flows

### What Goonj Does

Goonj is a pan-India nonprofit channeling urban surplus (clothes, household materials) to rural communities as a catalyst for development with dignity. Key programs: material collection, Cloth for Work, Not Just a Piece of Cloth, Rahat (disaster relief), School to School.

### The Volunteer Journey


Discovers Goonj → fills volunteer form (contact created) → induction scheduled (online meeting or office visit) → completed/cancelled → WordPress user created, QR code generated → active volunteer participates in camps, visits, events → engagement history grows on their contact record.

> The CRM captures this journey so Goonj can recognize volunteers, report on engagement, and grow the movement.

### Collection Camps

Time-bound material and monetary collection drives.

<!-- 📸 ADD IMAGE: Collection camp flow (Register → Review → Authorize → Logistics → Camp runs → Dispatch → Outcome → Receipts) -->
![Collection Camp Flow](images/collection-camp-flow.png)

| Step | What happens on the ground | What happens in the CRM |
|------|---------------------------|------------------------|
| 1 | Volunteer or admin registers a camp | Camp created (CollectionCampService) |
| 2 | Goonj team reviews and authorizes | Status: Authorized |
| 3 | Logistics arranged | Logistics recorded |
| 4 | Camp runs. QR scans, materials and money contributed | Contacts updated. Contributions recorded |
| 5 | Vehicle dispatch to processing center | Dispatch recorded |
| 6 | Material authorization at processing center | Authorization recorded |
| 7 | Camp outcome and volunteer feedback | OutcomeService + FeedbackService |
| 8 | Receipts generated (material + monetary) | ReceiptService. WhatsApp via Glific |

### Dropping Centers

Long-term permanent locations for contributions. Managed by urban ops. Statuses: Active, Closed, Permanently Closed. Same flow as collection camps. CRM: `DroppingCenterService`, `DroppingCenterFeedbackService`.

### Institutions and Corporate Partners

Onboarded as organization contacts → assigned to campaigns (Goonj POC, Institution POC, Geography Type, Branches, Contribution Data) → participate in collection camps, dropping centers, and activities. CRM: `InstitutionService`, `InstitutionCampaignService`, and all `Institution*` services.

### Planned Visits

- **Urban:** People visiting GCOs to learn about Goonj. Scheduled visits. CRM: `UrbanPlannedVisitService`.
- **Rural:** Hands-on experience in implementation villages. CRM: `RuralPlannedVisitService`.

### QR Codes

At camps, dropping centers, institution locations, and offices. Scans direct to forms for registration, material or monetary contribution. Powered by goonj-blocks (`/actions/*` routes) and `GenerateQrCodeForContact` CiviRules action.

### Contributions

- **Material:** Tracked per camp/DC/office. CRM: `MaterialContributionService`.
- **Monetary:** Cash, check, bank transfer, Razorpay online. PAN verification via Cashfree. CRM: CiviContribute + civirazorpay.
- **Receipts:** Auto-generated for both. Monetary also via WhatsApp (Glific).

### Events and Campaigns

Events for meetings, awareness sessions, engagement. Campaigns group activities, mailings, and contributions under initiatives (Joy of Sharing, Dignity Diaries, Rahat, corporate partnerships). 68 active campaigns.

### Mass Communications

Email to 70,000–80,000+ via CiviMail + AWS SES. Built with Mosaico. Batched by region, sent off-peak. WhatsApp via Glific for monetary receipts.

### How Everything Connects

- **Contacts** are at the center. Every volunteer, contributor, institution, partner.
- **Activities** record what happened.
- **Contributions** track what flowed in.
- **Campaigns** group everything under initiatives.
- **Groups/Tags** organize contacts for targeting and access control.

> When working on any feature or bug: which of these five entities does this touch?

---

## Part 3: Codebase Architecture

### WordPress Layer

- **Theme (goonj-crm):** Custom block theme. Dart Sass styling. Login/redirect hooks. AJAX city endpoint.
- **Plugin (goonj-blocks):** Gutenberg block for action forms. `/actions/*` URL routes validating via CiviCRM API4.
- **Other plugins:** S3 offload, WP Mail SMTP, civicrm-wp-member-sync, wordfence, user-role-editor, user-switching, peters-login-redirect.

### CiviCRM Core

WordPress plugin. Contacts (~4 lakh), Activities, CiviContribute, CiviMail, CiviCampaign, CiviReport, Search Kit (376 active).

### Custom Extensions (Built by ColoredCow)

- **goonjcustom:** Core business logic. 30 service classes, 4 CiviRules actions, custom tokens, 9 form link classes, 52+ CLI scripts, QR code generation.
- **civiglific:** Glific/WhatsApp integration. Contact sync, receipt delivery, cron sync.
- **civirazorpay:** Razorpay payment processor for online donations.

### Third-Party CiviCRM Extensions

These are community and vendor extensions, not built by ColoredCow:

- CiviRules — rule-based automation engine (triggers the 4 custom actions in goonjcustom)
- Mosaico — drag-and-drop email template builder
- theisland — CiviCRM admin UI theme (Bootstrap v3)
- ECK — extra custom database entities
- AWS SES extensions (2) — bounce/complaint webhooks + email sending
- Contact Layout — custom contact summary page configuration
- Firewall — CiviCRM-level security
- City Selector, CiviCalendar, API Key, Dashboard Refresh

### Database

Single MySQL database `goonj` with `wp_*` and `civicrm_*` tables. Custom: `civicrm_city`, `GlificGroupMap`.

### CI/CD

- **Staging:** Push to `dev` → GitHub Actions auto-deploys via SSH.
- **E2E Tests:** Playwright, 11 specs. PRs labeled "in review" or nightly cron.
- **Code Review:** AI-powered via Claude Code on PRs labeled "ready for review."
- **Flow:** Local → dev branch → staging (auto) → verify → production (manual).

### Key Files

| File | Location | Purpose |
|------|----------|---------|
| `wp-config.php` | Root | WordPress + CiviCRM config |
| `civicrm.settings.php` | `wp-content/uploads/civicrm/` | CiviCRM core settings |
| `goonjcustom.php` | `civi-extensions/goonjcustom/` | Main extension hooks |
| `constants.php` | `goonjcustom/config/` | App-wide constants |
| `functions.php` | `themes/goonj-crm/` | Theme hooks + AJAX |
| `style.scss` | `themes/goonj-crm/` | Theme SCSS source |
| `render.php` | `plugins/goonj-blocks/build/` | Block render logic |
| `installation.md` | `docs/` | Local setup |
| `deployment.md` | `docs/` | Staging deployment |
| `upgrading.md` | `docs/` | Upgrade notes + custom mods |

### Service Class to Operations Map

| Service Class | Goonj Operation | Who Uses It |
|---------------|----------------|-------------|
| `CollectionCampService` | Camp lifecycle | Volunteers, admins |
| `CollectionCampOutcomeService` | Camp results | Goonj team |
| `CollectionCampVolFeedbackSvc` | Post-camp feedback | Volunteers |
| `DroppingCenterService` | DC operations | Urban ops |
| `DroppingCenterFeedbackService` | DC feedback | Contributors |
| `GoonjActivitiesService` | Goonj activities | Goonj team |
| `InductionService` | Volunteer onboarding | Goonj team |
| `UrbanPlannedVisitService` | GCO visits | Urban ops |
| `RuralPlannedVisitService` | Rural visits | Goonj team |
| `MaterialContributionService` | Material donations | System |
| `GenerateMaterialReceiptSvc` | Material receipts | Auto-generated |
| `InstitutionService` | Corp onboarding | Goonj team |
| `InstitutionCampaignService` | Inst. campaigns | Goonj team |
| `InstitutionCollCampService` | Corporate drives | Institutions |
| `InstitutionDropCtrService` | Corporate DCs | Institutions |
| `InstitutionGoonjActService` | Corporate activities | Institutions |
| `InstitutionMatContribSvc` | Corporate materials | System |
| `InstitutionReceiptGenSvc` | Corporate receipts | Auto-generated |
| `PanVerificationService` | PAN verification | System |
| `Team5000SubReminderSvc` | Donor reminders | Automated |
| `NavigationPermService` | Menu access | System |
| `ContactSummaryViewSvc` | Contact profiles | All users |
| `HelperService` | Utilities | Internal |

### Architecture Notes

- **Shared database:** WordPress and CiviCRM in one MySQL instance. Performance issues affect both.
- **goonjcustom is critical:** Nearly all Goonj-specific logic lives here.
- **CiviRules drives automation:** 4 custom actions fire based on rules. CiviRules itself is a third-party extension.
- **goonj-blocks bridges WP and CiviCRM:** `/actions/*` URLs validate via API4.
- **Upgrades need care:** `upgrading.md` lists custom mods to re-apply.
- **Two SES extensions:** `aws-ses-master` (webhooks) + `ses-1.3.15` (sending). Both required.

---

*System architecture, operational flows, and codebase in one reference.*

**Prepared by:** Tarun, Developer & Technical Lead (ColoredCow)
