# 05\. Figma brief v1.1

_Реальний результат запиту И.6 (G5) у чаті ChatGPT, доопрацьований до редакції v1.1. Уточнено вимоги до створення базового інтерактивного прототипу відповідно до методичних рекомендацій. Первинний текст запиту та результат його виконання збережено в додатку И. Статус документа — PARTIAL, Q-01 залишається заблокованим._

**Document status:** PARTIAL — implementation brief for low-fidelity design and basic clickable prototype.  
**Source basis:** SRS, documented UX Decision Log UXD-01–UXD-20, revised Screen Map, Screen Contracts, and Traceability review.  
**Purpose:** Implement the documented screens and states in Figma. This brief is not a new UX design proposal.

1\. Purpose and Scope

Create a grayscale, low-fidelity, desktop-oriented Figma design for Cat Adoption Tracker.

The deliverable is a single working Figma page containing:

1.  Canonical product screens listed in Section 3.
2.  Required UI states and examples.
3.  Reusable local components.
4.  A basic clickable prototype with manually configured Figma Prototype connections for the specified navigation paths.
5.  Source/decision annotations outside product frames.
6.  A prototype test record documenting the paths actually tested and their observed results.
7.  A manual F2 review and correction record documenting identified defects, applied changes, and repeated verification against the source requirements.

The design must reflect the documented UX decisions and source-defined behavior without introducing new requirements.

The current plan is PARTIAL. Unresolved requirements must remain visibly unresolved rather than being invented.

#### 2\. Design Constraints

##### _Visual and structural requirements_

1.  Grayscale low-fidelity UI only.
2.  Desktop-oriented layouts.
3.  Editable, Figma-native layers; no flattened screen images.
4.  Reusable local components with consistent variants.
5.  Auto Layout for appropriate layouts, lists, forms, tables, and component internals.
6.  One working Figma page.
7.  Product frames contain only product UI.
8.  Source references, implementation notes, unresolved questions, and explanatory prototype annotations must be placed outside product frames. Actual prototype connections must be created using Figma Prototype interactions.
9.  Use neutral placeholders wherever source data or requirements are undefined.
10. Keep the design and clickable prototype understandable without implementing real data persistence or backend behavior. Prototype interactions may demonstrate navigation between prepared screens and states only.

##### _Explicit restrictions_

1.  Do not add page-icon placeholders.
2.  Do not add row-selection controls.
3.  Do not add bulk-action controls.
4.  Do not create full pages for every role × status combination.
5.  Do not create additional product screens to resolve unspecified lifecycle behavior.
6.  Do not invent fields, permissions, transitions, rejection reasons, or validation rules.
7.  Do not treat prototype interactions as implemented backend behavior.

##### _Role and status representation_

1.  Roles: Applicant, Volunteer, Administrator.
2.  Volunteer variants: V-U (unassigned), V-A (assigned to self), V-O (assigned to another volunteer).
3.  Statuses: SUBMITTED, INTERVIEW, APPROVED, ADOPTED, REJECTED, CANCELLED.
4.  Display statuses in Ukrainian, with their canonical codes available in annotations or supporting labels.
5.  Use documented UXD decisions, including their recorded approval status, for role-dependent navigation, controls, and explanatory disabled states.

#### 3\. Canonical Screens and States

Use these exact screen IDs. IDs must appear in Figma frame names.

|     |     |     |
| --- | --- | --- |
| **Screen ID** | **Screen** | **Required design coverage** |
| S-10 | Cat Catalog | Catalog list, filters, search, no-results state |
| S-11 | Cat Detail | Cat information, specific-cat application entry |
| S-12 | Application Form | Specific-cat and general application contexts |
| S-12-E | Application Submit Error | Submission failure, preserved form context where possible |
| S-13 | Applicant My Applications | Own applications list |
| S-14 | Applicant Application Detail | Detail, permitted contact editing, cancellation |
| S-14-E | Applicant Detail Error | Stale/unavailable/denied detail state |
| S-20 | Volunteer Worklist | Active and Completed tabs, filters, search |
| S-20-E | Worklist Empty / No Results | Empty list and filtered no-results examples |
| S-21 | Volunteer Application Detail | Shared detail layout with role/status-dependent controls |
| S-21-E | Volunteer Detail Error | Stale or denied access state |
| S-22 | Cat Management | Cat management list |
| S-23 | Cat Create/Edit Form | Cat creation and editing |
| S-30 | Volunteer Accounts | Volunteer accounts list |
| S-31 | Create Volunteer | Temporary volunteer creation form |
| S-31-E | Create Volunteer Error | Creation/validation error example |
| S-32 | Volunteer Detail | Account details, deactivation/reactivation controls |

##### _Required modal IDs_

|     |     |
| --- | --- |
| **Modal ID** | **Purpose** |
| M-14 | Applicant cancellation confirmation |
| M-21a | Application rejection confirmation |
| M-21c | ADOPTED consequences confirmation |
| M-22 | Cat UNAVAILABLE consequences |
| M-32 | Volunteer deactivation confirmation |

##### _Annotation IDs_

|     |     |
| --- | --- |
| **Annotation ID** | **Purpose** |
| A-01 | Authentication boundary |
| A-02 | Status transition matrix |
| A-03 | Role/status control legend |
| A-04 | Prototype/mock-data limitations |

Annotations must be outside product frames.

##### Frame strategy

Create representative canonical frames, not exhaustive role/status combinations.

Use component variants, annotations, and limited supporting examples to communicate state differences. A shared S-21 layout is preferred over duplicate pages for every status and volunteer assignment combination.

#### 4\. Required Labels and Data

##### 4.1 S-10 — Cat Catalog

_Required information:_

1.  Cat identity/name.
2.  Cat image or neutral image placeholder.
3.  Sex.
4.  Age using approved age representation.
5.  Availability status.
6.  Catalog search and filter controls.
7.  Specific-cat application entry.

_Age display:_

1.  Exact: 2 роки
2.  Approximate: ≈ 3 роки
3.  Unknown: Вік невідомий

_Age filter examples:_

1.  All
2.  Up to 1 year
3.  1–7 years
4.  Over 7 years
5.  Unknown

Use neutral placeholders for unavailable descriptions or values.

##### 4.2 S-11 — Cat Detail

1.  Show available cat information and availability.
2.  Provide the specific-cat application entry point.
3.  Do not add unsupported health, personality, or adoption eligibility fields.

##### 4.3 S-12 — Application Form

_The form must contain only fields defined by FR-37:_

1.  Full name.
2.  Phone.
3.  Email.
4.  Residential address.
5.  Care experience.
6.  Other pets.
7.  Other-pets details, where applicable.
8.  Optional comment.

_UXD-14:_

1.  Prefill contact values from the applicant profile.
2.  Show the approved hint: Data saved to profile and copied to application.

_Do not add:_

1.  Priority.
2.  Volunteer assignment.
3.  Internal comments.
4.  Status.
5.  Cat selection as an additional form field.
6.  Additional questionnaire fields.

Specific-cat context is inherited from the cat detail entry. General application context must not introduce a new field.

##### 4.4 S-13 / S-14 — Applicant Applications

1.  Show the applicant’s own applications.

Application detail must support:

1.  Application status.
2.  Permitted contact editing.
3.  Applicant cancellation when permitted.
4.  Status history visible to the applicant.

Applicant history contains only status and time. Volunteer names and internal comments must not be exposed.

##### 4.5 S-20 — Volunteer Worklist

_Tabs:_

- Active
- Completed
- Filters:
- Status, limited to statuses in the current tab.
- Priority: NORMAL / HIGH.
- Assignment: All / Mine / Unassigned / Assigned to others.
- Search:
- Application ID.
- Exact or partial matching according to FR-113.
- Use neutral sample IDs where actual ID format is unresolved.

##### 4.6 S-21 — Volunteer Application Detail

Required information:

1.  Application ID.
2.  Applicant information permitted for volunteer access.
3.  Application status.
4.  Priority.
5.  Assignment.
6.  Cat association, if present.
7.  Internal comments according to permissions.
8.  Role-appropriate history.

Use shared layout and conditional controls rather than separate full screens for every combination.

##### 4.7 S-22 / S-23 — Cat Management

_Cat form:_

- Required name.
- Sex.
- Age mode: Exact / Approximate / Unknown.
- Numeric age value for Exact/Approximate.
- Intake date.
- Availability.
- Other supported optional fields.
- New cats default to AVAILABLE.

UNAVAILABLE and ADOPTED consequences must follow M-22 and M-21c.

##### 4.8 S-30 / S-31 / S-32 — Volunteer Accounts

_S-31 fields:_

- Name.
- Login.
- Initial password.

S-32 must represent:

1.  Account details.
2.  Deactivation.
3.  Reactivation, where supported by the agreed decision.
4.  Deactivation consequences.

Deactivation unassigns active applications; historical volunteer association is retained.

#### 5\. Controls and Permissions

##### 5.1 Applicant

Applicant controls must be restricted to the applicant’s own applications.

|     |     |
| --- | --- |
| **Control** | **Condition** |
| Submit application | Valid form, no active application, cat available when specific-cat |
| Edit contacts | SUBMITTED or INTERVIEW |
| Cancel | SUBMITTED or INTERVIEW |
| View history | Own application; status/time only |
| View comments | Never |

If an active application exists, S-12 submit must be disabled with explanation and a link to the existing application.

If submission fails because the cat is no longer available, show the error state.

##### 5.2 Volunteers

|     |     |     |     |
| --- | --- | --- | --- |
| **Control** | **V-U** | **V-A** | **V-O** |
| Take unassigned application | Conditional | —   | —   |
| Main status transition | Conditional | Conditional | Disabled |
| Reject | Conditional | Conditional | Disabled |
| Change priority | Conditional | Conditional | Disabled |
| Assign cat | Conditional | Conditional | Disabled |
| Add comment | —   | Conditional | Disabled |
| View comments | Read-only | Read-only | Read-only |
| View history | Permitted | Permitted | Permitted |

Conditional controls must follow assignment and status permissions in the SRS.

V-O is strictly read-only: cannot change status, priority, assignment, cat association, or comments.

Unauthorized actions must be disabled with explanatory text per UXD-05.

Closed applications must display:

Заявку завершено — операції недоступні

Do not show controls that allow changes to closed applications.

##### 5.3 Administrator

Administrator screens are limited to agreed cat and volunteer account management.

Do not add application processing permissions or additional administrative tools unless supported by the source requirements.

#### 6\. Status Transitions

Use the source-defined transition matrix:

|     |     |
| --- | --- |
| **Current status** | **Allowed next status** |
| SUBMITTED | INTERVIEW, REJECTED, CANCELLED |
| INTERVIEW | APPROVED, REJECTED, CANCELLED |
| APPROVED | ADOPTED, REJECTED |
| ADOPTED | None |
| REJECTED | None |
| CANCELLED | None |

##### _Main transition control_

- One main transition button per active status.
- Label: Перевести в «».
- Only the permitted next status is offered.
- Reject is a separate action.
- CANCELLED is applicant-only and must never be offered as a volunteer main transition.
- Successful transition remains on S-21.
- Do not create arbitrary status selectors.

##### _Cat assignment_

- General application may receive a cat before APPROVED.
- Cat must be AVAILABLE.
- Cat assignment after approval or after an existing assignment is prohibited.
- V-O cannot assign cats.
- The temporary right-side assignment pattern follows UXD-07.

##### _UNAVAILABLE_

- Only active applications associated with the affected cat are auto-rejected.
- General applications (cat_id = NULL) are unaffected.
- Completed applications are unaffected.
- Re-availability does not restore rejected applications.

##### _ADOPTED_

- Main application becomes ADOPTED.
- Cat becomes UNAVAILABLE.
- Other active applications associated with the same cat are rejected.
- Main ADOPTED application is excluded from the rejection set.
- Changes must be transactionally consistent.

##### Q-01 — Blocked lifecycle edge

A general application may reach APPROVED without a cat. Cat assignment after APPROVED is prohibited, and the ADOPTED path is undefined.

Mark this edge:

BLOCKED — Q-01 — SOURCE DOES NOT DEFINE RESOLUTION

Do not invent a workaround, extra screen, assignment path, or transition.

#### 7\. Active / Finished Predicate

Use the exact status grouping from FR-109–110.

_Active:_

- SUBMITTED
- INTERVIEW
- APPROVED

_Finished:_

- REJECTED
- ADOPTED
- CANCELLED

The Active and Completed worklist tabs must use this predicate.

Completed applications are read-only.

Do not treat assigned/unassigned as a status or as a replacement for Active/Finished classification.

#### 8\. Required Empty and Error Examples

Use representative states, not every possible combination.

|     |     |     |
| --- | --- | --- |
| **ID** | **Example** | **Required behavior** |
| S-10 | No cats match filters | Empty/no-results message |
| S-13 | Applicant has no applications | Empty list |
| S-20-E | No active applications | Empty worklist |
| S-20-E | Filters/search return no matches | No-results message |
| S-12-E | Submission rejected | Error message; preserve context where possible |
| S-14-E | Stale or unavailable application | Error/refresh-oriented state; no mutation |
| S-21-E | Stale or denied detail | Error state; no mutation |
| S-31-E | Volunteer creation fails | Error state |
| S-23 | Invalid cat form | Validation example using source-defined required fields |
| M-22 | Cat UNAVAILABLE | Consequences list for affected applications |
| M-21c | ADOPTED | Adoption consequences |
| M-14 | Applicant cancellation | Confirmation |
| M-21a | Volunteer rejection | Confirmation; reason details unresolved |
| M-32 | Volunteer deactivation | Confirmation and consequences |

Do not invent exact backend error codes, rejection reason options, cancellation reason inputs, or unsupported validation messages.

Use neutral placeholder text where exact copy or data is not defined.

#### 9\. Navigation Intent

##### _Applicant_

- S-10 → S-11 → S-12 for specific-cat application.
- S-10 → S-12 for general application.
- S-13 → S-14 for own application detail.
- S-14 → permitted contact edit or cancellation.
- S-12 → S-12-E on submission error.

##### _Volunteer_

- S-20 → S-21 for application detail.
- S-21 → S-20 after successful transition where the approved list-state behavior requires it; otherwise preserve the agreed S-21 behavior.
- S-21 main transition stays on S-21.
- S-21 → M-21a for rejection.
- S-21 → M-21c for ADOPTED consequences.
- S-21 → M-22 when cat availability changes require consequence review.

##### _Administrator_

S-22 → S-23 for cat creation/edit.

S-30 → S-31 for volunteer creation.

S-30 → S-32 for volunteer detail.

##### _Navigation constraints_

Role-based top navigation.

Do not add authentication screens; authentication is a boundary annotation A-01.

Back navigation from S-11 and S-21 must preserve the previous list state (filters, active tab, and search query) according to UXD-19.

Do not invent a navigation resolution for Q-01.

Create actual clickable prototype connections using Figma Prototype interactions for the specified navigation paths and supported modal interactions.

Use the appropriate interaction triggers and actions, such as On click and Navigate to, for navigation between prepared frames. Use Open overlay for modal windows where applicable, and provide a way to close or cancel the overlay according to the defined behavior.

Prototype connections must follow the source-defined navigation intent, screen contracts, role permissions, and status transition rules. Do not introduce new screens, transitions, or product behavior.

The prototype must demonstrate navigation between prepared screens and states only. It must not simulate real backend operations, data persistence, server-side authorization, or database updates.

Prototype annotations may explain unresolved behavior and limitations, but they do not replace actual prototype connections for specified navigation paths.

After creating the connections, test the prototype in Present mode and record the actual results, including successful transitions, failed transitions, and any paths that remain untested.

For status-related prototype demonstrations, use prepared frames representing the relevant interface states. Do not present navigation to a prepared state as an actual status update or successful backend operation. Record such interactions as visual demonstrations only.

#### 10\. Sample Data

Use fake data exclusively.

##### _Cats_

|     |     |     |     |     |
| --- | --- | --- | --- | --- |
| **ID** | **Name** | **Sex** | **Age** | **Availability** |
| CAT-001 | Мурчик | Male | Exact: 2 years | AVAILABLE |
| CAT-002 | Луна | Female | Approximate: ≈ 3 years | AVAILABLE |
| CAT-003 | Сірко | Male | Unknown | UNAVAILABLE |
| CAT-004 | Плюша | Female | Exact: 1 year | UNAVAILABLE |

##### _Applications_

|     |     |     |     |     |
| --- | --- | --- | --- | --- |
| **ID** | **Context** | **Status** | **Priority** | **Assignment** |
| APP-001 | CAT-001 | SUBMITTED | NORMAL | Unassigned |
| APP-002 | CAT-002 | INTERVIEW | HIGH | V-A |
| APP-003 | General | SUBMITTED | NORMAL | Unassigned |
| APP-004 | CAT-001 | APPROVED | NORMAL | V-A |
| APP-005 | CAT-003 | REJECTED | NORMAL | V-U |
| APP-006 | CAT-004 | ADOPTED | HIGH | V-A |
| APP-007 | General | CANCELLED | NORMAL | V-U |
| APP-008 | CAT-002 | INTERVIEW | NORMAL | V-O |
| APP-009 | CAT-004 | SUBMITTED | HIGH | Unassigned |
| APP-010 | General | APPROVED | NORMAL | V-A |

##### _Volunteers_

Volunteer A — V-U.

Volunteer B — V-A.

Volunteer C — V-O.

Use fake applicant names and contact information.

These are static design examples, not database fixtures or claims about production records.

#### 11\. Exclusions

Do not design or imply:

- Chat or messaging.
- Automatic notifications.
- Online payments.
- Veterinary integration.
- Automated adopter scoring.
- Bulk operations.
- Row-selection workflows.
- Application reassignment or unassignment workflow.
- Volunteer transfer workflow.
- Applicant access to internal comments.
- Applicant priority or volunteer assignment controls.
- Additional roles.
- Additional status values or transitions.
- New rejection/cancellation reason requirements.
- Authentication screens.
- HTTPS, backup, or infrastructure screens.
- Real data persistence, backend processing, server-side authorization, and database operations in the prototype.
- Q-01 lifecycle resolution.

Do not add unresolved fields to forms or tables.

#### 12\. Acceptance Checklist

##### _Figma structure_

- One working Figma page.
- All canonical screen IDs preserved.
- Required modal IDs preserved.
- Editable Figma-native layers.
- Reusable local components.
- Auto Layout used appropriately.
- Grayscale low-fidelity presentation.
- Product UI separated from annotations.
- No page-icon placeholders.
- No row-selection or bulk-action controls.
- No exhaustive role × status page duplication.

##### _Source fidelity_

- Application form contains only FR-37 fields.
- V-O is read-only for all mutation actions.
- CANCELLED is applicant-only.
- Status transitions follow FR-63 exactly.
- Active/Finished grouping follows FR-109–110.
- Cat auto-rejection targets only matching active cat-specific applications.
- General applications are unaffected by cat availability cascades.
- ADOPTED main application is not auto-rejected.
- Applicant history exposes status/time only.
- Applicant cannot access internal comments.
- Closed applications show the approved explanatory message.
- Unauthorized controls are disabled with explanations.
- Cat assignment follows the documented permissions and timing, including the temporary UXD-07 decision.

##### _Unresolved requirements_

- Q-01 is explicitly marked BLOCKED.
- No unresolved fields have been invented.
- Neutral placeholders are used for unspecified values.
- Rejection reason details remain unresolved.
- History details remain source-bounded.
- Mock data is identified as fake.
- Prototype annotations do not imply backend behavior.

##### _Verification_

Screen Map, Screen Contracts, and Traceability use consistent IDs.

Every displayed control has a source or documented UXD basis. Temporary UXD decisions must remain identifiable as temporary.

Every prototype connection maps to a defined navigation path or supported modal interaction. Explanatory annotations do not replace required prototype connections.

The basic clickable prototype is tested in Present mode. Actual tested paths, observed results, failed transitions, and untested paths are recorded in the prototype test record.

Empty/error examples are included where required.

Mockup verification is distinguished from implementation testing.

No test is marked PASS without actual execution.

The manual F2 review is documented in a review record containing identified defects, their severity or priority where applicable, applied corrections, and the results of repeated verification. Each correction is checked against the relevant source requirement or documented UXD decision.

**Deliverable:** A PARTIAL, source-aligned, editable grayscale Figma design with a basic clickable prototype for the specified navigation paths and supported modal interactions, accompanied by a prototype test record. It must not resolve Q-01 or any other unresolved product behavior through visual invention or unsupported prototype interactions.