# FarmerHub UG: Granular Technical Design & Development Reference

**Note to Self:** Primary reference for development. This document bridges business logic with engineering implementation.

---

## 1. 🏗️ High-Level Architectural Blueprint

### The "One-App" Flutter Frontend

- **Philosophy:** Single codebase for Android, iOS, and Web.
- **State Management:** BLoC or Provider (Clean Architecture).
- **Platform Adaptivity:**
  - `LayoutBuilder` & `MediaQuery` for responsive breakpoints.
  - **Mobile (< 600px):** Bottom Navigation Bar, Touch-centric (FAB), Swipe-to-Action.
  - **Desktop/Tablet (> 600px):** Permanent Side Rail, Data-dense Tables, Split-screen GIS editing.
- **Offline Persistence:**
  - **SQLite + SQLCipher** (Encrypted local storage).
  - **Causal Ordering Ledger:** Every local change generates a sequential, idempotent operation log for sync.

### The FastAPI Backend Intelligence Layer

- **Version:** Python 3.12+ / FastAPI (Asynchronous Gateway).
- **Spatial DB:** PostgreSQL 16 + PostGIS (Geometry-first).
- **Task Management:** Celery + Redis 7 (Async DDS generation & ML inference).
- **National TAP Bridge:** OAuth2 secure proxy to NITA-U/UCDA Data Warehouse.

---

## 2. 🎨 UI/UX Design System Specification

### Visual Identity (Agri-Professional)

- **Brand Colors:**
  - `Primary (Success/Nature):` #2E7D32
  - `Secondary (Financial/Yield):` #F9A825
  - `Accent (Security/Trust):` #1565C0
  - `Background (Clean):` #F5F7F9
- **Typography:** Inter (for UI clarity), Roboto (for data-heavy labels).

### Universal Components (Logic & Behavior)

1.  **Batch Journey Tracker:**
    - _Visual:_ Horizontal multi-stage bar with tooltips.
    - _Logic:_ State-driven based on `batch_status` enum (Mapped -> Collected -> Processed -> Locked -> Shipped).
2.  **Contextual FAB:**
    - _Logic:_ `if (userRole == Agent) => Add Plot; else if (userRole == Exporter) => New DDS;`
3.  **Sync HUD:**
    - _States:_ Red (Offline/Disconnected), Amber (Syncing in background), Green (Synced).

---

## 3. 👥 Detailed Persona Screen Map

### 1. Farmer Journey (Mode: Farmer)

- **Landing:** "My Status" Dashboard. Big tiles: `[Onboarding Progress Bar]`, `[Total Volume Sold]`, `[Compliance Badge]`.
- **Self-Onboarding Wizard:**
  1.  Identity: National ID OCR + Phone Verification.
  2.  Land: Simplified Map View. Long-press to drop pins for "My Farm Center."
  3.  Consent: Digital Scribble (E-signature) on legal waiver.
- **Receipt Vault:** Infinite scroll list of collection events. Tap to view Weigh-Slip PDF.

### 2. Field Agent Journey (Mode: Agent)

- **Task Queue:** List of farmers assigned for verification. Filters: `Near Me`, `Pending Verif`, `Incomplete Mapping`.
- **Precision GIS Mapper:**
  - _Action:_ Toggle "Follow Me" to track walking perimeter.
  - _Action:_ Manually adjust vertices of the polygon.
  - _Rule:_ Area calculation done on-device; cross-verified on server.
- **Onboarding Proxy:** Same as Farmer Wizard but with "Mediated Consent" flag.

### 3. Coop Manager Journey (Mode: Staff - Web)

- **Operational Hub:** High-level charts (Sync success rate, plots mapped per agent).
- **Digital Inventory:** Grid view of warehouse stock. Stages: `Raw Cherry`, `Parchment`, `Green Bean (Hulled)`.
- **Mobile Money Control:** Table view of verified deliveries. Button: `Disburse All` (Triggering MTN/Airtel API).

### 4. Buyer/Exporter (Mode: Compliance)

- **Supply Chain Map:** Geo-clusters of all sourcing cooperatives. Deforestation Risk overlay (Satellite indices).
- **DDS Generator:** Select Batch -> Auto-fetch Farmer Polygons -> Fetch National IDs -> Export XML (EU Information System Format).

---

## 4. 🛠️ Core Services: Technical Implementation

### 1. AI Yield Engine (FarmerHub Core)

- **Equation:** $Y_{pred} = \sum_{i=1}^{N} \left( A_{i} \cdot n_{i} \cdot \left[ \Omega_{m} \cdot \Psi(k, \sigma) \right] \right)$
- **Input:** Sentinel-2 (B8, B4, B3) Vegetation Indices + Field observations.
- **Correction:** $\Psi(k, \sigma)$ function to decouple banana canopy from coffee understory.

### 2. Supply Chain Management (SCM)

- **Transaction Flow:**
  1.  Agent records weight at collection point (`POST /api/v1/collection`).
  2.  System generates `DigitalReceipt` with a unique cryptographic hash.
  3.  Inventory updated via Trigger (`UPDATE stock_level SET volume = volume + new_weight`).
  4.  Mobile Money webhook sent to provider.

### 3. Security (Zero-Trust)

- **Identity:** OAuth2 / OpenID Connect.
- **Multi-Tenancy:** Every DB query must include `WHERE organization_id = :current_org`.
- **PII Privacy:** Farmer National IDs encrypted via AES-256 before storage to comply with Uganda Data Protection Act.

---

## 🗺️ 5. Database Entity Roles (Note to Self)

- **Users:** ID, Role, OrgID, DeviceID (for binding).
- **Organizations:** ID, KYB_Status (Pending/Approved), TIN, LicenseDocs.
- **Farmers:** ID, Consent_Hash, Verification_Status (Self/Agent_Verified).
- **Plots:** Polygon (Geometry), Area, CropType, YieldForecast, DeforestationStatus (True/False).
- **Batches:** ID, Stage, TotalWeight, ComplianceScore, DDS_ID.
- **AuditTrail:** Immutable log of every "Status Change" (Who, When, OldValue, NewValue).

---

## 🌍 6. Regulatory Roadmap (Development Logic)

- **EUDR Module:** Decoupled business logic. Polygon intersection check with 2020 forest base-map.
- **CSDDD Module:** Labor compliance questionnaire + living wage verification logic.
- **Carbon Credit Module:** Biomass tracking based on polygon canopy density.

---

**Ready for implementation. Priority: Build Unified Mobile Gateway & Offline Sync Protocol first.**
