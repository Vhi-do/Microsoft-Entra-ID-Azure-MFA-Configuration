##### Azure MFA Configuration Complete Learning Program

###### Project Overview
In modern cloud environments, identity is the new security perimeter. This project focuses on strengthening access security within Microsoft Azure by implementing Multi-Factor Authentication (MFA). The primary goal is to move beyond simple password-based security, implementing verification factors such as mobile app notifications, one-time passcodes (OTP), and backup authentication methods.

###### Technologies Used
- Microsoft Azure Portal (Microsoft Entra ID)
- Azure CLI
- Temporary Access Pass (TAP) workflow
- Microsoft Authenticator App

---

###### Project Goals & Achievements

| Goal | Status |
| :--- | :--- |
| Understand identity as a security perimeter | **Achieved** |
| Configure and manage MFA within Azure AD | **Achieved** |
| Explore different authentication methods (SMS, mobile app, OTP, Email) | **Achieved** |
| Learn about Conditional Access policies | **Explored** |
| Implement backup methods (Phone, Email, Backup Codes) | **Achieved** |
| Gain hands-on experience in troubleshooting authentication issues | **Achieved** |

---

###### Implementation Steps (Task Completion)

**1: Access Azure AD**
The Azure Portal was accessed, and **Microsoft Entra ID** was located. The user management dashboard was used to oversee the directory.

**2: Configure user-level MFA**
Per-User MFA was enabled for the test account to require secondary verification.

**3: Select authentication methods**
The **Microsoft Authenticator app**, **Phone number**, and **Email** were selected as the primary and backup verification factors.

**4: User enrollment**
The `devopsuser@olofintiladavidgmail.onmicrosoft.com` account was used. A **Temporary Access Pass (TAP)** was generated to facilitate a seamless MFA enrollment.

**5: Conditional Access policies**
*Note: Conditional Access is a Premium P1/P2 feature. Due to free trial limitations, the policy creation was disabled. However, the dashboard was explored to understand modern Zero Trust enforcement.*

**6: Test the authentication flow**
The user logged into the Azure Portal in an incognito browser using the TAP. They were prompted to register MFA, scanned the QR code with the Authenticator app, and successfully logged in.

**7: Troubleshoot authentication issues**
No critical failures occurred during the standard flow. However, a "Lost Device" scenario was documented to ensure proper recovery procedures are in place.

**8: Review best practices**
The importance of MFA for privileged accounts and the concept of "Zero Trust" (never trust, always verify) were reviewed.

---

###### Troubleshooting Scenario: User Has Lost Their MFA Device
If a user cannot access their Authenticator app, the administrator must perform the following steps:
1. Navigate to **Entra ID > Users > (User Name) > Authentication methods**.
2. Delete the existing Authenticator app registration to remove the broken link.
3. Generate a **new Temporary Access Pass (TAP)**.
4. The user logs in with the TAP and is prompted to re-register the MFA app.
5. Once re-registered, the user can access their account again.

---

###### Submission Requirements

**1. Summary Report:**
This project successfully demonstrated the implementation of MFA for a user account using the Microsoft Authenticator app, a backup phone number, and backup email. The use of a Temporary Access Pass (TAP) highlighted a secure administrative workflow for onboarding users without locking them out.

**2. Screenshots:**
Attached are screenshots demonstrating:
- The successful MFA configuration and authentication methods.
- The TAP generation and login prompt.
- The QR code scan page for the app setup.
- The successful login of the `New DevOps User`.
- The configured backup phone number and email methods.

**3. Chosen Authentication Methods and Justification:**
- **Microsoft Authenticator App:** Highly secure, time-based OTP and push notifications. Resistant to phishing.
- **Phone Number (Backup):** SMS-based backup if the app is unavailable.
- **Email (Backup):** Used for recovery and account verification.
- **Temporary Access Pass (TAP):** Used as a secure onboarding workflow for the administrator to assist the user.

**4. Troubleshooting Log:**
- **Issue:** Conditional Access policies could not be created.
- **Resolution:** Identified that Conditional Access is a Premium P1/P2 feature restricted by the free trial license.
- **Issue:** (Simulated) User loses access to Authenticator app.
- **Resolution:** Documented the TAP recovery workflow to reset the user's authentication method.

---

###### Cleanup
To avoid any unnecessary identity clutter, the `New DevOps User` account can be deleted from Microsoft Entra ID after validation.

> az ad user delete --id devopsuser@olofintiladavidgmail.onmicrosoft.com