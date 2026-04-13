# ABe Accounting Platform — Phase 2: Complete Feature Overhaul & Full Module Expansion

## Purpose
This document captures the Phase 2 implementation scope for the ABe Accounting Platform, including:
- Global CRUD reliability fixes
- Full module expansion (GST, Income Tax, HR, Manufacturing, Reporting, Security)
- Plugin and integration constraints (Firebase Auth/Storage Web plugin, Supabase, Razorpay Subscription plugin)
- PWA/mobile GST workflows
- GSTN API integration requirements
- Multi-GSTIN consolidated dashboard requirements

It is intended to be used as the engineering baseline for implementation and QA.

## Non-Negotiable Platform Constraints

1. **Authentication**: Email/password only (no social login).
2. **Firebase plugin**: Must be attached in app plugin list and set to Enabled + Active + Load on App Startup.
3. **Razorpay subscription plugin**: Must be attached in app plugin list and set to Enabled + Active + Load on App Startup.
4. **Data persistence**: All relational data via Supabase with strict `company_id` context and real-time operations.
5. **GSTN APIs**: Access only from server-side Supabase Edge Functions.
6. **PWA**: Manifest + service worker required; static shell caching only; do not cache Supabase/GSTN API responses in SW.

## Critical Fixes (Highest Priority)

### 1) Mandatory company context on every write
```ts
export const enrichWithCompanyContext = <T extends Record<string, unknown>>(data: T) => {
  const activeCompanyId = getActiveCompanyId();
  if (!activeCompanyId) {
    throw new Error('No active company selected. Cannot save data.');
  }

  return {
    ...data,
    company_id: activeCompanyId,
    updated_at: new Date().toISOString(),
  };
};
```

### 2) Updates must scope by `id` + `company_id`
```ts
const updateRecord = async (table: string, id: string, updates: Record<string, unknown>) => {
  const enriched = enrichWithCompanyContext(updates);

  const { data, error } = await supabase
    .from(table)
    .update(enriched)
    .eq('id', id)
    .eq('company_id', enriched.company_id)
    .select();

  if (error) throw new Error(`Update failed on ${table}: ${error.message}`);
  if (!data || data.length === 0) {
    throw new Error('Record not found or you do not have permission to edit this record.');
  }

  return data[0];
};
```

### 3) Deletes must scope by `id` + `company_id`
```ts
const deleteRecord = async (table: string, id: string) => {
  const activeCompanyId = getActiveCompanyId();
  if (!activeCompanyId) throw new Error('No active company selected.');

  const { error } = await supabase
    .from(table)
    .delete()
    .eq('id', id)
    .eq('company_id', activeCompanyId);

  if (error) throw new Error(`Delete failed on ${table}: ${error.message}`);
};
```

### 4) Edit forms initialize from fetched record
- Fetch by `id` + active `company_id`
- Set form state from returned row
- Show inline error and keep modal closed if fetch fails

### 5) Save button behavior (global rule)
- Save fires on first click (no extra confirmation)
- Button enters loading + disabled state immediately
- All inputs disabled during submission
- Success toast: `Record saved successfully.` (auto-dismiss 4s)
- Error toast: exact backend error message
- Restore interactability in `finally`

### 6) Delete confirmation
- Must show confirmation prompt before destructive delete

### 7) Income Tax Dashboard load-on-mount
On mount, trigger all fetches in parallel using active `company_id` + selected assessment year:
- KPI summary
- Client filing status list
- Deadline calendar
- To-do tasks
- Compliance reminders

Rules:
- Section-level skeletons
- Section-level retry errors (isolated failures)
- Re-fetch on year/filter changes
- Client list sorted by deadline ascending, overdue first
- Calendar highlights overdue (red), due today (orange) immediately
- To-do list sorted by due date ascending
- Reminders sorted by urgency: Overdue > Due Today > Due within 7 days > Others

## Major New Functional Areas

### Multi-GSTIN Management Dashboard
Provide aggregated visibility across all GSTINs for the active company:
- Period/year/GSTIN filters
- KPI row (liability, ITC, net payable, pending returns, overdue returns)
- GSTIN-wise liability/ITC table with status color coding
- ITC utilization chart (available vs utilized vs carry-forward)
- Compliance cards for GSTR-1/GSTR-3B state
- Pending approvals list with inline approve/reject
- Export to Excel/PDF

### GSTN API Integration
- Credentials configured under Settings > Tax Configuration > GSTN API Configuration
- Encrypted credentials at rest in Supabase
- Session token validate/refresh before calls
- Filing and GSTR-2B calls logged in `gstn_api_logs`
- Filing flow returns ARN on success, keeps pending on failure
- GSTR-2B fetch replaces records for same GSTIN+period and triggers reconciliation rerun

### PWA GST Compliance Experience
- Valid manifest + service worker registration on startup
- Mobile-optimized views for Multi-GSTIN, Compliance Monitoring, Filing Approval, Pending Approvals
- Offline banner and cached GST compliance data (IndexedDB, 24h TTL)
- Disable GSTN-dependent actions when offline
- Push notifications for GST workflow events with authenticated deep links

## New / Updated Supabase Tables

```sql
CREATE TABLE IF NOT EXISTS gstn_api_config (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL UNIQUE,
  client_id TEXT NOT NULL,
  client_secret_encrypted TEXT NOT NULL,
  username TEXT NOT NULL,
  session_token_encrypted TEXT,
  token_expiry TIMESTAMPTZ,
  auto_refresh_enabled BOOLEAN NOT NULL DEFAULT true,
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE IF NOT EXISTS gstn_api_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL,
  gstin TEXT,
  return_type TEXT,
  period TEXT,
  api_endpoint TEXT NOT NULL,
  request_payload_summary TEXT,
  response_status TEXT NOT NULL CHECK (response_status IN ('success', 'failed', 'rate_limited')),
  response_arn TEXT,
  error_code TEXT,
  error_message TEXT,
  called_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE IF NOT EXISTS gstr2b_data (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL,
  gstin TEXT NOT NULL,
  period TEXT NOT NULL,
  supplier_gstin TEXT,
  supplier_name TEXT,
  invoice_number TEXT,
  invoice_date DATE,
  taxable_value NUMERIC(18,2) DEFAULT 0,
  igst NUMERIC(18,2) DEFAULT 0,
  cgst NUMERIC(18,2) DEFAULT 0,
  sgst NUMERIC(18,2) DEFAULT 0,
  itc_availability_status TEXT,
  fetched_at TIMESTAMPTZ DEFAULT now()
);
```

## Implementation Checklist

- [ ] Wire company context injection into all create/update operations.
- [ ] Enforce `id + company_id` predicates for all updates/deletes.
- [ ] Standardize save/delete UX behavior across all forms/modules.
- [ ] Implement Income Tax dashboard load-on-mount orchestration with isolated retries.
- [ ] Add GSTN config page and secure Edge Function flow.
- [ ] Add GST return filing + GSTR-2B fetch via Edge Functions.
- [ ] Add Multi-GSTIN consolidated dashboard.
- [ ] Add PWA manifest/service worker and mobile GST workflows.
- [ ] Validate acceptance criteria and edge-case handling.

## Source
This file is a normalized project copy of the Phase 2 requirements supplied by product stakeholders on 2026-04-13.
