# Payroll Management System — Memory & Documentation

## Repository & Project Overview
- **Single-File SPA Architecture**: Entire application logic, styles, HTML structure, state management, and Firebase handlers are contained in `index.html`.
- **Database Root**: Firebase Realtime Database path `FB_ROOT = 'pdcs'`.
- **Authentication Credentials**:
  - Super Admin: `superadmin` / `superadmin@pdcs`
  - Staff Accounts: Defined in `DB.staff_users` with production credentials stored in Firebase (e.g., `maria131` / `alionline`).

---

## Core Data Structures (`DB`)
- `DB.staff_users`: Array of staff records (`{id, username, password, name, section, designation, salary, security, security_pct, security_paid, left_month, join_month, ...}`).
- `DB.attendance`: Month-keyed object `{ [month]: { [staffId]: { days, t_late, absent, hl, casual_leave, annual_leave, sick_leave } } }`.
- `DB.salary_sheets`: Month-keyed object `{ [month]: { [staffId]: true/slipData } }`.
- `DB.staff_approvals`: Month & staff-keyed object `{ [month]: { [staffId]: { [slotKey]: { status, remarks, by, date } } } }`.
- `DB.approvals`: Month & slot-keyed object `{ [month]: { [slotKey]: dateOrOverrideString } }`.
- `DB.approver_map`: Slot assignment mapping `{ [slotKey]: staffId }`.
- `DB.approver_config`: Admin-configured approver slots `[{ key, label, sections: [] }]`.

---

## Business Logic & Fixed Edge Cases

### 1. Attendance & Salary Deduction Rules
- **Effective Month**: The direct absent deduction policy takes effect **from August 2026 onward (`month >= '2026-08'`)**. Prior months (`month < '2026-08'`) preserve historical quota-covered calculations so previous months' salary sheets are never altered.
- **Absent Days (from Aug 2026)**: Both **deduct from salary** (1 full day of pay deducted per absent day: `(salary / days) * absent`, reflected under `D.Lea` in the salary sheet) **AND absorb/consume the annual leave quota** (1 quota day per absent day in `countLeavesUsed()`).
- **Casual Leave (`Cas.L`)**: Deducts from salary (1 full day of pay deducted per day, added to `D.Lea`), unpaid leave with no quota.
- **Annual (`Ann.L`) & Sick Leave (`Sick.L`)**: Quota-covered paid leaves (consume remaining leave quota, 0 salary deduction).
- **Lates (`T.Late`)**: First 2 free, then `(t_late - 2) / 4` deducted days.
- **Half Leave (`Half.L`)**: Each half leave = 0.5 day deducted.

### 2. Security Deduction Logic, Cap & Historical Locking
- **Cap**: 1× basic salary (`monthCap = salaryForMonth(st, month)` per month; once completed in an earlier month, stays completed across later salary increments).
- **Calculation**:
  - `calcSecurityTimeline(st)` solves security chronologically across generated sheets, honoring locked snapshots first (`DB.salary_sheets[m][sid] = { issued: true, secDed, secPct, secCompleted, locked: true }`), then skipping pre-joining (`m < join_month`), post-departure (`m > left_month`), and stopped (`m >= security_stop_month`) months, and applying `monthCap`.
  - `calcTotalSecurityDeducted(staffId)` sums initial pre-portal security (`st.security_paid`) + actual security deductions (`sl.secDed`) from all generated salary sheets.
  - `getSecuritySummary(staffId, refMonth)` provides unified status/progress for Staff Records and Staff Home.
- **Stop / Completed From Month (`st.security_stop_month`)**:
  - Optional `'YYYY-MM'` month that stops monthly security deductions from that month onward without retroactively altering earlier months.
- **Release Snapshots & History Recovery**:
  - Releasing a salary snapshots `{ issued: true, secDed, secPct, secCompleted, locked: true }` onto `DB.salary_sheets[m][sid]` (and `genSheet` preserves locked entries).
  - `staffIssued(m, sid)` / `staffIssuedMonths(sid)` / `monthsWithSheets()` treat both `DB.salary_sheets` and `DB.staff_releases` as issued so late-entered staff whose salary was released still count in PDF archives, `Total Sec. Ded.`, and recovery.
  - `findMissingSheetEntries()` / `openModal('sync_missing_sheets')` surfaces active staff added after sheet generation so they can be synced into existing sheets (and `addStaff` / `editStaff` prompts to include them automatically).
  - `analyzeSecurityRecovery()` / `openModal('recover_security')` compares unlocked released months against `DB.staff_releases[m][sid].amount` to restore and lock historical deductions and adjust cumulative `security_paid` overrides.
- **Left Staff Security Exemption**:
  - Active payroll months (including the staff member's **last working month** `month <= st.left_month`) DO deduct security.
  - Exemption from security ONLY applies to months *after* departure (`month > st.left_month`).
  - Condition: `st.left_month && month > st.left_month`.

### 2. Approval Pipeline & Overrides
- `staffApprovalBy(m, sid, key)` prioritizes per-staff approval records (`DB.staff_approvals[m][sid][key]`) before slot-level approvals (`DB.approvals[m][key]`).
- Distinguishes assigned approver sign-offs from Director overrides (`Director (override)`).
- The `pipe_approvals` breakdown modal displays slot completion badges (`Complete`, `In Progress`, `Director Override`) and attributes sign-offs correctly.

### 3. UI & Rendering Fixes
- **Sticky Table Headers**: Table headers (`<thead><th>`) are styled with `position: sticky; top: 0; z-index: 15; background: var(--surface); box-shadow: inset 0 -1px 0 var(--border)`. Section header rows (`tr.sec-hdr-row td`) are non-sticky inline dividers.
- **Section-Wise Serial No Sorting**:
  - Helper `getSortedStaff(staffList)` sorts staff by Serial No / ID (`extractSN` parses numeric portion e.g., `S1, S2, S3... S10, S11...` or `A1, A2...`).
  - Reusable sort picker (`sortPickerHTML()`) allows toggling between `Serial No (S.No / ID)`, `Name`, and `Staff ID`.
- **Local Cell Edit & Scroll Stability**:
  - `saveField()` sets `IS_LOCAL_SAVE = true` during local saves.
  - Firebase `.on('value')` listener checks `!IS_LOCAL_SAVE && !isEditing` before triggering `R()`, preventing DOM destruction and scroll resets while typing in cells.
  - `R()` captures and restores scroll positions of `.content` and all `.tbl-wrap` / `div[style*="overflow-x:auto"]` containers, as well as cell input focus.

### 4. Data Archive & PDF Export (Temporary / One-Time Staff Support)
- **Temporary Staff Records**: `DB.monthly_additions[m]` stores one-time / temporary staff records.
- **Archive Export**: `generateArchive()`, `buildAndOpenArchive()`, and `openArchiveWindow()` render both regular staff blocks (`archiveStaffBlock`) and temporary staff blocks (`archiveTempStaffBlock`) in monthly, yearly, individual, and complete history PDF exports.
- **CSV Export**: `downloadStaffDetailsCSV()` exports both regular and temporary staff records.
- **Stored Periods Table**: `pgDataArchive()` displays counts for Regular Salary records, Attendance, Temp Staff, and Signed Receipts per stored month.
- **Staff Salary Visibility Control (`DB.settings.published_months`)**:
  - Months before November 2026 (`m < '2026-11'`) default to visible unless explicitly hidden (`false`); November 2026+ and newly generated sheets (`genSheet`) start hidden (`false`) from staff portals until either released to that staff member (`staffReleased(m, sid)`) or explicitly published (`true`) via **Show to staff** (`toggleSalaryVisibility`).
  - Sidebar **Salary Visibility** page (`pgSalaryVisibility`) lists all generated months with per-month **Show to staff** / **Hide from staff** toggles and bulk actions. Approvers (`pgAllSlips`), Director (`pgApproveRelease`), and Admins still see generated sheets normally.

---

## Git Repository Details
- **Remote URL**: `https://github.com/pdcs2693-a11y/payroll.git`
- **Branch**: `main`
