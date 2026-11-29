# Privacy Policy for iSnowEdge

**Effective Date:** January 15, 2026
**Last Updated:** November 5, 2026

iSnowEdge ("we," "our," or "us") is committed to protecting your privacy. This Privacy Policy explains how we collect, use, share, and protect your information when you use the iSnowEdge mobile application (the "App").

By using iSnowEdge, you agree to the collection and use of information in accordance with this Privacy Policy.

---

## 1. Information We Collect

### 1.1 Account Information
- An anonymous user ID is automatically generated when you first use the app via Firebase Anonymous Authentication. No email, phone number, or other personal identifiers are required to use the app.
- If you join resort leaderboards, we collect a display name chosen by you (2-20 characters). Display names are checked by an automated filter and cannot contain profanity.

### 1.2 Skiing and Sensor Data
When you start a skiing session, the app collects:
- **Location data (GPS track):** GPS coordinates, altitude, and speed, saved as a GPS track for your session (requires your permission)
- **Session summary data:** Run durations, performance scores, jump counts, rotation data, and motion state (skiing, on lift, stationary), calculated on your device from the app's sensor readings

### 1.3 Device Information
- Device model and operating system version
- App version and build information
- Battery level and charging state (used to automatically conserve power and disable GPS on low battery)

### 1.4 Leaderboard Data (Optional)
If you choose to join resort leaderboards, we collect and publicly display:
- Your chosen display name
- Your best performance scores per resort
- Session dates and resort names

We do NOT share your GPS coordinates, detailed run data, or any personally identifying information on leaderboards.

---

## 2. How We Use Your Information

### 2.1 Core Functionality
- **Track skiing activity:** Record and analyze your skiing runs, jumps, and performance metrics
- **Provide real-time feedback:** Display live sensor data, speed, altitude, and motion state during skiing
- **Generate statistics:** Calculate run summaries, jump rotations, and performance analytics
- **Data visualization:** Create graphs and visualizations of your skiing data
- **Ski area maps:** Load piste and lift map overlays for your location

### 2.2 Data Storage and Sync
- **Local storage:** Save your skiing sessions on your device for offline access
- **Cloud synchronization:** If you opt into leaderboards, sync your display name and scores to Firebase Cloud Firestore
- **Leaderboard participation:** If opted in, submit session scores to resort-specific leaderboards

### 2.3 Leaderboards (Optional)
- **Competitive features:** If you opt in, display your session scores on resort-specific leaderboards
- **Community engagement:** Allow you to compare your performance with other skiers at the same resort

### 2.4 What We Do NOT Do
We do NOT use your data for:
- Advertising or marketing
- Selling to third parties
- Tracking you across other apps or websites

The app does not include any advertising, analytics, or tracking SDKs, and does not use Apple's App Tracking Transparency framework because no cross-app or cross-site tracking occurs.

---

## 3. How We Share Your Information

### 3.1 Service Providers

We use the following third-party services that may process your information on our behalf:

**Firebase (Google LLC):**
- **Firebase Authentication:** Manages anonymous user accounts
- **Cloud Firestore:** Stores leaderboard display names and scores in the cloud
- **Privacy Policy:** https://firebase.google.com/support/privacy

Firebase processes data on our behalf and is contractually obligated to protect your information and use it only for the services it provides to us. The app does not use Firebase Analytics, Crashlytics, or Performance Monitoring.

**OpenStreetMap (Overpass API):**
- **Purpose:** Fetches ski area map data (piste and lift locations) for the area around your current GPS position
- **Data sent:** Your approximate GPS coordinates (latitude and longitude) only — no personal identifiers
- **Data received:** Ski piste and lift geometry data from OpenStreetMap
- **When:** Only during active skiing sessions when GPS is available; results are cached locally to minimize requests
- **Privacy Policy:** https://wiki.osmfoundation.org/wiki/Privacy_Policy

### 3.2 Leaderboard Data Sharing

If you opt into leaderboards, the following information is publicly visible to all app users:
- Your chosen display name
- Your session scores (EdgeForce peak magnitude)
- Session dates
- Resort names

You can leave the leaderboard at any time from the Settings page. Leaving stops future score uploads immediately; scores you already submitted remain visible under your display name until you contact us to request their removal (see Section 5.2).

### 3.3 Legal Requirements

We may disclose your information if required by law, such as:
- To comply with legal obligations, court orders, or government requests
- To protect our rights, property, or safety, or that of our users
- To investigate potential violations of our terms of service

### 3.4 Business Transfers

If iSnowEdge is acquired by or merged with another company, your information may be transferred to the new entity. We will notify you of any such change.

### 3.5 With Your Consent

We may share your information with third parties when you explicitly consent to such sharing.

---

## 4. Data Security

We take the security of your data seriously and implement appropriate technical and organizational measures:

### 4.1 Security Measures
- **Encryption in transit:** All data transmitted to Firebase is encrypted using HTTPS/TLS
- **Encryption at rest:** Firebase Cloud Firestore encrypts data at rest by default
- **Authentication:** User accounts are secured through Firebase Authentication with industry-standard security practices
- **Access controls:** User data is isolated by user ID; you can only access your own data

### 4.2 Local Data Storage
- Session data is stored locally on your device using iOS's standard app-sandboxed storage
- Local data is protected by your device's built-in security features (passcode, biometric authentication)

### 4.3 Limitations
While we strive to protect your information, no method of transmission over the internet or electronic storage is 100% secure. We cannot guarantee absolute security of your data.

---

## 5. Data Retention and Deletion

### 5.1 Active Account Data
- **Session data:** We retain your skiing session data locally on your device indefinitely, or until you delete it
- **Leaderboard data:** We retain your display name and scores in Firebase for as long as you remain opted in, or until you request deletion

### 5.2 How to Delete Your Data
- **Individual sessions:** Delete sessions directly from the app's session history (removes the session's summary data and GPS track together)
- **All local data:** Uninstalling the app removes all locally stored data from your device
- **Leaderboard data:** Leave the leaderboard from Settings to stop future uploads, or contact us at the email below to request deletion of previously submitted leaderboard entries

### 5.3 Retention After Deletion
After you delete data or request account deletion:
- Deleted data is removed from active databases within 30 days
- Backup copies may be retained for up to 90 days for disaster recovery purposes

---

## 6. Children's Privacy

iSnowEdge is not intended for use by children under the age of 13 (or the applicable age of digital consent in your jurisdiction).

We do not knowingly collect personal information from children under 13. If you are a parent or guardian and believe your child has provided us with personal information, please contact us immediately and we will take steps to delete such information from our systems.

---

## 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in our practices or for legal, operational, or regulatory reasons.

### 7.1 Notification of Changes
- **Material changes:** We will notify you of significant changes through an in-app notification when you next open the app
- **Minor changes:** We will update the "Last Updated" date at the top of this policy

### 7.2 Continued Use
Your continued use of iSnowEdge after any changes to this Privacy Policy constitutes your acceptance of the updated policy. We encourage you to review this policy periodically.

---

## 8. Your Rights and Choices

### 8.1 Access and Control
You have the right to:
- **Access your data:** View all your session data within the app
- **Delete your data:** Remove individual sessions from the app, or uninstall the app to delete all local data
- **Leaderboard control:** Join or leave leaderboards at any time from Settings
- **Change display name:** Update your leaderboard display name at any time
- **Request cloud deletion:** Contact us to request deletion of previously submitted leaderboard data

### 8.2 Location Data
You can control location permissions through your device settings:
- **iOS Settings → Privacy & Security → Location Services → iSnowEdge**
- Disabling location services will limit the app's ability to track GPS-based metrics (speed, altitude, route mapping), but the app remains functional for motion-based tracking

### 8.3 Opt-Out
- **Leaderboards:** Leaderboard participation is entirely optional and opt-in
- **Cloud sync:** The app can be used fully offline without syncing data to Firebase; leaderboards require cloud connectivity

---

## 9. International Data Transfers

If you join leaderboards, your display name and scores may be transferred to and processed in countries other than your country of residence through Firebase (Google Cloud Platform). These countries may have different data protection laws than your jurisdiction.

**Firebase Infrastructure:**
- Firebase services are hosted on Google Cloud Platform infrastructure
- Data may be stored and processed in data centers located in multiple countries
- Firebase complies with applicable data protection frameworks (GDPR, Privacy Shield, and successor frameworks)

By joining leaderboards, you consent to the transfer of your display name and scores to these countries.

---

## 10. Additional Rights by Jurisdiction

### 10.1 California Residents (CCPA)
If you are a California resident, you have additional rights under the California Consumer Privacy Act (CCPA):
- **Right to know:** Request information about the personal data we collect, use, and disclose
- **Right to delete:** Request deletion of your personal information
- **Right to opt-out:** Opt out of the sale of personal information (we do not sell personal information)
- **Non-discrimination:** You will not receive discriminatory treatment for exercising your privacy rights

### 10.2 European Users (GDPR)
If you are in the European Economic Area (EEA), you have rights under the General Data Protection Regulation (GDPR):
- **Legal basis for processing:** We process your data based on consent and legitimate interest in providing the service
- **Right to access:** Request a copy of your personal data
- **Right to rectification:** Request correction of inaccurate data
- **Right to erasure:** Request deletion of your data ("right to be forgotten")
- **Right to restrict processing:** Request limitation of data processing
- **Right to data portability:** Receive your data in a structured, machine-readable format
- **Right to object:** Object to processing based on legitimate interests
- **Right to withdraw consent:** Withdraw consent at any time (does not affect prior processing)
- **Right to lodge a complaint:** File a complaint with your local data protection authority

---

## 11. Third-Party Links

The App may contain links to third-party websites or services (such as the privacy policies linked in Section 3.1). We are not responsible for the privacy practices or content of these third parties. We encourage you to review their privacy policies before providing any personal information.

---

## 12. Contact Us

If you have questions, concerns, or requests regarding this Privacy Policy or our data practices, please contact us:

**Email:** support@alpinedogapps.com
**App Support:** Available through the App Store Connect support interface

We will respond to your inquiry within 30 days.

---

**Thank you for trusting iSnowEdge with your skiing data. Your privacy matters to us.**
