# ServiceNow-Workspace-Reservation-Management-Sprint1

A fully scoped ServiceNow application that enables employees to discover and reserve physical workspaces through the Service Catalog, and allows agents to manage the complete reservation lifecycle — from pending check-in through check-out and automated maintenance routing.

**Product:** ServiceNow Service Catalog + Custom Scoped Application  
**Release:** ServiceNow Zurich  
**Stories Completed:** 1 – 14

---

## 📝 Project Overview

This sprint builds the **Workspace Reservation Management (WRM)** application from the ground up. Employees request workspaces via a self-service catalog item. Agents process reservations using a purpose-built backend with role-restricted navigation and lifecycle buttons. When a space needs maintenance after a visit, a single button click auto-creates and routes a maintenance ticket to the correct team.

---

## 🏛️ System Architecture

The solution follows **ServiceNow Best Practices** for scoped application development:

- **Scoped Application:** All configuration lives inside scope `x_#####_wrm` — isolated from the rest of the instance.
- **Task Extension:** The Reservation Tracker extends the native `task` table for inherited fields (State, Work notes, Activity stream, Assignment group).
- **Update Set Per Story:** Every story is packaged in its own named update set for clean, reviewable migration.
- **Role-Based Access:** Three custom roles (`wrm_user`, `wrm_admin`, `wrm_agent`) control who sees what and who can do what.
- **Reference Integrity:** Workspace Options, Reservation Tracker, and Workspace Maintenance are linked via reference fields and surfaced through related lists.

---

## 📂 File Inventory

| File | Description |
| :--- | :--- |
| `[Technical_Manual_WRM_Sprint1](./Technical_Manual_WRM_Sprint1.txt)Technical_Manual_WRM_Sprint1.txt` | Click-by-click build guide covering all 14 stories, all navigation paths, field values, scripts, and validation steps |
| `WRM-Sprint1-Implementation-Guide.docx` | Exhaustive step-by-step guide with formatted navigation boxes, field tables, production-ready scripts with inline comments, and UAT test scripts |
| `WRM-Sprint1-Demo-Kit.docx` | 5-minute demo script (Say → Click → Confirm format), interview talking points for all 5 standard questions, and pre-recording checklist |
| `WRM-Sprint-1-Technical-Specifications.docx.pdf` | Original sprint specifications document authored by Kalisha Moore, AdvanceNow™ LLC |

---

## 🗂️ Tables & Data Model

| Table Label | Internal Name | Prefix | Extends | Access Role |
| :--- | :--- | :--- | :--- | :--- |
| Workspace Options | `x_#####_wrm_workspace_options` | WRO | — | wrm_admin |
| Reservation Tracker | `x_#####_wrm_reservation_tracker` | WRT | task | wrm_agent |
| Workspace Maintenance | `x_#####_wrm_workspace_maintenance` | WRM | — | auto-populated |

---

## 🔐 Roles

| Role | Purpose |
| :--- | :--- |
| `wrm_user` | Regular employees who submit reservation requests via the Service Catalog |
| `wrm_admin` | Administrators who manage workspace inventory (Workspace Options records) |
| `wrm_agent` | Agents who process reservations and manage the full lifecycle |

---

## 💡 Key Features

**Dynamic Form Behavior (UI Policies)**
- Core fields (`Request number`, `Reserved for`, `Workspace`, `Location`) are always read-only — set at creation, never manually edited.
- Date and purpose fields auto-hide when a reservation is Cancelled or No-show.
- The `Maintenance issue` field surfaces in the Activity section only after a successful check-out.

**Lifecycle Buttons (UI Actions)**
- Uses `current.update()` with GlideRecord to transition statuses server-side on button click.
- Buttons appear only when the correct role AND status conditions are met — preventing out-of-order actions.
- The Needs Maintenance button validates a comment is present before creating any record.

**Automated Maintenance Routing**
- On click, the script creates a linked Workspace Maintenance record, copies field values from the source reservation, and assigns it to the Workspace Maintenance Team group via a dynamic GlideRecord lookup.

**Catalog Item Safety**
- The `Reserved for` variable auto-populates with `javascript:gs.getUserID()` and is read-only — users cannot book on behalf of others.
- The `Select workspace` reference is filtered by `status=available` — unavailable or decommissioned spaces never appear.

---

## 🗺️ Navigation Modules

| Module | Link Type | Filter | Role |
| :--- | :--- | :--- | :--- |
| Workspace Options *(separator)* | Separator | — | wrm_admin |
| → Create New | New Record | — | wrm_admin |
| → All | List of Records | — | wrm_admin |
| Reservations *(separator)* | Separator | — | wrm_agent |
| → All | List of Records | — | wrm_agent |
| → Open | List of Records | State = Open | wrm_agent |
| → Closed | List of Records | State = Closed | wrm_agent |
| → My reservations | List of Records | Assigned to = `javascript:gs.getUserID()` | wrm_agent |
| Workspace Maintenance *(separator)* | Separator | — | wrm_agent |
| → All | List of Records | — | wrm_agent |
| → Open | List of Records | Ticket status = Open | wrm_agent |
| → Closed | List of Records | Ticket status = Closed | wrm_agent |

---

## 🛠️ The Logic

### Check-In Button
Triggered when `Reservation status = Pending check-in` and user has `wrm_user` role.

```javascript
current.reservation_status = 'checked_in';
current.work_notes = 'Check-in recorded by ' + gs.getUserDisplayName() + '.';
current.update();
```

### Check-Out Button
Triggered when `Reservation status = Checked-in` and user has `wrm_user` role.

```javascript
current.reservation_status = 'checked_out';
current.state = 3; // Closed Complete
current.work_notes = 'Check-out recorded by ' + gs.getUserDisplayName() + '.';
current.update();
```

### No-Show Button
Triggered when user has `wrm_agent` role, status is `Pending check-in`, and start time is in the past.

```javascript
current.reservation_status = 'no_show';
current.state = 7; // Closed Skipped
current.work_notes = 'Marked as no-show by ' + gs.getUserDisplayName() + '.';
current.update();
```

### Needs Maintenance Button
Triggered when user has `wrm_agent` role, status is `Checked-out`, and State is `Closed Complete`.

```javascript
if (current.close_notes.nil()) {
    gs.addErrorMessage('Please fill in the Maintenance issue field before flagging for maintenance.');
    return;
}
var maint = new GlideRecord('x_#####_wrm_workspace_maintenance');
maint.initialize();
maint.reservation       = current.sys_id;
maint.workspace         = current.workspace;
maint.workspace_status  = 'in_maintenance';
maint.ticket_status     = 'open';
maint.date_reported     = new GlideDate().getDisplayValue();
maint.issue_description = current.close_notes.toString();
var grp = new GlideRecord('sys_user_group');
grp.addQuery('name', 'Workspace Maintenance Team');
grp.query();
if (grp.next()) { maint.assignment_group = grp.sys_id; }
maint.insert();
gs.addInfoMessage('Workspace Maintenance ticket created successfully.');
```

### Claim Button
Deployed on both **Reservation Tracker** and **Workspace Maintenance**. Visible when `Assigned to` is empty and user has `wrm_agent` role.

```javascript
current.assigned_to = gs.getUserID();
current.work_notes  = 'Record claimed by ' + gs.getUserDisplayName() +
                      ' on ' + new GlideDateTime().getDisplayValue() + '.';
current.update();
```

---

## 🔄 Reservation Lifecycle

```
[User submits Catalog Item]
         |
         v
  RITM Created (sc_req_item)
         |
         v
  Reservation Tracker record created → Status: Pending check-in
         |
         |── [Check-In clicked]  ──→ Status: Checked-in
         |                                    |
         |                         [Check-Out clicked]
         |                                    |
         |                            Status: Checked-out
         |                            State: Closed Complete
         |                                    |
         |                         [Needs Maintenance clicked]
         |                                    |
         |                         Workspace Maintenance record created
         |                         Assigned to: Workspace Maintenance Team
         |
         |── [No-Show clicked]  ──→ Status: No-show
                                    State: Closed Skipped
```

---

## 🚀 Deployment Instructions

Each story is packaged in its own named update set: `WRM STRY#### [description]`

1. **Source Instance:** Open each update set → set State to **Complete** → **Export to XML**
2. **Target Instance:** Navigate to [System Update Sets] → [Retrieved Update Sets] → **Import XML**
3. **Preview** the update set and resolve any conflicts
4. **Commit** — repeat for each story in order (0003 through 0014)

> **Migration order matters.** Import story update sets sequentially. Reservation Tracker (Story 7) references Workspace Options (Story 3) — importing out of order will cause reference errors.

---

## ✅ Update Set Index

| Update Set Name | Story | Contents |
| :--- | :--- | :--- |
| WRM STRY0003 Create Options Table | Story 3 | Workspace Options table |
| WRM STRY0004 Workspace Options Fields | Story 4 | 7 custom fields + form layout |
| WRM STRY0005 App Menu and Modules | Story 5 | App menu + Workspace Options modules |
| WRM STRY0006 Load Workspace Data | Story 6 | Transform map + imported records |
| WRM STRY0007 Reservation Tracker Table | Story 7 | Reservation Tracker table + fields + form |
| WRM STRY0008 Reservation Tracker Modules | Story 8 | 5 reservation modules |
| WRM STRY0009 Workspace Maintenance Table | Story 9 | Workspace Maintenance table + fields |
| WRM STRY0010 Workspace Maintenance Modules | Story 10 | 4 maintenance modules + team group |
| WRM STRY0011 Related Lists | Story 11 | Related lists on both forms |
| WRM STRY0012 Form UI Policies | Story 12 | 3 UI policies |
| WRM STRY0013 UI Actions | Story 13 | 5 buttons (Check-In, Check-Out, No-Show, Needs Maintenance, Claim) |
| WRM STRY0014 Catalog Item | Story 14 | Catalog category + item + 7 variables |

---

## 🔭 What's Next — Sprint 2

- **Flow Designer automation** to auto-create a Reservation Tracker record when a RITM is submitted — removing the current manual agent step.
- **Client-side date validation** on the catalog item to prevent end date before start date at submission time.
- **Email notifications** triggered on status transitions (Check-In, Check-Out, No-Show).
- **Business Rule** to sync `Reservation status` and `State` fields automatically on every save.

---

*Built by Senyo | AdvanceNow™ LLC | ServiceNow Zurich Release | Sprint 1*
