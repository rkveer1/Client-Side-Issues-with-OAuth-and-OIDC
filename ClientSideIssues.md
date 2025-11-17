Client-Side Issues with OAuth and OIDC

These problems arise when unsafe flow usage or misconfiguration exposes OAuth or OpenID Connect tokens on the client side, enabling attackers to steal tokens and pose as users.


1. Token Leakage via Implicit Flow due to OAuth/OIDC Misconfiguration

This is a token exposure vulnerability in which client-side scripts, browser history, and third-party JavaScript can access access tokens that are returned in the URL fragment.

Step 1: Determine OAuth Flow Patterns

Make that the Implicit Flow is used during the login process.

Look at the tokens that are returned in the URL as:

https://app.example-app.com/auth/callback#access_token=XYZ


Verify whether the callback endpoint has any third-party scripts.

Verify whether JavaScript is handling the fragment token on the page.

Verify Token Exposure in Step Two

Access tokens can be found in:

History of the browser

Referer headers for external resources
JavaScript is reachable through window.location.hash

Front-end logs

Determine the token kept in sessionStorage or localStorage.

Step 3: Verify the Risk of Token Replay

Utilize the pilfered token to:

Access APIs for user accounts

Obtain email and profile information

Act out identity impersonation

If scopes permit, carry out privileged actions.

Step 4: Identify the Attack Chain

Through third-party inclusion, the attacker inserts malicious code.

#access_token is read from the URL by the script.

Token stolen to a server under the control of an attacker

Successful takeover of the session

Primary Cause:

OAuth Implicit Flow Utilization

Tokens returned in a portion of the URL

On the callback page, third-party scripts are permitted.

Inadequate secure OAuth best practices (PKCE absent)

Effect:

Complete takeover of the account

Exposure of identity and profile data

Replay of tokens across devices

Persistent stealing of sessions



2.Open Redirect: Abuse of Client-Side Redirection

 This is a client-controlled redirect vulnerability that allows attacker-controlled phishing flows by allowing user input to select the ultimate redirect location.


 Step 1: Determine the Vulnerable Redirect Endpoint

 Goal:

 https://www.example-travel.com/redirect?next=


 Verify that user-supplied URLs are trusted by redirect behavior

 Verify absolute URLs:

 Next: https://evil.com

 Verify Redirect Execution in Step Two

 Go to a maliciously constructed URL

 Verify that the browser is taken to the attacker's domain.

 Make sure there is no allowlisting or validation.

 Step 3: Verify the OAuth Token Theft Vector

 Use the endpoint in the OAuth authorization process.

 Redirect manipulation to an attacker-controlled callback

 Theft of tokens or authorization codes Root Cause:


 No redirect URL allowlist

 Accepts absolute external domains

 No validation or sanitization implemented

 Effect:

 Phishing using trusted domain

 Token theft during OAuth processes

 Email verification bypass

 Social engineering attacks



3.3. Mixed Content—Exposure to HTTPS Downgrade

 This flaw allows MITM attacks and manipulation when HTTPS pages load unsecured HTTP resources.

 Step 1: Locate Resources with Mixed Content

 The intended page

 https://secure.example-shop.com/checkout


 Verify that the page loads:

 HTTP pictures

 Analytics via HTTP

 JavaScript requirements for HTTP

 Step 2: Evaluate MITM Replaceability

 Use an MITM proxy to intercept HTTP resources

 Use harmful JavaScript in place of the response

 Verify the secure checkout page's execution

 Primary Cause:

 On SSL pages, mixed material is permitted.

 No CSP upgrade-insecure requests

 There is no HSTS header set up.

 Effect:

 Hijacking a session

 Malicious JS execution and keylogger

 UI redesign on the payment page

 Exposure of payment data


4.4. Supply Chain Risk from Third-Party Scripts

 When websites load scripts from outside sources, users run the danger of having their dependencies compromised.

 Step 1: Determine External Script Requirements

 The target domain

 The URL is https://www.example-news.com/


 Examine foreign CDNs' third-party scripts

 Verify whether Subresource Integrity (SRI) is present.

 Verify Execution Privileges in Step Two

 Verify that external JavaScript runs in the context of the entire page.

 Verify the script's access to the DOM

 If the CDN is compromised, test injection is a possibility.

 Step 3: Examine the Possibility of Threats

 An external script is able to:

 Record keystrokes

 Take cookies.

 Redirect users

 Change the content

 Add malware or adverts

 Primary Cause:

 Unmonitored scripts from external parties

 Absence of SRI checks

 Inadequate or absent CSP headers

 Effect:

 Takeover of an account

 Payment data theft akin to Magecart

 Widespread injections of malware

 Continuous compromise via CDN modifications


5.5. Misconfigured Browser Cache

 This makes it possible for private pages to be locally cached, exposing information on shared or public systems.

 Step 1: Determine Which Pages Are Cacheable

 Endpoints of interest:

 https://bank.example.com/dashboard

 https://bank.example.com/profile

 Verify server transmissions:

 Absence of Cache-Control headers

 No Pragma: no cache

 No Expires: 0

 Step 2: Verify Caching of Sensitive Data

 Use the logged-in session to access the page.

 Log off

 Launch devtools → Application → Cache in your browser.

 Verify locally stored sensitive HTML

 Verify Exposure on Shared Devices in Step Three

 Use the browser's back button to reopen the page.

 Even in the absence of a session, sensitive information is still visible.

 Primary Cause:

 Cache-control instructions for private information are missing.

 Misconfiguration of the server

 There are no defensive headers installed.

 Effect:

 Data leakage

 Exposure during a session

 Noncompliance with regulations (GDPR, HIPAA, PCI)

6.6. Weaknesses Found in https://miquikplow.com/

 Mixed Content and Third-Party Script problems seen on the live domain are documented in this section.

 Step 1: Determine Issues with Mixed Content

 The target domain

 https://miquikplow.com/


 Affected pages:

 Homepage

 page for logging in

 Pages on blogs

 HTTP-loaded was observed:

 Pictures

 Monitoring scripts

 Resources for analytics

 Step 2: Verify MITM Risk and Downgrade

 HTTP resources are replaced by MITM proxy

 Malicious JavaScript runs successfully.

 Verifies that HTTPS page integrity is compromised

 Step 3: Determine the Risk of Third-Party Script

 External scripts that don't use SRI

 Inline scripts that rely on outside resources

 No stringent CSP was put in place.

 Primary Cause:

 Inconsistent service of resources (HTTP + HTTPS)

 Inadequate CSP and no update -insecure-requests directive

 Over-reliance on scripts from third parties

 Effect:

 Attacks using a man-in-the-middle

 Injection of scripts from external dependencies

 User session token leakage

 breach of private profile information




