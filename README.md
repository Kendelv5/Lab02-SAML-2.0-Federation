# Lab 04: SAML 2.0 Identity Federation

## 🎯 Objective
Configure Okta as an Identity Provider (IdP) to establish a secure single sign-on (SSO) trust relationship using the SAML 2.0 protocol.

---

## 🏗️ Architecture & Scenario
Modern enterprise architectures rely on identity federation to allow users to log in once at a central IdP and securely access multiple cloud services (Service Providers) without re-entering credentials. This lab models that trust bridge:
1. **IdP Configuration:** Set up Okta to issue signed SAML assertions.
2. **Endpoint Mapping:** Configured Assertion Consumer Service (ACS) URLs and Audience Restrictions to secure the communication channel.
3. **Attribute Assertions:** Dynamically mapped user properties (such as email) into the SAML payload.

---

## ⚙️ Configuration Steps

### 1. Custom SAML Integration
* Navigated to **Applications** > **Applications** > **Create App Integration**.
* Selected **SAML 2.0** and named the application `SAML-Test-App`.

### 2. SAML Settings & Endpoints
* Configured the core trust parameters:
  * **Single Sign-On URL (ACS URL):** Configured to handle incoming assertion posts securely.
  * **Audience URI (SP Entity ID):** Set target application boundary limits to prevent token injection or misdirection.
* Maintained signed responses and assertions using `RSA_SHA256` and `SHA256` algorithms.

### 3. Attribute Statements
* Added custom claims mapping to pull user profile fields dynamically:
  * Name: `email` -> Value: `user.email`

---

## 🧪 Validation & Testing
* **Assignment Verification:** Assigned test user profiles to the application to control authorization boundaries.
* **Assertion Pipeline:** Verified that token signing and name ID formats correctly align with enterprise federation standards.

---

## 💡 Key Takeaways & Challenges
* **Federation Protocols:** Gained a hands-on understanding of how IdP-initiated and SP-initiated flows rely on cryptographic signatures and XML assertions.
* **Attribute Mapping:** Learned how identity mapping bridges disparate application schemas using expression languages.
