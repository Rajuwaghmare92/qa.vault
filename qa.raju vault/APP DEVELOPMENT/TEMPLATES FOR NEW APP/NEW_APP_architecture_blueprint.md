# SaaS / Business PWA — Technical Architecture

**Stack:** React + TypeScript + Vite · IndexedDB (Dexie) · Firebase Auth & RTDB (REST) · Google Drive & Sheets APIs

```mermaid
flowchart LR
    UI["Lazy React PWA"] --> Gate["Compat & Cloud Sync Gate"]
    Gate --> LocalDB["IndexedDB (B-Tree + Outbox + Settings)"]
    LocalDB <--> Sync["Delta Sync (CAS + Tombstones + Locks)"]
    Sync <--> Cloud["Firebase RTDB (REST + App Check + Rules)"]
    Auth["Identity Toolkit REST + AES-GCM Vault"] --> Gate
    Sync --> Backup["Google OAuth (drive.file + Sheets API)"]
```

---

## 1. UI / UX & Bundle Performance
- **Navigation:** Bottom nav (`<768px`, `0px` horizontal overflow at `375px`) + top bar with live **Online / Synced / Offline** status.
- **Inputs & Modals:** `env(safe-area-inset-bottom)`, `inputMode="decimal"`, wheel-scroll blur on number inputs, `<form onSubmit>` for `Enter`, capture-phase `Escape` close.
- **Controlled Pickers:** Custom touch-friendly autosuggest + Quick-Add master modals (avoid raw `<datalist>` on mobile); strip `, | \t` and duplicate spaces at entry.
- **Localization & Theme:** Central i18n helper + light/dark CSS tokens.
- **Code Splitting:**
  - Zero-SDK Firebase calls over `fetch`.
  - Lazy-load all secondary routes (`lazyWithRetry`) + idle `requestIdleCallback` prefetch.
  - Lazy-load print/PDF modals (`<Suspense fallback={null}>`) and dynamic-import `ExcelJS` only on export click.
  - Separate lightweight period-lock checks from heavy export builders.
- **Cache Headers:** `/assets/*` → `max-age=31536000, immutable`; `index.html`, `sw.js`, `version.json` → `no-cache, no-store, must-revalidate`.

---

## 2. Firebase Auth & Device Security
- **REST Token Flow:** `signInWithPassword` + `securetoken` refresh; retry once on `401`/`403`; attach `X-Firebase-AppCheck` header on every request.
- **Zero Web-Storage Secrets:** Never store auth/refresh tokens or session JSON in `localStorage`/`sessionStorage`. Encrypt tokens via WebCrypto **AES-GCM** and sign sessions with non-extractable **HMAC-SHA256 `CryptoKey`** in IndexedDB (multi-day sliding lifetime).
- **Compatibility & Sync Gate:** Boot probe (`indexedDB`, `localStorage`, `fetch`, `TextEncoder`, `crypto.subtle`, `isSecureContext`). Non-destructive overlay blocks mutations offline/unsynced while preserving open forms.
- **2-Role RBAC (`Admin` vs `Staff`):** Enforce in RTDB rules + UI; auto-logout Staff immediately on remote `isActive: false` or `403`.
- **Device Governance:** Track `deviceId` + sequence prefix per device; auto-recycle stale devices; support idle lock & password-gated WebAuthn biometrics.

---

## 3. Firebase RTDB + IndexedDB (Outbox Sync)
- **Local Schema:** Canonical `dateIso` (`YYYY-MM-DD`) + compound indexes (`[dateIso+isDeleted]`, `[partyId+isDeleted]`, `updatedAt`); shared `outbox` (`id, entityType, entityId, operation, baseUpdatedAt, txGroupId, payloadJson, status, attempts, createdAt`) + `settings`.
- **Offline-First Writes:** Commit domain rows + outbox ops in one IndexedDB `rw` transaction, then flush.
- **Delta Pulls:** `orderBy="updatedAt"&startAt=...` with `~2m` overlap buffer, paginated reads (`limitToFirst`), tiny metadata probes before heavy reads, pause polling when tab hidden.
- **Compare-And-Swap (CAS):** Validate `expectedPrevUpdatedAt` (`0` create, `remote.updatedAt` update/delete) server-side in RTDB `.validate` rules; resolve conflicts without losing edits.
- **Fences, Tombstones & Server Clock:**
  - Separate module reset vs. global factory-reset timestamps; clear matching fences + strip `isPurged` on JSON restore.
  - Persist tombstones (`isPurged: true` / `/tombstones`) so offline devices never resurrect deletes.
  - Auto-retention: verify server clock via RTDB `{ ".sv": "timestamp" }` (avoid CORS-hidden HTTP `Date` headers), abort on `>48h` clock skew, skip pending outbox & sealed fiscal periods, lock multi-tab via `navigator.locks`, drain in batches, evict locally on Staff devices.
- **Rules Source of Truth:** Generate `database.rules.json` via single script + `--check` in preflight.

---

## 4. Google Drive & Sheets Backup
- **Scope & Token Security:** Google Identity Services (`drive.file` + `userinfo.email` only); keep access token strictly in JS memory; handle `NEEDS_REAUTH` cleanly.
- **Quarterly In-Place Rotation:** 1 JSON + 1 Excel + 1 Google Sheet per fiscal quarter inside `<App>/<FY>/<Quarter>`; update in-place (`PATCH`) to preserve Drive history; close ending quarter before rollover; auto-catch-up after offline days.
- **Safety:** Admin-only in UI & RTDB rules; sync folder/file IDs across Admin devices; single-flight lock; escape leading `= + - @ \t \r` cells (formula injection).

---

## 5. Settings Architecture (Role-Scoped)
1. **Appearance:** Theme, dark/light mode, language, density.
2. **Business Profile:** Firm details, tax IDs, bank accounts + optimized logo/stamp/QR (**Admin password + online sync required** for bank changes).
3. **Printing:** `58mm`/`80mm`/`A4` config, Bluetooth thermal test print.
4. **Sharing:** Default share mode (PDF vs. text), phone sanitization.
5. **Data & Sync Status:** Live sync health, manual sync, device code (no destructive restore/wipe for Staff).
6. **Security:** Idle lock timer, password-gated biometric toggle.
7. **Admin Dashboard (Admin-Only):** Fleet devices & stale cleanup · DB metrics & `storage.estimate()` · Google Drive/Sheets config · Fiscal Year **Seal/Unseal/Audit Export** · Team **Block/Unblock** · Backup-first scoped purge & auto-retention (`From–To` preview → Excel/JSON backup → word + Admin password) · Integrity-checked JSON Restore (`__proto__` strip) · Ledger-preserving & Full Factory Reset.
8. **App Info & Diagnostics:** Semantic version check (`version.json`), manual, shortcuts, diagnostics, support links.

---

## 6. Party Ledgers & Financial Cascades
- **Atomic Group Commits (`txGroupId`):** Update invoice/payment + party balance + auto-expenses + stock in one DB transaction + shared `txGroupId`; compute additive balance deltas on multi-counter cloud merge.
- **Chronological Running Balance:** Sort deterministically (`date` → `timestamp` → `createdAt` → `id`); cascade delta across subsequent rows on backdated edit/delete.
- **Opening Balance Guard:** Allow `previousBalance` editing strictly on the 1st chronological record; derive all subsequent rows.
- **Voucher Isolation:** Separate payment vouchers (`REC-`, `PAY-`) from revenue/purchase volume & tax/TDS totals; support full edit (amount, date, mode, note) with expense sync.
- **Period Statements & Seals:** Dynamic `Opening Balance` (< `startDate`) + `Closing Balance` (≤ `endDate`) with `15d`/`Month`/`Custom` presets; enforce `assertFiscalPeriodUnsealed` on all mutations.

---

## 7. Cross-Platform Print, PDF & Excel
- Avoid off-screen `<iframe>` printing on mobile (`iOS`/Android drop hidden frames); render binary PDFs directly + `60s` print CSS cleanup + 1-tap share fallback instead of raw `blob:` navigation in iOS PWAs.
- Align PDF & Excel column parity; disable text wrap (`wrapText: false`) with non-Latin glyph width multipliers; sanitize formulas.

---

## 8. Security & CI/CD Gates
- **Preflight:** Strict CSP (no `unsafe-inline` scripts), cache headers, production App Check key, `--check` generated RTDB rules.
- **4 Automated Gates:** Unit math/cascade tests · Firebase Emulator rules tests (Admin/Staff/Outsider/CAS) · Strict `npm audit` + `tsc && vite build` · Headless browser E2E (login, IndexedDB, offline convergence, `0` `localStorage` leaks, `375px` mobile check).
