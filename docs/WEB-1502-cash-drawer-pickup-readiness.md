# WEB-1502 Cash Drawer Pickup readiness

## Reported symptom

During WEB-1260 validation, Teller / Cashier Management listed three active tellers (VENTANILLA, Boveda Principal, CAJERO PRINCIPAL) in one branch. Cash Drawer Pickup showed business date 2026-11-06, empty Source Teller and Destination Head Teller selections, empty MXN and USD sections and "No active source drawer or funded destination is available."

## Findings

An active teller is a window. It is not a drawer anyone may pick up from. The pickup offers a source only when the signed-in user's own staff member holds a current cashier assignment on that teller. The recording shows a source list that the backend returned empty:

- `context()` derives destinations from the eligible sources. With no source, the destination list is always empty, whether or not a head cashier is funded.
- The web-app fills the denomination tables from `sourceInventory` for the selected source. With no source, both currency sections are empty, whether or not denominations are configured. The currency headings come from `m_organisation_currency` alone.

So the recording cannot show whether a head cashier was funded or whether MXN/USD denominations existed. It shows only that no drawer was eligible as a source for the signed-in user. The reporter's database was not available, so the exact missing prerequisite is not established. The likely causes, each reproduced in the tests below, are:

1. The signed-in user has no linked staff member. The default `mifos` administrator has none.
2. The user's staff member has no cashier assignment (`m_cashiers`) on any of the active tellers.
3. The assignment or teller dates do not cover the **tenant business date**. Fineract checks cashier dates against the teller's dates, never against the business date. The recording's business date (2026-11-06) lags the calendar. A teller or assignment created with a calendar start date in December is not yet valid on that business date.
4. The drawer is already closed (reconciled) for the business date.

The backend returns eligible sources and destinations correctly once these prerequisites are met. Tests reproduced this against a real Fineract server.

### Defects found while verifying destination eligibility

The destination query did not apply two rules that cash allocation (`drawer.closed`), cash transfers, withdrawals and FX already apply:

- A head cashier whose drawer was **closed for the business date** was still offered. A cash pickup into it failed later with an inventory error. A **check-only** pickup reads no cash inventory, so it completed and moved check custody into a reconciled drawer.
- A head cashier or source whose **staff member is inactive** was still offered.

Both queries now require `m_staff.is_active`, and the destination query excludes drawers reconciled for the business date. Every other restriction is unchanged: own assignment, office hierarchy, active teller, valid dates, current-day completed `HEAD_CASHIER_ALLOCATION` in the source office, per-currency funding at preview, separate Head Teller authorization tied to the destination staff member, idempotency, locking and native postings. The API contract is unchanged.

No readiness field was added. The frontend can already explain every empty state:

| State | How the frontend can tell |
|---|---|
| User has no linked staff | `staffId` is null in the Fineract authentication response |
| No eligible source drawer | `sourceCashiers` is empty for a staff-linked user |
| No funded head cashier | `sourceCashiers` is non-empty and `destinations` is empty |
| No denominations for a currency | `currencies[].denominations` is empty |

Whether a destination is funded for a particular currency is still checked only by preview (`destination.invalid`). The frontend should show that preview error as it is.

## Administrator checklist

Complete these steps in order for the branch and the **current business date**, then select **Refresh** on Cash Drawer Pickup.

1. **Users and staff.** The operational teller and the Head Teller each sign in as a separate user, each linked to their own active staff member in the branch (or a child office).
2. **Cashier assignments.** Each staff member is assigned as a cashier to an active teller (Teller / Cashier Management → Cashiers). The assignment period and the teller's start/end dates must include the business date. When the business date lags the calendar, start dates must not be later than the business date.
3. **Denominations (WEB-1511).** Each currency to be picked up has active approved denominations (Base Teller → Denominations).
4. **Accounting.** The financial activity mappings for Cash at Main Vault (101), Cash at Teller (102) and Opening Balances Transfer Contra (300) exist. Cash allocation needs them.
5. **Opening and provisioning.** For the business date and each currency: Safe/Vault Opening, then Head Cashier Allocation to the Head Teller's drawer, then Operational Teller Allocation to the teller's drawer. Only a `COMPLETED` head cashier allocation for the **same business date** makes a destination. Earlier days do not count.
6. **Permissions.**
   - Operational teller: `READ_`, `CREATE_` and `REPRINT_BASE_TELLER_CASH_DRAWER_PICKUP`, plus Fineract's `ALLOCATECASHTOCASHIER_TELLER` and `SETTLECASHFROMCASHIER_TELLER`. The pickup posts native cashier movements as that user.
   - Head Teller: `AUTHORIZE_BASE_TELLER_CASH_DRAWER_PICKUP`. Authorization is rejected for the same user, for a user not linked to the destination drawer's staff member, or for a user outside the office hierarchy.
7. Neither drawer may already be closed for the business date.

## Read-only diagnostic queries (PostgreSQL)

Replace the `:parameters`. These queries change nothing.

```sql
-- Business date in effect (tenant date is used when the feature is disabled)
SELECT enabled FROM c_configuration WHERE name = 'enable_business_date';
SELECT type, date FROM m_business_date;

-- 1. Is the user linked to an active staff member?
SELECT u.username, u.office_id, o.hierarchy, u.staff_id, s.display_name, s.is_active
FROM m_appuser u JOIN m_office o ON o.id = u.office_id
LEFT JOIN m_staff s ON s.id = u.staff_id
WHERE u.username = :username;

-- 2-3, 7. Tellers in the branch, their cashier assignments and validity on the business date
SELECT t.id teller_id, t.name, t.state, t.valid_from, t.valid_to,
       c.id cashier_id, c.staff_id, s.display_name, s.is_active, c.start_date, c.end_date,
       (t.state = 300
        AND (t.valid_from IS NULL OR t.valid_from <= :business_date)
        AND (t.valid_to IS NULL OR t.valid_to >= :business_date)
        AND c.start_date <= :business_date AND c.end_date >= :business_date) valid_on_date,
       EXISTS (SELECT 1 FROM m_cashier_reconciliation r
               WHERE r.cashier_id = c.id AND r.business_date = :business_date) closed_on_date
FROM m_tellers t
LEFT JOIN m_cashiers c ON c.teller_id = t.id
LEFT JOIN m_staff s ON s.id = c.staff_id
WHERE t.office_id = :office_id
ORDER BY t.id, c.id;

-- 3. Active denominations per enabled currency
SELECT oc.code, COUNT(d.id) FILTER (WHERE d.active) active_denominations
FROM m_organisation_currency oc
LEFT JOIN m_service_payment_denomination d ON d.currency_code = oc.code
GROUP BY oc.code ORDER BY oc.code;

-- 4. Financial activity mappings used by cash allocation
SELECT financial_activity_type, gl_account_id
FROM acc_gl_financial_activity_account
WHERE financial_activity_type IN (101, 102, 300);

-- 5. Opening and provisioning for the business date
SELECT operation_type, status, currency_code, source_cashier_id, destination_cashier_id, amount
FROM m_cash_allocation
WHERE office_id = :office_id AND business_date = :business_date
ORDER BY currency_code, id;

-- 6. Pickup-related permissions held by a user
SELECT DISTINCT p.code
FROM m_appuser u
JOIN m_appuser_role ur ON ur.appuser_id = u.id
JOIN m_role_permission rp ON rp.role_id = ur.role_id
JOIN m_permission p ON p.id = rp.permission_id
WHERE u.username = :username
  AND (p.code LIKE '%BASE_TELLER_CASH_DRAWER_PICKUP'
       OR p.code IN ('ALLOCATECASHTOCASHIER_TELLER', 'SETTLECASHFROMCASHIER_TELLER', 'ALL_FUNCTIONS'));
```

## Validation

On 6 December 2026, against upstream `develop` at `c7763f2`:

- **Before the fix**, the extended `CashDrawerPickupPlatformServiceIntegrationTest` passed 18 of 20 tests. The two failures reproduced the defects: a closed head cashier and an inactive-staff head cashier were offered, and a check-only pickup into either completed.
- **After the fix**, `./mvnw verify` with `-Dtest=CashDrawerPickupsApiResourceTest` and these integration suites passed 47 tests (3 unit, 44 integration), with no failures or skips:
  - `CashDrawerPickupPlatformServiceIntegrationTest` (20)
  - `CashDrawerPickupsApiHttpIntegrationTest` (3)
  - `CashDrawerPickupLiquibaseIntegrationTest` (1)
  - `CashInventoryReadPlatformServiceIntegrationTest` (7)
  - `EndOfDayClosingPlatformServiceIntegrationTest` (16)

The PostgreSQL service suite covers these cases:

- user without staff
- active teller with no assignment
- expired, future and out-of-term assignments
- teller starting after the business date
- inactive teller
- closed source drawer
- another cashier's drawer or branch
- inactive staff
- closed head cashier
- previous-day, incomplete and missing funding
- head cashier funded in another branch
- per-currency funding
- currency without denominations
- self-authorization and authorization without permission
- the existing cash, check, idempotency, insufficient-inventory and credential cases

`CashDrawerPickupsApiHttpIntegrationTest` runs on a real `apache/fineract:develop` container with the packaged plugin. It creates everything through the product APIs:

- a branch with active VENTANILLA, Boveda Principal and CAJERO PRINCIPAL tellers
- staff-linked teller and Head Teller users
- denominations registered through the WEB-1511 catalog API
- vault opening, head cashier provisioning and operational allocation

It verifies:

- The reported empty state, both for `mifos` (no staff) and for a staff-linked user with no assignment.
- That assignments or tellers starting after the business date are not offered.
- The source before a head cashier is assigned or funded.
- A preview with no postings.
- Rejection of a missing, self or wrong-credential authorization and of insufficient inventory, with no postings.
- A completed partial pickup (2 × 100 + 3 × 1) authorized by the separate Head Teller, then:
  - idempotent replay, retrieve and receipt
  - native cashier balances (source −203, head +203)
  - denomination inventory for both drawers
  - end-of-day preview expected cash equal to the native balance, with no shortage or overage, for both drawers

Synthetic test data only. No reporter or production environment was used.
