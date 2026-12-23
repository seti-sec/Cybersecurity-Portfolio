Attribute-Based Access Control (ABAC) Policy Design

1. Introduction

Attribute-Based Access Control (ABAC) is an access control model that makes access decisions based on attributes associated with users, resources, actions, and environmental conditions.

Unlike RBAC, which primarily uses predefined roles, ABAC evaluates multiple attributes before granting access.

2. Key Components of ABAC

2.1 Subject Attributes

Attributes related to the user requesting access.

Examples:

* User ID
* Department
* Job title
* Security clearance
* Employment status

2.2 Resource Attributes

Attributes describing the requested resource.

Examples:

* Resource type
* Data sensitivity
* Resource owner
* Classification level

2.3 Action Attributes

The operation requested by the user.

Examples:

* Read
* Write
* Update
* Delete
* Approve

2.4 Environmental Attributes

Contextual information about the access request.

Examples:

* Time of access
* Network location
* Device security status
* Risk level

3. ABAC Policy Example

Policy: Access to Customer Financial Records

Access is granted only when:

* The user’s employment status is active.
* The user belongs to an authorized department.
* The device meets security requirements.
* The requested action is permitted.
* The access request satisfies organizational security policies.

4. Example Policy Scenarios

Scenario 1: Authorized Access

A financial auditor requests read-only access to customer transaction records.

Conditions:

* Employment status: Active
* Department: Finance
* Device status: Compliant
* Requested action: Read

Result: Access Granted.

Scenario 2: Unauthorized Access

A customer support employee attempts to access restricted financial reports.

Conditions:

* Employment status: Active
* Department: Customer Support
* Resource classification: Restricted
* Requested action: Read

Result: Access Denied.

5. ABAC vs RBAC

RBAC	ABAC
Based on user roles	Based on multiple attributes
Role-oriented	Context-aware
Easier to manage initially	More flexible policy evaluation
Suitable for structured permissions	Suitable for dynamic access decisions

## 5. ABAC vs RBAC

### RBAC (Role-Based Access Control)

- Access is based on predefined user roles.
- Permissions are assigned to roles.
- Easier to manage in structured environments.
- Suitable for organizations with clearly defined job responsibilities.

### ABAC (Attribute-Based Access Control)

- Access is based on multiple attributes.
- Evaluates user, resource, action, and environmental conditions.
- Supports dynamic access decisions.
- Suitable for complex fintech environments.

### Key Difference

RBAC focuses on WHO the user is based on their role.

ABAC evaluates WHO is requesting access, WHAT resource is requested, WHICH action is performed, and UNDER WHAT conditions.

6. Security Benefits

* Context-aware access decisions.
* Fine-grained access control.
* Improved data protection.
* Flexible authorization policies.
* Better support for Zero Trust architecture.

7. Security Recommendations

* Define clear attribute standards.
* Protect attribute sources from unauthorized modification.
* Review policies regularly.
* Log access decisions.
* Apply default-deny policies.
* Test policies before production deployment.

8. Conclusion

ABAC provides flexible and context-aware access control by evaluating multiple attributes before granting access.

In fintech environments, ABAC helps protect sensitive financial resources and enforce detailed authorization policies.
