# CCPA/CPRA Opt-Out Procedures — Do Not Sell or Share My Personal Information

**Document ID:** CCPA-OPT-001
**Version:** 2.0
**Classification:** Internal
**Owner:** Dr. Rachel Feinberg, Privacy Officer
**Effective Date:** January 1, 2026
**Review Date:** January 1, 2027
**Regulatory Basis:** CCPA Cal. Civ. Code Section 1798.120; CPRA Section 1798.121

---

## 1. Overview

California residents have the right to opt out of the sale or sharing of their personal information under the California Consumer Privacy Act (CCPA) and California Privacy Rights Act (CPRA).

**MedCore's Position on Sale and Sharing:**
- **Sale of Personal Information:** MedCore does not sell personal information for monetary or other valuable consideration. No opt-out of sale is required, but MedCore honors opt-out requests as a matter of best practice.
- **Sharing for Cross-Context Behavioral Advertising:** MedCore uses Google Analytics on its patient portal and marketing website. This constitutes 'sharing' under CPRA. California residents may opt out of this sharing.

---

## 2. Opt-Out Mechanisms

MedCore provides multiple mechanisms for California residents to exercise their opt-out rights:

### 2.1 'Do Not Sell or Share My Personal Information' Link

A clearly labeled 'Do Not Sell or Share My Personal Information' link is prominently displayed in the footer of:
- medcorehealthsystems.com (all pages)
- Patient portal (patientportal.medcorehealthsystems.com)
- Mobile application settings menu

**URL:** medcorehealthsystems.com/do-not-share

This link is available 24 hours a day, 7 days a week. California residents do not need to create an account to submit an opt-out request.

### 2.2 Global Privacy Control (GPC) Signal

MedCore's patient portal and public website automatically honor the Global Privacy Control (GPC) browser signal as a valid opt-out of sharing for cross-context behavioral advertising, as required by CPRA.

**Technical Implementation:**
- GPC signal detected via JavaScript (navigator.globalPrivacyControl property)
- If GPC = true, Google Analytics tracking is disabled for that session and the preference stored in local cookie (365-day validity)
- GPC signal honored on first visit; does not require consumer action beyond configuring their browser

### 2.3 Cookie Preference Manager

MedCore's cookie consent banner provides granular control over tracking technologies:
- **Strictly Necessary:** Always active (cannot opt out)
- **Analytics:** Opt in/out — defaults to opt-out for California residents
- **Marketing/Advertising:** Opt in/out — defaults to opt-out for California residents

California residents may update cookie preferences at any time via the 'Cookie Preferences' link in the website footer.

### 2.4 Direct Request (Phone or Email)

California residents may also submit opt-out requests by:
- Calling 1-800-555-0191 (Monday–Friday, 8 AM – 5 PM PST)
- Emailing california-privacy@medcorehealthsystems.com

---

## 3. Processing Opt-Out Requests

### 3.1 Response Timeline

| Step | Deadline |
|------|----------|
| Opt-out honored for data sharing | Within 15 business days of request |
| Notify service providers/third parties | Within 15 business days of consumer request |
| Confirmation to consumer | Within 15 business days (if contact info provided) |

### 3.2 Technical Actions Upon Opt-Out

When a California resident opts out, MedCore takes the following technical actions within 15 business days:

1. **Google Analytics:** Opt-out cookie set; consumer's data excluded from GA4 analytics property for medcorehealthsystems.com
2. **Marketing lists:** Consumer's email/phone removed from third-party marketing platforms (HubSpot CRM) for advertising purposes
3. **Cookie tracking:** Analytics and advertising cookies disabled for the consumer's browser/device
4. **Consumer record flagged:** CCPA opt-out flag set in MedCore's CRM and patient portal system; flag persists for 12 months minimum

### 3.3 Notifying Third Parties

MedCore shall notify the following service providers and contractors of California residents' opt-out requests within 15 business days:

| Third Party | Nature of Sharing | Opt-Out Action |
|------------|------------------|---------------|
| Google Analytics (GA4) | Analytics data sharing | Remove from property; set opt-out cookie |
| HubSpot (CRM/Marketing) | Marketing contact data | Remove from marketing segments; flag as opted-out |
| Healthcare marketing platforms | Health system advertising (non-PHI) | Remove from audience segments |

---

## 4. Opt-Back-In Procedures

A California resident who has previously opted out of sale or sharing may subsequently opt back in by:
1. Visiting medcorehealthsystems.com/privacy/opt-in
2. Explicitly confirming they wish to opt back in

**Requirements:**
- MedCore must wait at least 12 months before requesting that a consumer who has opted out re-authorize sharing
- Opt-back-in must be explicit — pre-checked checkboxes or inferred consent are not valid
- Consumer must affirmatively confirm the opt-in through a clear and conspicuous disclosure

---

## 5. Authorized Agents

A California resident may designate an authorized agent to submit opt-out requests on their behalf.

**Requirements for Authorized Agent Opt-Out Requests:**
- Written authorization signed by the consumer OR a power of attorney
- MedCore may verify the agent's authority but cannot require the consumer to directly verify their identity for opt-out requests
- MedCore will process authorized agent requests using the same 15-business-day timeline

---

## 6. Opt-Out Activity Log — FY2025/2026

| Quarter | Opt-Out Requests Received | Method | Honored Within 15 Days | Opt-Back-Ins |
|---------|--------------------------|--------|----------------------|-------------|
| Q2 2025 (Apr-Jun) | 7 | Portal (4), GPC (2), Phone (1) | 7 (100%) | 0 |
| Q3 2025 (Jul-Sep) | 9 | Portal (6), GPC (2), Email (1) | 9 (100%) | 1 |
| Q4 2025 (Oct-Dec) | 10 | Portal (5), GPC (4), Phone (1) | 10 (100%) | 0 |
| Q1 2026 (Jan-Mar) | 8 | Portal (4), GPC (3), Email (1) | 8 (100%) | 0 |
| **Total** | **34** | | **34 (100%)** | **1** |

**All 34 opt-out requests honored within the 15-business-day statutory deadline. 0 compliance failures.**

---

## 7. Testing and Monitoring

| Activity | Frequency | Last Tested | Result |
|----------|-----------|------------|--------|
| 'Do Not Sell or Share' link functionality test | Quarterly | March 2026 | Pass |
| GPC signal detection and honoring test | Quarterly | March 2026 | Pass |
| Cookie preference manager functionality test | Quarterly | March 2026 | Pass |
| Third-party notification process test | Quarterly | March 2026 | Pass |
| Opt-out link prominence audit (footer visibility) | Quarterly | March 2026 | Pass |

---

## 8. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | January 2025 | R. Feinberg | Initial opt-out procedures |
| 2.0 | January 2026 | R. Feinberg | Added GPC signal honoring per CPRA; updated third-party notification list |
