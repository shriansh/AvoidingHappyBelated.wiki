# Privacy Policy for Avoiding Happy Belated

**Effective Date: November 27, 2025**

---

## Introduction

This Privacy Policy describes how Avoiding Happy Belated ("the App," "we," "us," or "our") handles your information. We are committed to protecting your privacy and ensuring transparency about our data practices.

**Summary**: We do not collect, track, or sell your personal data. Your event information is stored exclusively in your private iCloud account. We have no access to your data.

---

## Table of Contents

- [Overview](#overview)
- [Information We Collect](#information-we-collect)
- [Data Storage](#data-storage)
- [Data Access and Sharing](#data-access-and-sharing)
- [Third-Party Services](#third-party-services)
- [App Permissions](#app-permissions)
- [Event Sharing and Export](#event-sharing-and-export)
- [User Rights and Data Control](#user-rights-and-data-control)
- [Children's Privacy](#childrens-privacy)
- [International Data Transfers](#international-data-transfers)
- [Contact Information](#contact-information)
- [Legal Information](#legal-information)
- [Policy Updates](#policy-updates)
- [Version History](#version-history)

---

## Overview

The following table provides a high-level summary of our privacy practices:

| Category | Our Practice |
|----------|--------------|
| Personal data collection | None |
| Usage tracking | None |
| Analytics services | None |
| Data monetization | None |
| Advertising | None |
| Third-party services | None |
| Data storage location | User's private iCloud account |
| Developer access to user data | No access |
| User data deletion | Available at any time |
| Policy modifications | Communicated via app updates |

---

## Information We Collect

### Event Information

When you create an event in the App, the following information is collected and stored locally on your device and in your private iCloud account:

- **Event name** (e.g., "Alex's Birthday")
- **Event date** (e.g., January 15)
- **Event type** (Birthday, Anniversary, Milestone, or Custom)
- **Birth year** (optional, used for age calculation)
- **Private notes** (optional, user-entered text)
- **Photo** (optional, selected from contacts or photo library)

**Storage Location**: Your private iCloud database via CloudKit  
**Access**: Limited to the user only  
**Developer Access**: None  
**Deletion**: User-controlled at any time

---

### System Integration Data

The App utilizes standard iOS frameworks for functionality. The following describes how system-level data may be accessed:

#### Contacts Framework
- **Data Accessed**: Names and birthdays from your Contacts app
- **Access Trigger**: Only when the user initiates "Import from Contacts"
- **Purpose**: To facilitate quick event creation
- **Storage**: Selected contacts are converted to events in your private database
- **Modification**: Original contact data is never modified

#### UserNotifications Framework
- **Function**: Schedules local notifications at 7 days, 3 days, and on the event date
- **Trigger**: When an event is created
- **Storage**: Notifications are stored locally on the device
- **Network Requirement**: None (fully local functionality)

#### CloudKit Framework
- **Data Synced**: Event information, notes, and photos
- **Purpose**: Cross-device synchronization across iPhone, iPad, and other Apple devices
- **Access Control**: Limited to the user's iCloud account
- **Privacy**: Stored in CloudKit Private Database, inaccessible to the developer
- **Apple Access**: Apple does not access the contents of private databases

#### Photos Framework
- **Data Accessed**: User-selected photos from the photo library
- **Access Trigger**: When the user chooses to add a photo to an event
- **Storage**: Photos are stored in your private CloudKit database
- **Upload Destination**: Your iCloud account only

---

### Analytics and Tracking

**The App does not implement any analytics or tracking mechanisms.**

The following services are explicitly NOT used:
- Firebase Analytics
- Google Analytics
- Facebook Pixel
- Mixpanel
- Amplitude
- Any other third-party analytics platforms

**Crash Reports**

Apple provides optional, anonymous crash reports through App Store Connect when users enable "Share Analytics" in iOS system settings. These reports:
- Do not contain personal information
- Do not include event data
- Assist in identifying and resolving technical issues
- Are controlled via iOS system settings (Settings → Privacy & Security → Analytics & Improvements)

---

### Information We Do NOT Collect

For clarity, the following types of information are explicitly NOT collected by the App:

- User name
- Email address
- Phone number
- Geographic location
- IP address
- Device identifiers
- App usage patterns or metrics
- Screen recordings or screenshots
- Social media profiles
- Any other personally identifiable information (PII)

---

## Data Storage

### Primary Storage: CloudKit Private Database

All event data is stored in the user's CloudKit Private Database, which provides:

- **Encryption in transit**: All data transmission uses HTTPS
- **Account association**: Data is tied to the user's iCloud account
- **Cross-device synchronization**: Automatic sync across all user devices
- **Access control**: Data is accessible only to the authenticated user
- **Management**: Infrastructure provided and maintained by Apple

### Local Storage: Device-Based Persistence

The App maintains a local copy of event data on the device using:
- **Framework**: Core Data (Apple's local database framework)
- **Location**: The App's sandboxed container
- **Security**: iOS sandboxing prevents access by other applications
- **Backup**: Included in iCloud/iTunes device backups when enabled by the user

### Operation Without iCloud

The App functions without iCloud synchronization enabled. In this configuration:
- Event data persists locally on the device
- Cross-device synchronization is unavailable
- All other App features remain fully functional

---

## Data Access and Sharing

### User Access

Users have full access to all event data stored in the App through the application interface.

### Developer Access

The developer has no access to user data. The App does not include:
- Backend servers
- Remote databases
- Data collection mechanisms

CloudKit Private Database architecture prevents developer access to user data by design.

### Apple Inc.

Apple does not have access to the contents of CloudKit Private Databases. Apple may process:
- App installation status
- Anonymous crash reports (if user has enabled "Share Analytics")
- App Store reviews and ratings

For more information, see the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

### Other Users (Via Sharing)

Users may voluntarily share event data with others through the export functionality. When events are exported as `.ahb` files:
- Shared data includes: event name, date, type, birth year (if provided), and photo (if attached)
- Private notes are NOT included in exported files
- Users have granular control over which events to export
- Sharing is entirely user-initiated

### Third Parties

The App does not share data with:
- Advertisers
- Data brokers
- Marketing companies
- Any other third-party entities

---

## Third-Party Services

The App does not utilize any third-party services, SDKs, or external APIs.

### Apple Frameworks

The App is built exclusively using Apple's native frameworks:
- **SwiftUI**: User interface framework
- **CloudKit**: Synchronization service
- **Core Data**: Local data persistence
- **UserNotifications**: Local notification scheduling
- **Contacts**: Contact data import (user-initiated)
- **WidgetKit**: Home screen widget functionality

### External Links

The App may include links to external websites (such as developer portfolio or professional profiles). These links:
- Open in the user's default web browser
- Are not tracked by the App
- Do not transmit user data

---

## App Permissions

The App requests the following iOS permissions:

### Notifications

**Request Timing**: Upon first event creation  
**Purpose**: To deliver reminders at 7 days, 3 days, and on the event date  
**Required**: Recommended for core functionality  
**If Declined**: The App remains functional, but reminders will not be delivered  
**Modification**: Settings → Notifications → Avoiding Happy Belated

### Contacts

**Request Timing**: When user initiates "Import from Contacts"  
**Purpose**: To access contact names and birthdays for quick event creation  
**Required**: No (optional feature)  
**Data Accessed**: Names and birthdates only  
**Access Type**: Read-only  
**If Declined**: Events may be added manually without limitation  
**Modification**: Settings → Privacy & Security → Contacts → Avoiding Happy Belated

### Photos

**Request Timing**: When user attempts to add a photo to an event  
**Purpose**: To select photos from the user's photo library  
**Required**: No (optional feature)  
**Data Accessed**: Only user-selected photos  
**If Declined**: Events function normally without photos  
**Modification**: Settings → Privacy & Security → Photos → Avoiding Happy Belated

---

## Event Sharing and Export

### File Format

Events may be exported as `.ahb` (Avoiding Happy Belated) files, which use JSON format:

```json
{
  "name": "Alex's Birthday",
  "date": "2025-01-15",
  "type": "Birthday",
  "birthYear": 1995,
  "photo": "[base64 encoded image]"
}
```

**Data Included in Exports**:
- Event name
- Event date
- Event type
- Birth year (if provided)
- Photo (if attached)

**Data Excluded from Exports**:
- Private notes
- User information
- Device information
- Tracking identifiers

### Sharing Methods

Users may share exported event files through:
- **AirDrop**: Direct device-to-device transfer (encrypted, local network)
- **Messages/iMessage**: Apple's messaging service (end-to-end encrypted)
- **Email**: User's email application (encryption dependent on email provider)
- **Files**: iOS Files app for manual file management

All sharing occurs through Apple's standard sharing APIs. The developer does not have visibility into shared data.

---

## User Rights and Data Control

Users maintain complete control over their data through the following mechanisms:

### Data Access
All event data is immediately accessible through the App interface. No formal data request process is required.

### Data Modification
Users may edit any event data at any time through the App interface. Modifications synchronize across devices in real-time when iCloud is enabled.

### Selective Data Deletion
Individual events may be deleted through the App interface. Deletion is immediate and synchronizes across all devices.

### Complete Data Deletion
Users may delete all event data through the App settings:
Settings → Delete All Events → Confirm

### Data Export
Users may export events as `.ahb` files for external storage or transfer. Exported files contain the data specified in the "Event Sharing and Export" section.

### App Deletion
Uninstalling the App results in:
1. Immediate deletion of local device data
2. CloudKit data retention in iCloud for 90 days (per Apple's data retention policy)
3. Permanent deletion after 90 days
4. Data recovery possible if App is reinstalled within 90 days

### Permission Revocation
Users may revoke App permissions at any time through iOS system settings:
Settings → Avoiding Happy Belated → [Select Permission]

---

## Children's Privacy

### Age Rating

The App is rated 4+ (suitable for all ages) and does not require user account creation.

### COPPA Compliance

The App complies with the Children's Online Privacy Protection Act (COPPA):
- No personal information is collected from users of any age
- No user account system exists
- No third-party tracking is implemented
- No advertising is present

### Parental Controls

Parents and guardians should be aware that:
- All event data is stored on the child's device or in their iCloud account
- Event data can be reviewed through the App interface on the child's device
- Events and App data can be deleted at any time
- No data is transmitted to the developer or third parties


---

## International Data Transfers

### Data Center Locations

Event data is stored in Apple's data centers. Apple maintains data centers globally and stores iCloud data according to user location and Apple's data governance policies.

For detailed information about Apple's data centers, see: [Apple iCloud Data Centers](https://www.apple.com/legal/privacy/data-centers/)

### GDPR Compliance (European Economic Area)

For users in the EU/EEA, the following GDPR rights are supported:

| GDPR Right | Implementation |
|------------|----------------|
| Right to Access | Direct access to all data through App interface |
| Right to Rectification | Edit functionality for all event data |
| Right to Erasure | Deletion of individual events or all data through App settings |
| Right to Data Portability | Export functionality producing `.ahb` files |
| Right to Object | User control over feature usage and data processing |
| Right to Withdraw Consent | Permission revocation through iOS system settings |

**Data Roles**:
- **Data Controller**: The user (data is controlled through the user's iCloud account)
- **Data Processor**: Apple Inc. (provides CloudKit infrastructure)
- **Developer Role**: No data controller or processor role (no access to user data)

### CCPA Compliance (California)

For California residents, the following CCPA rights are supported:

- **Right to Know**: Comprehensive disclosure provided in this Privacy Policy
- **Right to Delete**: Deletion functionality available through App interface
- **Right to Opt-Out of Sale**: Not applicable (no data sales occur)
- **Right to Non-Discrimination**: Not applicable (no account tiers or service variations)

---

## Contact Information

For privacy-related inquiries, concerns, or complaints, please contact:

**Shriansh Shrivastava**  
Email: [Your Email Address]  
Response Time: Typically within 48-72 hours

### Additional Resources

For CloudKit or iCloud-related issues, contact Apple directly:  
[Apple Privacy Contact Page](https://www.apple.com/legal/privacy/contact/)

### Regulatory Complaints

EU/EEA residents may file complaints with their local data protection authority if privacy concerns are not satisfactorily resolved.

---

## Legal Information

### Severability

If any provision of this Privacy Policy is determined to be unenforceable or invalid, that provision shall be limited or eliminated to the minimum extent necessary, and the remaining provisions shall remain in full force and effect.

### Entire Agreement

This Privacy Policy, in conjunction with any applicable Terms of Use, constitutes the complete agreement concerning data handling practices for the App.

### Disclaimer of Warranties

The App is provided "as is" without warranties of any kind, either express or implied. While reasonable efforts are made to ensure data security, absolute security cannot be guaranteed.

### Limitation of Liability

To the maximum extent permitted by applicable law, the developer shall not be liable for:
- Data loss resulting from device failure or malfunction
- iCloud synchronization issues (governed by Apple's Terms of Service)
- Defects in iOS, CloudKit, or other Apple frameworks
- Unauthorized access resulting from circumstances beyond the developer's control

---

## Policy Updates

### Notification of Changes

In the event of material changes to this Privacy Policy:
1. The "Effective Date" at the top of this document will be updated
2. Users will be notified through an in-app notice upon first launch after the update
3. Continued use of the App following notification constitutes acceptance of the updated policy

### Scope of Changes

Potential reasons for policy updates include:
- Introduction of new optional features requiring additional clarification
- Changes in applicable privacy legislation
- Clarifications requested by users

### Commitment to Privacy

The following practices will not be implemented without fundamental restructuring of the App (which would require user consent):
- Collection or sale of personal data
- Implementation of behavioral tracking
- Requirement of user accounts
- Introduction of advertising

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | November 27, 2025 | Initial privacy policy |

---

<div align="center">

**Avoiding Happy Belated**  
Privacy-Focused Event Management

Developed by Shriansh Shrivastava

---

*This Privacy Policy is effective as of the date indicated above and governs the data practices of Avoiding Happy Belated.*

</div>

