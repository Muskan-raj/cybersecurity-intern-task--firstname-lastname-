# Part 2 – Deep Dive Security Analysis

## Selected Risk: Broken Object Level Authorization (BOLA)

Broken Object Level Authorization (BOLA), also known as Insecure Direct Object Reference (IDOR), is one of the most critical risks for ClientHub. As a multi-tenant CRM platform, ClientHub must strictly isolate data belonging to different business clients. A failure in object-level authorization directly breaks this isolation and allows users to access data they are not permitted to see.

This risk is particularly severe because it can be exploited by any authenticated user and does not require advanced technical skills. The reported incident, where a support agent accessed another company’s records by modifying a URL parameter, confirms that this vulnerability is realistic and already exploitable.

---

## Technical Explanation – How the Attack Works

This attack occurs when the backend API verifies that a user is authenticated (logged in) but fails to verify whether the user is authorized to access a specific resource.

1. An attacker logs in as a legitimate user (for example, a Sales Representative) belonging to Company A.
2. The web dashboard sends a request to the backend API to retrieve customer data using a parameter such as `company_id=1234`.
3. The attacker observes that the `company_id` value is a numeric identifier and appears to be sequential.
4. The attacker manually modifies the request by changing the parameter to `company_id=1235`, either directly in the URL or using browser developer tools.
5. The backend API retrieves data for Company B (ID 1235) from the PostgreSQL database.
6. Because the API does not verify that the authenticated user belongs to Company B, the system returns sensitive customer data to the attacker.

As a result, the attacker can access customer names, contact details, payment history, and appointment notes belonging to other companies.

---

## Real-World Example

In 2019, First American Financial Corporation suffered a major data breach caused by a Broken Object Level Authorization vulnerability. The company’s website allowed unauthorized access to sensitive records by simply modifying numeric values in a URL. This flaw exposed approximately 885 million records, including bank account numbers and social security numbers.

Source: Krebs on Security – *First American Financial Corp. Leaked Hundreds of Millions of Records*

---

## Defense Strategy

### Control 1: Server-Side Object-Level Authorization

**What to implement:**  
Ensure that the backend API validates that every requested resource (such as company_id or customer_id) belongs to the authenticated user’s tenant before returning data.

**Why it works:**  
Even if an attacker modifies request parameters, the server will block access to resources outside the user’s authorized scope.

**How to verify it works:**  
Attempt to access data from another company by changing identifiers and confirm that the API consistently returns a `403 Forbidden` response.

**Trade-off:**  
Requires additional development effort and careful implementation across all API endpoints.

---

### Control 2: Centralized Authorization Middleware

**What to implement:**  
Introduce a centralized authorization layer using role-based or attribute-based access control instead of implementing authorization checks individually in each endpoint.

**Why it works:**  
Centralization reduces the risk of inconsistent checks and prevents developers from accidentally omitting authorization logic.

**How to verify it works:**  
Review authorization policies and perform automated tests covering all roles and resource combinations.

**Trade-off:**  
Initial setup complexity and potential learning curve for development teams.

---

### Control 3: Security Logging and Monitoring

**What to implement:**  
Log authorization failures and detect patterns such as repeated ID manipulation or abnormal access attempts.

**Why it works:**  
Even if a vulnerability exists, monitoring allows early detection and response before large-scale data exposure occurs.

**How to verify it works:**  
Simulate unauthorized access attempts and confirm that logs and alerts are generated correctly.

**Trade-off:**  
Increased logging and monitoring costs, and potential alert fatigue if not tuned properly.
