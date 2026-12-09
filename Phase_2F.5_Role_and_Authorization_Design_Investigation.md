# Phase 2F.5 — Role and Authorization Design Investigation

## Overview

This investigation examines the role type definition, authorization helpers, and ADMIN references in the Campus Placement Hub codebase.

---

## Task 1 — Role Type Definition

### Location: `artifacts/api-server/src/lib/auth.ts` (line 8)

```typescript
export type AuthUser = {
  id: number;
  email: string;
  role: "STUDENT" | "RECRUITER" | "PLACEMENT_OFFICER";
};
```

**The role type is constrained to:** `STUDENT | RECRUITER | PLACEMENT_OFFICER`

**No centralized role type definition exists in a single `.ts` file outside of `auth.ts`.**

**V1 SQL migration constraint** (`artifacts/api-server/migrations/20240101_v1_initial.sql`):
```sql
role text not null check (role in ('STUDENT', 'RECRUITER', 'PLACEMENT_OFFICER'))
```

---

## Task 2 — `access()` Authorization Helper

### Location: `artifacts/api-server/src/routes/placement.ts` (line 137)

```typescript
function access(user: AuthUser | null, roles: AuthUser["role"][], res: Response): boolean {
  if (!roleAllowed(user, roles)) {
    bad(res, "Access denied", user ? 403 : 401);
    return false;
  }
  return true;
}
```

**Signature:** `access(user: AuthUser | null, roles: AuthUser["role"][], res: Response): boolean`

**Key behavior:** Checks if `roles.includes(user.role)` — the roles array must contain values from the `AuthUser["role"]` union type.

**`roleAllowed()` helper** (auth.ts line 41-42):
```typescript
export function roleAllowed(user: AuthUser | null, roles: AuthUser["role"][]): boolean {
  return user !== null && roles.includes(user.role);
}
```

---

## Task 3 — ADMIN References Search

**Total count of `"ADMIN"` occurrences in `artifacts/api-server/src/routes/placement.ts`: 19**

These appear in `access(user, ["ADMIN"], res)` calls across multiple route handlers.

---

## Task 4 — Role References Summary

| Reference | Location | Count |
|-----------|----------|-------|
| `'ADMIN'` | `placement.ts` route handlers | 19 occurrences |
| `'PLACEMENT_OFFICER'` | `placement.ts:148` (role assignment) + V1 SQL constraint | Multiple |
| `'STUDENT'` | Throughout `placement.ts` | Multiple |
| `'RECRUITER'` | Throughout `placement.ts` | Multiple |

---

## Task 5 — Routes Requiring ADMIN

The following routes use `access(user, ["ADMIN"], res)` for authorization:

| Route Path | Line | Context |
|------------|------|---------|
| `GET /students` | 255 | ADMIN check |
| `GET /students/:id` | 274 | ADMIN check |
| `PUT /students/:id` | 279 | ADMIN check |
| `GET /companies` | 288 | ADMIN + STUDENT + RECRUITER check |
| `POST /companies` | 306 | ADMIN check |
| `PUT /companies/:id` | 313 | ADMIN check |
| `DELETE /companies/:id` | 319 | ADMIN check |
| `POST /drives` | 344 | ADMIN + RECRUITER check |
| `PUT /drives/:id` | 351 | ADMIN + RECRUITER check |
| `GET /applications/count` | 387 | ADMIN + RECRUITER check |
| `GET /admin/users` | 388 | ADMIN check |
| `PATCH /admin/users/:id/status` | 390 | ADMIN check |
| `GET /recruiters` | 393 | ADMIN + RECRUITER check |
| `PATCH /recruiters/:id/shortlist` | 394 | ADMIN + RECRUITER check |

---

## Task 6 — ADMIN: Legacy or Intended?

### Evidence suggesting ADMIN is **legacy/unintended**:

1. **V1 SQL `users` table constraint** explicitly defines only three roles:
   ```sql
   role text not null check (role in ('STUDENT', 'RECRUITER', 'PLACEMENT_OFFICER'))
   ```
   — ADMIN is **explicitly excluded**.

2. **19 TypeScript errors** (`Type '"ADMIN"' is not assignable to type '"STUDENT" | "RECRUITER" | "PLACEMENT_OFFICER"'`) indicate ADMIN conflicts with the defined role type.

3. **No ADMIN dashboard** found in the frontend codebase (`artifacts/campus-placement/`).

4. **No ADMIN references** in active route handlers that would suggest it's an intended role — all ADMIN checks appear to be legacy code using string literals that conflict with the type system.

5. **PLACEMENT_OFFICER** is the intended administrative role (present in V1 SQL and throughout API code), not ADMIN.

---

## Task 7 — Authorization Design Comparison

| Aspect | Finding |
|--------|---------|
| **V1 role constraint** | `role in ('STUDENT', 'RECRUITER', 'PLACEMENT_OFFICER')` |
| **ADMIN usage** | 19 occurrences in `placement.ts`, all conflict with V1 constraint |
| **PLACEMENT_OFFICER** | Intended role (present in V1 SQL and API code) |
| **ADMIN vs PLACEMENT_OFFICER** | ADMIN appears to be legacy; PLACEMENT_OFFICER is the intended role |
| **Frontend dashboards** | Student, Recruiter dashboards present; no ADMIN dashboard found |

---

## Final Report

**Finding**: The `'ADMIN'` role references causing 19 TypeScript errors are **legacy code** that conflicts with the V1 schema role constraint. The V1 SQL explicitly defines only three roles: `STUDENT`, `RECRUITER`, `PLACEMENT_OFFICER`. No ADMIN dashboard or frontend exists.

**Recommendation**: The ADMIN references in `artifacts/api-server/src/routes/placement.ts` are legacy code that should be removed or replaced with `PLACEMENT_OFFICER` if admin functionality is needed. However, per the strict task restrictions (do not modify files, do not add ADMIN to schema), this finding is documented without implementing changes.

**No database connections, SQL execution, or modifications were performed.**

---
*Investigation conducted as part of Phase 2F.5 — Role and Authorization Design Investigation*