# Exploiting Server-Side Parameter Pollution in a Query String

## 1. Executive Summary

A server-side parameter pollution (SSPP) vulnerability was identified in the password reset functionality of a deliberately vulnerable web application hosted on PortSwigger's Web Security Academy.

The application failed to adequately handle user-supplied input when constructing a server-side API request. By manipulating query parameters, analysing changes in error responses and reviewing client-side JavaScript, it was possible to retrieve the administrator's password reset token.

The vulnerability ultimately resulted in administrative account takeover.

## 2. Vulnerability Overview

| Attribute | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | API Testing |
| Vulnerability | Server-Side Parameter Pollution (SSPP) |
| Affected endpoint | `/forgot-password` |
| Testing approach | Black-box penetration testing |
| Assessed severity | High |
| Impact | Administrative account takeover |
| Tools | Burp Suite, browser developer tools |

## 3. Technical Background

Server-side parameter pollution occurs when an application incorporates user-controlled input into a server-side request without adequately encoding or validating it.

This may allow an attacker to manipulate the structure of an internal API request by introducing additional parameters, overriding existing parameters or truncating portions of the query string.

Unlike conventional client-side parameter manipulation, SSPP targets requests constructed by the application's backend, potentially exposing functionality that is not intended to be directly accessible to external users.

## 4. Testing Methodology

### 4.1. Attack Surface Identification

The initial investigation focused on the application's password reset functionality.

Authentication-related endpoints represent a particularly sensitive attack surface because they frequently interact with internal services responsible for managing credentials, identity verification and password reset tokens.

The password reset request was intercepted using Burp Suite and forwarded to Repeater for further investigation.

### 4.2. Parameter Manipulation and Error Analysis

Testing was performed using URL-encoded query delimiters to determine whether user-controlled input could influence the structure of the internal API request.

| Character | URL encoding | Testing purpose |
|---|---|---|
| `&` | `%26` | Introduce additional query parameters |
| `#` | `%23` | Test query string truncation |

Particular attention was paid to changes in HTTP responses and application error messages.

Rather than relying exclusively on successful responses, error messages were treated as a source of information about the underlying API's expected parameters and request structure.

Through iterative testing, the presence of an internal parameter named `field` was identified.

This suggested that the backend API supported retrieving specific fields associated with a user account.

### 4.3. Client-Side JavaScript Analysis

Further reconnaissance was conducted by examining JavaScript resources discovered during application mapping.

The `forgotPassword.js` file contained logic associated with the password reset workflow.

Two important pieces of information were identified:

- The application used a password reset token identified by `reset_token`.
- The JavaScript revealed how the password reset URL was constructed and how the token was passed into the application.

**Evidence: Password reset logic identified in client-side JavaScript.**

![Password reset JavaScript analysis](images/forgot-password-js.jpeg)

This discovery provided additional context about the relationship between the frontend password reset functionality and the internal API.

It also demonstrated the importance of reviewing client-side source code when investigating undocumented backend functionality.

### 4.4. Vulnerability Exploitation

Information gathered during parameter manipulation and JavaScript analysis was combined to construct a modified password reset request.

The modified request demonstrated that the internal API's field selection could be influenced through user-controlled input.

The application subsequently returned the administrator's password reset token in a JSON response.

**Evidence: Unauthorised disclosure of a password reset token.**

![Password reset token disclosure](images/reset-token-disclosure.png)

This confirmed that the vulnerability extended beyond parameter manipulation and enabled the disclosure of sensitive authentication material.

### 4.5. Impact Validation

The disclosed reset token was used within the application's password reset workflow.

Successful exploitation resulted in:

- Resetting the administrator's password.
- Authenticating as the administrator.
- Accessing administrative functionality.
- Deleting the designated `carlos` user to complete the lab objective.

The successful completion of these actions demonstrated a complete administrative account takeover.

## 5. Root Cause Analysis

Based on the observed application behaviour, the likely root cause was insufficient encoding and validation of user-controlled input during server-side API request construction.

The application appeared to allow externally supplied input to influence internal query parameters.

Several weaknesses contributed to the overall exploitation chain:

- Insufficient separation between user input and internal query structure.
- Inadequate restrictions on sensitive API fields.
- Verbose error responses exposing internal API behaviour.
- Insufficient protection against unauthorised password reset token disclosure.

The backend implementation was not directly available for inspection. Therefore, the precise implementation-level root cause was inferred from observed behaviour.

## 6. Security Impact

In a production environment, a similar vulnerability could have significant consequences.

| Impact | Potential consequence |
|---|---|
| Credential disclosure | Exposure of sensitive authentication tokens |
| Account takeover | Unauthorised access to user accounts |
| Privilege escalation | Acquisition of administrative privileges |
| Data integrity compromise | Unauthorised modification or deletion of records |
| Confidentiality breach | Potential access to restricted organisational data |

The severity of this vulnerability is assessed as High due to the demonstrated ability to compromise an administrative account without prior administrative privileges.

## 7. Remediation Recommendations

### 7.1. Secure API Request Construction

Avoid constructing internal API URLs through direct string concatenation involving untrusted user input.

Use structured URL-building mechanisms that correctly encode individual parameter values and preserve the intended query structure.

### 7.2. Server-Side Input Validation

Validate user-controlled parameters against their expected format and reject unexpected or ambiguous input.

Input validation should be implemented server-side rather than relying on client-side controls.

### 7.3. Restrict Sensitive API Fields

Implement strict allowlisting and field-level authorisation for internal API responses.

Sensitive authentication material, including password reset tokens, should not be retrievable through general-purpose user information endpoints.

### 7.4. Secure Password Reset Token Handling

Password reset tokens should be:

- Cryptographically secure and unpredictable.
- Short-lived.
- Single-use.
- Delivered exclusively through an authorised recovery channel.
- Excluded from unauthorised API responses.

### 7.5. Improve Error Handling

Return generic error messages to external users while retaining detailed diagnostic information within protected application logs.

This reduces the exposure of internal API structures and implementation details.
