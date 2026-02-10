# Part 3 – Incident Response: Unauthorized Data Access

## Incident Scenario

A support agent reported that they were able to view customer records belonging to a different company by modifying a URL parameter in the web dashboard (for example, changing `/customers/view?company_id=1234` to `/customers/view?company_id=1235`). This confirms a Broken Object Level Authorization (BOLA / IDOR) vulnerability that breaks tenant isolation.

---

## 1. Immediate Actions (First 1 Hour)

Once the issue is reported, the priority is to confirm the problem and prevent any further data exposure.

1. **Verification and Reproduction**  
   The security team should immediately attempt to reproduce the issue in a staging or test environment to confirm the vulnerability exists and understand how easily it can be exploited.

2. **Triage and Severity Classification**  
   This incident should be classified as *Critical* because it allows cross-company access in a multi-tenant system and involves sensitive customer data.

3. **Containment Measures**  
   If available, a temporary Web Application Firewall (WAF) rule should be applied to block or rate-limit requests to the affected endpoint where the `company_id` does not match the authenticated user’s company.

4. **Feature Suspension**  
   If an immediate fix is not possible, the affected “View Customer” functionality should be temporarily disabled or placed behind a maintenance page to stop further exposure.

5. **Stakeholder Notification**  
   The CTO and Legal/Compliance teams should be informed promptly, as the incident involves potential customer data exposure and may have regulatory implications.

---

## 2. Investigation Checklist

The following checks are required to understand the scope and impact of the vulnerability.

### How Widespread Is the Vulnerability?
- Review all API endpoints that use object identifiers such as `company_id` or `customer_id`.
- Test whether similar authorization issues exist in other features (appointments, email integration, file access).
- Verify whether the same issue is present in both the web dashboard and the mobile application.

### What Data Was Potentially Exposed?
- Review application and database logs to identify cases where the requested `company_id` did not match the company linked to the authenticated session.
- Identify which data fields were accessible, such as customer names, contact details, payment history, or notes.
- Estimate how many companies and customer records may have been affected.

### Was It Exploited Before This Report?
- Analyze historical logs for suspicious patterns such as sequential changes to `company_id` values.
- Look for repeated access attempts from the same IP address or account over a short period of time.
- Check whether any unusually large data access or export activity occurred prior to the report.

---

## 3. Root Cause Analysis

The following technical causes are considered likely:

1. **Missing Ownership Checks in Database Queries**  
   The database query may retrieve records using a condition such as `WHERE id = $1` without also verifying `company_id`, allowing access to records belonging to other tenants.

2. **Trusting Client-Side Controls**  
   The application may rely on frontend logic to restrict what a user can view, instead of enforcing authorization checks on the backend.

3. **Lack of Centralized Authorization Logic**  
   The backend may not have a centralized authorization layer that consistently verifies tenant ownership before requests are processed.

### Most Likely Cause

The most likely cause is missing ownership checks in database queries. In fast-growing systems like ClientHub, which is relatively young, developers may focus on retrieving records by primary ID and unintentionally omit the additional tenant validation needed for multi-tenant security.

---

## 4. Fix Validation

After a developer confirms the issue has been fixed, the following tests should be performed to ensure the vulnerability is fully resolved:

1. **Negative Authorization Testing**  
   Log in as a user from one company and attempt to access records belonging to another company. The system must consistently return a `403 Forbidden` response.

2. **Parameter Manipulation Testing**  
   Modify the `company_id` parameter with invalid, unexpected, or edge-case values to ensure the authorization logic cannot be bypassed.

3. **Cross-Role Validation**  
   Test the fix across all user roles (Sales Rep, Support Agent, Manager, Admin) to confirm that elevated privileges do not bypass tenant isolation controls.
