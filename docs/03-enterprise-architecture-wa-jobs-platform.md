# Enterprise Architecture: WA Government Jobs Platform ("Apply for a Job")

## 1. Purpose

This model shows how a job seeker's application through a WA Government jobs platform is supported across three architecture layers: the **business layer** (what the job seeker does), the **application layer** (the software services and data that support it) and the **technology layer** (the servers, software and stored files underneath). It is a **conceptual model** built for coursework, not the real architecture of any WA Government system.

![Enhanced layered architecture diagram](../images/wa-jobs-platform-architecture-enhanced.png)

*The enhanced diagram keeps the layout and ArchiMate-style icons of the original submission. Versions: [clean](../images/wa-jobs-platform-architecture-enhanced.png), [with additions marked in orange](../images/wa-jobs-platform-architecture-enhanced-marked.png) (editable SVG sources alongside), and the [original as submitted](../images/wa-jobs-platform-architecture-original.png).*

## 2. Description

### Business layer

A **job seeker** uses the **WA Government jobs platform** to find work, supported by the **WA Government job supply** service. The **"Apply for a job"** process has five steps: select job conditions, click "Search", select a job, click "Apply for this job", and fill in the required details. It ends with the event **job application submitted**. Three business objects are used along the way: the *job condition list*, *seeker behaviour* and *future user details*.

### Application layer

The **Job Application Portal** component realises the **Job Application Service** and the services that carry out the work:

| Application service | Role | Supports (design assumption) |
|---------------------|------|------------------------------|
| Job matching service | Matches the seeker's chosen conditions to available jobs | Select job conditions, search, select job |
| Authentication service | Controls access to the portal and applicant details | Access to applicant details and applications |
| Application form handling service | Presents and validates the application form | Fill in required details; submit |
| Notification service | Informs the applicant about their application | Job application submitted |
| User Profile Service | Maintains user information | Future user details |
| Analytics Service | Uses seeker behaviour data for suggestions and reporting | Seeker behaviour |

Three data objects realise the business objects: *job condition data*, *seeker behaviour data* and *future user details data*.

### Technology layer

| Technology element | Role |
|--------------------|------|
| Web and application server (node) with **web hosting** and **API integration** | Hosts the portal and connects it to other systems |
| Database server (node) with **database management (DBMS)** | Stores and manages application data |
| File server (node) with **secure file storage** | Holds the data files securely |
| **Security engine and analytics engine** | Support the application, database and file servers |
| Artifacts: *job condition option file*, *seeker behaviour file*, *future user details file* | The stored files that realise the three data objects |

## 3. Traceability: from business object to stored file

| Chain | Business object | Application data object | Technology artifact |
|-----|-----------------|-------------------------|---------------------|
| 1 | Job condition list | Job condition data | Job condition option file |
| 2 | Seeker behaviour | Seeker behaviour data | Seeker behaviour file |
| 3 | Future user details | Future user details data | Future user details file |

## 4. What changed from the submitted version

| # | Issue in the original | Change in this version |
|---|-----------------------|------------------------|
| 1 | The written description named authentication, job matching, notification, form handling, user profile and analytics services, but the diagram showed a single application component | All six services added to the application layer and linked to the portal |
| 2 | Web hosting, API integration, secure file storage and the security and analytics engines were described but not drawn | Added to the technology layer |
| 3 | One node held the server and DBMS | Shown as three nodes (web/application, database, file) so each described capability has a home. *This split is a design assumption.* |
| 4 | Label typos: "Goverment", "Future user Detail" | Corrected to "Government" and "Future user details" |
| 5 | No title or legend | Added a title and a legend with the icon key; in the "marked" version, elements added are outlined in orange |
| 6 | Traceability between layers was only implied | Kept the original's vertical realisation chain (artifact → data object → business object) for all three data items |
| 7 | Generic "Application Component" label | Named "Job Application Portal", as in the description |

## 5. Limitations

- Conceptual and simplified; it covers one capability ("apply for a job") only.
- The mapping of services to process steps and data objects, and the split into three nodes, are **my design assumptions**, not facts from a real system.
- Security, privacy, availability and integration requirements are not modelled in detail.
- Not validated with stakeholders or against the real WA Government platform.
