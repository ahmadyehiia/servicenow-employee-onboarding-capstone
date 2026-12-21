# Employee Onboarding & Software License Tracking

A beginner ServiceNow portfolio project built in a Personal
Developer Instance using Global scope.

## Overview

This project demonstrates custom onboarding records, role-based
access, form automation, software-license seat tracking, knowledge
articles, catalog fulfillment, CSV imports, and reporting.

## Architecture

The project contains two related demonstrations:

### Custom onboarding application
- Onboarding Request [u_onboarding_request] extends Task.
- References users, departments, computers, and software licenses.
- Software License Pool [u_software_license_pool] stores seat counts.
- Business Rules reserve and return seats when license selections change.

### Catalog fulfillment
- Employee Onboarding Request catalog item.
- Shared variables: Requested For, Start Date, Manager.
- Flow requests approval from the selected manager.
- Approved requests create an IT Provisioning catalog task.
- The flow waits for task closure and updates the Requested Item.

The catalog workflow is separate from the custom onboarding table.
It does not automatically create an ONB record or allocate a license.

## Security

Roles:
- u_onboarding_user
- u_onboarding_agent
- u_onboarding_admin, containing the user and agent roles

Groups:
- HR Onboarding Team: onboarding admin
- IT Provisioning Team: onboarding agent

Employees have restricted onboarding visibility.
Agents fulfill requests but cannot change Background Check Status.
Onboarding admins manage background-check status and license records.

License-pool records are readable by onboarding users and agents.
Direct create, write, and delete access is restricted to onboarding
admins, subject to platform administrator override.

## Implemented Features

- Custom tables, references, choices, and Employee ID uniqueness.
- Table-specific Priority default.
- Remote-work Shipping Address UI Policy.
- New Hire client script populating and clearing Manager and Department.
- Manager Data Policy.
- Automatic assignment and short description.
- License reservation, reassignment, and release.
- Seat-count validation.
- Parent closure guard for active tasks linked through Parent.
- Standard Laptop Setup form template.
- New Hire Guide knowledge base and two articles.
- Knowledge access restricted through role-based User Criteria.
- Catalog approval and IT fulfillment flow.
- CSV staging table and Transform Map with Employee ID coalesce.
- Open Onboardings by Department report.

## Testing Evidence

Screenshots are stored in screenshots/.

Reported tests include:
- Employee record visibility and editing restrictions.
- Agent and onboarding-admin field permissions.
- License allocation, release, and unchanged counts on unrelated saves.
- Seat-count validation and child-task closure protection.
- Catalog approval followed by IT task completion.

The catalog rejection branch is configured but was not tested.
Import results should be read alongside the saved Transform History
screenshots; unverified outcomes are not claimed as passed.

## Challenges and Solutions

- Replaced mistakenly relabeled system fields with real custom fields.
- Repaired damaged license-table dictionary configuration.
- Configured License Name as the reference display value.
- Fixed stale Manager and Department values when New Hire is cleared.
- Corrected import date parsing to match yyyy-MM-dd.

## Rebuild Notes


The exported configuration is available in
[Onboarding_Capstone_v1.xml](update-sets/Onboarding_Capstone_v1.xml).

This export has not been validated by installing it on a clean instance.
Supporting data and any uncaptured configuration require separate setup.

Update sets are not a full instance backup. Review their captured
contents rather than assuming every project artifact is included.

Recreate or separately migrate supporting records as needed:
- Fictional users and manager relationships.
- Groups, memberships, and role assignments.
- License-pool sample records.
- Knowledge content and any uncaptured knowledge configuration.
- Sample requests and supporting demonstration data.

The sample CSV is stored in import-data/.
Resolve its manager values against existing User IDs.

## Known Limitations

- Learning/PDI demonstration, not a production-ready application.
- License accounting is not concurrency-safe or atomic.
- Clear the assigned license and save before cancellation/deletion
  when a seat must be returned.
- Closure validation covers tasks directly linked through Parent.
- A legacy malformed license record requires review.
- A user-email query_range lookup warning was observed.
- Security evidence consists of selected UI/impersonation scenarios,
  not a comprehensive API authorization audit.

## Deferred Enhancements

- Link catalog fulfillment to custom ONB records.
- Approval-based license allocation.
- Order Guide and additional catalog items.
- Parallel HR/IT fulfillment.
- Custom email notifications.
- Expanded import validation and dashboards.
