# Bug Scan Report

Automated scan of recent repositories for high-confidence bugs. Each bug was reproduced before a fix was proposed.

---

## 1. `ayziodb` — Modal backdrop click-to-close is broken

**File:** `components/PlanetDetailModal.tsx` line 279  
**Severity:** High — users cannot close the modal by clicking outside it

**Root cause:** The backdrop overlay element has `pointer-events-none`, which prevents all pointer events from reaching it. The `onClick={onClose}` handler on that element is dead code.

```tsx
// BEFORE (broken)
<div className="absolute inset-0 pointer-events-none" onClick={onClose}></div>

// AFTER (fixed)
<div className="absolute inset-0" onClick={onClose}></div>
```

**Patch:** `patches/ayziodb-fix-modal-backdrop.patch`

---

## 2. `Joy-Okul-Modulu` — Dashboard shows "Aralık" (December) every month

**File:** `app/crm/dashboard/page.tsx` line 169  
**Severity:** High — wrong date displayed to every user, every day except December

**Root cause:** The month name is hardcoded as the Turkish word "Aralık" instead of using `toLocaleDateString` with `month: "long"`.

```tsx
// BEFORE (broken) — always shows "Aralık"
{new Date().toLocaleDateString("tr-TR", { day: "numeric" })} Aralık{" "}
{new Date().toLocaleDateString("tr-TR", { year: "numeric" })}

// AFTER (fixed) — shows correct month
{new Date().toLocaleDateString("tr-TR", { day: "numeric", month: "long", year: "numeric" })}
```

---

## 3. `Joy-Okul-Modulu` — Visit type enum values don't match database

**Files:** `components/crm/add-visit-dialog.tsx` lines 307-311, `app/crm/visits/page.tsx` lines 28-34  
**Severity:** High — 3 out of 5 visit type options cause Supabase insert failures

**Root cause:** The UI dropdown offers `FIRST_CONTACT`, `PRESENTATION`, `NEGOTIATION` but the database enum (`visit_type` in `lib/types/database.ts`) only accepts `INITIAL`, `FOLLOWUP`, `DEMO`, `TECHNICAL`, `CONTRACT`, `OTHER`.

| UI Value (broken) | DB Enum (correct) |
|---|---|
| `FIRST_CONTACT` | `INITIAL` |
| `PRESENTATION` | *(no equivalent — use DEMO or OTHER)* |
| `NEGOTIATION` | *(not a visit_type — it's a school_status)* |

---

## 4. `Joy-Okul-Modulu` — Proposal status badge uses APPROVED instead of ACCEPTED

**File:** `app/crm/proposals/page.tsx` lines 21-26  
**Severity:** Medium — accepted proposals show gray (default) styling instead of green

**Root cause:** The status badge map uses `APPROVED` as a key, but the database enum is `ACCEPTED`. Also missing coverage for `EXPIRED` and `CANCELLED` statuses.

---

## 5. `Joy-Okul-Modulu` — Kanban board uses invalid school_status values

**File:** `app/crm/kanban/page.tsx` lines 47, 59  
**Severity:** High — two Kanban columns are always empty

**Root cause:**
- `VISITED` is not a `school_status` value → should be `NEEDS_ANALYSIS`
- `NEGOTIATING` is not a `school_status` value → should be `NEGOTIATION`

Schools in `NEEDS_ANALYSIS` or `NEGOTIATION` status never appear on the board.

---

## 6. `Joy-Okul-Modulu` — Dashboard pipeline query uses wrong status

**File:** `app/crm/dashboard/page.tsx` line 62  
**Severity:** Medium — pipeline count is always 0 for negotiating schools

**Root cause:** Query filters by `NEGOTIATING` but the correct enum value is `NEGOTIATION`.

---

## 7. `Fievm` — Stars component crashes with RangeError

**File:** `index.tsx` lines 70-75  
**Severity:** Medium — `String.repeat()` throws if count > 5 or < 0

**Root cause:** No bounds check on `count`. `'★'.repeat(5 - count)` produces a negative argument when `count > 5`, causing `RangeError: Invalid count value`.

```tsx
// BEFORE (crashes if count > 5)
{'★'.repeat(count)}
{'★'.repeat(5 - count)}

// AFTER (clamped)
const filled = Math.max(0, Math.min(count, 5));
const empty = 5 - filled;
{'★'.repeat(filled)}
{'★'.repeat(empty)}
```

**Patch:** `patches/fievm-fix-stars-crash.patch`

---

## How to apply patches

```bash
# ayziodb
cd ayziodb
git apply ../patches/ayziodb-fix-modal-backdrop.patch

# Joy-Okul-Modulu
cd Joy-Okul-Modulu
git apply ../patches/joy-okul-modulu-fix-enum-mismatches.patch

# Fievm
cd Fievm
git apply ../patches/fievm-fix-stars-crash.patch
```
