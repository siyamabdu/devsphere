# ST. MARY’S UNIVERSITY  
## FACULTY OF INFORMATICS  
## DEPARTMENT OF COMPUTER SCIENCE  

## DEVSPHERE HACKATHON MANAGEMENT

### Group Members

| Name | ID |
| --- | --- |
| Liwam Taime | RCD/2429/2014 |
| Mahlet Mulugeta | RCD/2431/2014 |
| Maraki Astatke | RCD/2432/2014 |
| Siyam Abdu | RCD/2619/20014 |

**JUNE/13/2025**

---

## ACRONYMS

- **VS Code**: Visual Studio Code  
- **UML**: Unified Modeling Language  
- **API**: Application Programming Interface  
- **CRUD**: Create, Read, Update, Delete  
- **RBAC**: Role-Based Access Control  
- **SQL**: Structured Query Language  
- **ACID**: Atomicity, Consistency, Isolation, Durability  
- **HTML**: HyperText Markup Language  
- **CSS**: Cascading Style Sheets  
- **JS**: JavaScript  
- **PHP**: Hypertext Preprocessor  
- **RDBMS**: Relational Database Management System  
- **DBMS**: Database Management System  

---

## DEVSPHERE HACKATHON MANAGEMENT

### BY  
Liwam Taime, Mahlet Mulugeta, Maraki Astatke, Siyam Abdu

**A SENIOR PROJECT DOCUMENT SUBMITTED TO THE DEPARTMENT OF COMPUTER SCIENCE, FACULTY OF INFORMATICS, ST. MARY’S UNIVERSITY**  
**IN PARTIAL FULFILLMENT OF THE REQUIREMENTS FOR THE DEGREE OF BACHELOR OF SCIENCE IN COMPUTER SCIENCE**

**JUNE 2025 — SMU — ADDIS ABABA**

---

## APPROVAL PAGE

FACULTY OF INFORMATICS  
DEPARTMENT OF COMPUTER SCIENCE  

APPROVED BY THE COMMITTEE OF EXAMINERS

| Role | Name | Signature |
| --- | --- | --- |
| Department Head |  |  |
| Advisor | Dagmawi Yewlsew |  |
| Internal Examiner |  |  |
| External Examiner |  |  |

---

## CERTIFICATE OF AUTHENTICATED WORK

This is to certify that this project “DEVSPHERE HACKATHON MANAGEMENT” was carried out by a group of students of computer science at St. Mary’s University as a requirement for senior project by:

| Group member | Signature |
| --- | --- |
| Liwam Taime | ____________________ |
| Mahlet Mulugeta | ____________________ |
| Maraki Astatke | ____________________ |
| Siyam Abdu | ____________________ |

### Advisor's Declaration

The matter embodied in this project is authentic and is genuine work done by the student and has not been submitted whether to this university or any other university / institute for the fulfillment of the requirement of any course of study.

This Project proposal was reviewed and approved (for examination) by:

| Advisor Name | Signature | Date |
| --- | --- | --- |
| Dagmawi Yewlsew | ______________ | __________________ |

---

## Acknowledgment

We would like to express our deepest gratitude to Teacher Dagmawi Yewlsew, our advisor, for his tireless support, patience, and invaluable guidance throughout this project. His expertise, dedication, and willingness to help us at any time even beyond limits were instrumental in overcoming challenges and achieving our goals.

We also extend our sincere appreciation to the DevSphere team and community for providing a platform that enriched our learning experience. The resources, discussions, and collaborative environment greatly contributed to the success of this work.

Thank you to everyone who supported us directly or indirectly. This accomplishment would not have been possible without your encouragement and assistance.

---

## Chapter One: Introduction

A hackathon is an event where individuals or teams collaborate strongly over a short period usually 1 to 3 days to design, build, and present innovative software or hardware solutions. Some larger or more complex hackathons can extend more than 3 days. The term combines "hack" meaning (creative problem-solving) and "marathon" meaning (a long, sustained effort). Hackathon participants are often called "hackers" which are referred to as "participants," "competitors," or "teams".

Hackathons play a crucial role in fostering innovation and collaboration by providing opportunities for participants to engage in creative problem-solving, develop new skills, and connect with industry professionals. They encourage participants to learn new technologies, improve teamwork and time management, and network with developers, designers, entrepreneurs, and experts. Winning projects may receive funding or sponsorship, offering potential startup opportunities. The time constraints and competitive nature of hackathons inspire participants to think outside the box and develop unique solutions.

Participants in hackathons include developers, designers, project managers, and entrepreneurs who form teams to work on projects. Organizers, who may be individuals or organizations, plan and facilitate the event. Mentors, often experienced professionals, provide guidance, expertise, and feedback to teams during the event. Sponsors, typically companies or organizations, offer financial support, resources, or prizes, often to identify talent or promote their brand. Judges evaluate the projects based on criteria such as innovation, functionality, and presentation.

The hackathon process begins with planning, where organizers define the event's theme, goals, venue, duration, and sponsorship. Participants then register, often indicating their skills and interests. The event kicks off with an opening ceremony where rules, schedules, and challenges are presented. Teams form based on participants' interests and skills, often combining diverse expertise for balanced collaboration. During the development phase, teams brainstorm, design, and build their projects within the allotted time. Mentors provide support, helping teams overcome challenges and refine their ideas. At the conclusion, teams present their projects to judges and attendees, explaining their solutions. Judges evaluate the work based on predefined criteria, and winners are announced during an awards ceremony, receiving prizes such as recognition, resources, or further development opportunities. After the event, participants have the chance to network and explore follow-up collaborations.

### 1.1 Statement Problem

Hackathons are powerful tools for innovation, learning, and networking by bringing together developers, designers, and problem-solvers to collaborate under time constraints. However, organizing and participating in them comes with significant challenges that can block their effectiveness. One of the primary issues is the lack of a centralized platform for hackathon discovery, where participants struggle to find events aligned with their skills, interests, or location due to the lack of a unified platform, leading to missed opportunities for collaboration and skill development.

Additionally, managing participant registration, team formation, and project submissions can be unmanageable. Without streamlined processes, both organizers and participants may experience disappointment, which can negatively impact engagement for participating in hackathons.

Moreover, there is limited engagement between sponsors, recruiters, and talented developers. This disconnect can result in missed opportunities for participants to connect with potential employers and for sponsors to discover innovative ideas and talent. The absence of effective communication channels further adds to this problem, making it difficult for participants to receive timely feedback and support during the event. In particular, new participants lack mentorship and real-time support, which reduces their chances of success. Even after the event ends, many projects are abandoned due to a lack of follow-up support, leaving sponsors and organizers without long-term collaboration opportunities.

DevSphere aims to solve these problems by creating a seamless and interactive platform that simplifies hackathon management and participation. By providing a centralized hub for hackathon discovery, enabling participants to easily find events through searchable filters and personalized recommendations. For organizers, DevSphere streamlines event management with automated tools for registrations, team matching, and submissions. DevSphere enables participants to focus on creativity, organizers to run seamless events, and sponsors to efficiently discover and grow talent.

### 1.2 Objective of the Project

#### 1.2.1 General Objective

The primary objective of DevSphere is to create a comprehensive platform that simplifies the management and participation of hackathons.

#### 1.2.2 Specific Objective

In our project we have the following specific objectives to follow:

- To understand and identify what our main requirement is for the platform  
- Gather requirements from various stakeholders involved in hackathons, including organizers, participants, and sponsors.  
- Design a platform solution that enhance the hackathon experience  
- Developing a user-friendly platform which allows participants to access a variety of resources.  
- Implement a centralized system that streamlines the management of hackathons, making it easier for organizers to host events.  
- Integrate sponsor and recruiters to offer prizes, internships, or job opportunities to talented participants.  
- Test our system if it gives all the requirements and if it is free from error.  

### 1.3 Methodology

#### 1.3.1 Data Collection

To build an effective hackathon management platform, we try to gather data from multiple sources to understand user needs and existing challenges. Our data collection methods included:

**Questionnaires**  
We distributed questionnaires to gather insights into the experiences of participants and organizers with existing hackathon practices. The questionnaires aimed to explore how participants prepare for hackathons, the challenges they face, their methods for organizing project materials, and their motivations for effective collaboration and innovation during the event. This quantitative data provided valuable information to enhance the overall hackathon experience.

**Observation**  
This method allowed us to analyze the current practices and platforms used in hackathons, including their limitations and how participants interact with them. We examined the features of current hackathon platforms to identify areas for enhancement in our new platform. This research provided valuable insights into improving the overall hackathon experience and ensuring it meets the needs of both participants and organizers.

**Interview**  
Another method which helps us to analyze the current practice of hackathon. It is a conversation where one person (the interviewer) asks questions to another person (the interviewee) to gather information, opinions, or insights. Therefore to gain broad information into the challenges and expectations surrounding hackathons, we conducted structured interviews with organizers, participants, and sponsors.

#### 1.3.2 System Development Process Model

The system development methodology refers to the overall approach and framework used to guide the development process of our hackathon platform. For our project we have chosen to use an agile model. The Agile Model is an iterative and collaborative approach that emphasizes flexibility, quick iterations, and continuous feedback throughout the development lifecycle.

The Agile Model offers a systematic and adaptable framework that enables us to balance development progress, stakeholder engagement, and user needs throughout the project. It allows for continuous refinement and enhancement of the platform through short development cycles, enabling us to gather feedback early and make necessary adjustments based on participant and organizer input. This approach ensures that our solution effectively meets the dynamic requirements of the hackathon community.

#### 1.3.3 Design Pattern

For our hackathon platform, we have chosen to implement the Model-View-Controller (MVC) design pattern. This architectural pattern is widely recognized for its ability to separate concerns, which enhances the maintainability and scalability of the application. The MVC pattern divides the application into three interconnected components: the Model which handles the data and business logic, the View which manages the user interface and presentation and the Controller which serves as an intermediary that processes user input and interacts with the Model to update the View accordingly.

We selected the MVC pattern because it allows for a clear separation between the user interface and the underlying logic, making it easier to manage complex applications like our hackathon platform. Additionally, the MVC pattern supports dynamic updates and responsiveness, which are crucial for providing an engaging user experience during hackathons. Overall, using the MVC design pattern will help ensure that our platform is robust, flexible, and easy to enhance.

#### 1.3.4 Programming Languages

| Programming Language | Description |
| --- | --- |
| HTML | Is a markup language used to create web pages. |
| CSS | Is a stylesheet language used for describing the presentation of a document written in HTML. |
| JavaScript | Used for creating interactive websites. |
| PHP | Server-side scripting language designed specifically for web development. |

### 1.4 Tools

#### 1.4.1 Hardware Tools

We will be using laptops or computers to design, develop, test, and present our projects efficiently. These laptops can run on various operating systems like Windows 10, Windows 11, and Ubuntu.

#### 1.4.2 Software Tools

**Documentation Software**

| Tool | Description |
| --- | --- |
| Google Doc | Free, cloud-based word processor with real-time collaboration. |
| MS Word | Program for creating, editing, formatting, and sharing text-based documents. |

**Frameworks and Libraries**

| Tool | Description |
| --- | --- |
| React JS | JavaScript library for building interactive UIs. |
| Laravel | PHP web framework for building scalable and secure web applications. |
| TailwindCSS | Utility-first CSS framework. |

**Database**

| Tool | Description |
| --- | --- |
| MySQL | Open-source RDBMS that uses SQL. |

**IDE and API Tool**

| Tool | Description |
| --- | --- |
| VS Code | Code editor for writing, debugging, and managing code. |
| Insomnia | Open-source API client to debug and test web APIs. |

**Browser**

| Tool | Description |
| --- | --- |
| Google Chrome | Web browser with speed and Google integration. |
| Firefox | Open-source browser known for privacy features. |

**Designing Software**

| Tool | Description |
| --- | --- |
| Figma | Design and prototyping tool for UI/UX. |

**Working Platform**

| Tool | Description |
| --- | --- |
| GitHub | Platform for version control and collaboration. |

**Project Management**

| Tool | Description |
| --- | --- |
| Trello | Visual project management tool (Kanban). |

**Diagrams**

| Tool | Description |
| --- | --- |
| Lucidchart | Cloud diagram tool for UML and workflows. |
| Draw.io | Free diagram tool for UML, flowcharts, and more. |

### 1.5 Scope and Limitation of the Project

#### 1.5.1 Scope of the project

The scope of our proposed system, DevSphere, is to develop an innovative web platform that serves as the ultimate hub for hackathons. This platform will enable organizers to host, manage, and promote hackathons while providing participants with a space to discover, collaborate, and compete effectively.

- Centralized Hackathon Hub: A streamlined interface enabling users to discover, register for, and participate in upcoming, ongoing, and archived hackathons.  
- Hackathon Discovery: Search/filter hackathons by theme, skill level, prizes, or deadlines.  
- Participant Management: Automated registration and engagement.  
- Authentication: The platform integrates a secure identity and authorization framework to ensure system integrity and data protection.  
- User-friendly Interface: The platform delivers a streamlined, accessible interface designed for optimal usability.  
- User Registration & Profiles: The system provides Sign-up via email or GitHub.  

#### 1.5.2 Limitation of the project

- It is only web app which does not include mobile and desktop app  
- Our platform only supports English language  
- It can’t work offline; it will be able to access it online only  

### 1.6 Significance of the project

- For Participants: DevSphere is designed to enhance the participant experience, making hackathons more accessible, collaborative, and rewarding.  
- For Organizer: DevSphere provides organizers with a powerful, all-in-one platform to streamline hackathon planning, execution, and follow-up.  
- For Sponsors: DevSphere offers sponsors access to high-quality talent & innovation participants from hackathons.  
- Enhancing Participation: Provides a centralized, user-friendly platform that enables a streamlined, accessible interface designed for optimal usability.  
- Strengthening Networking: Connects like-minded innovators that participate in the hackathon by creating meaningful, lasting connections among participants.  

Furthermore, the platform incorporates analytics and engagement metrics for organizers. These features allow event hosts to monitor participation trends, evaluate project submissions, and gather feedback, enabling them to make informed decisions for future events. This data-driven approach encourages continuous improvement in hackathon management and participant engagement.

### 1.7 Feasibility Study

Feasibility studies are essential to assess the viability of a project by evaluating its economic, technical, legal, and operational aspects. For DevSphere, we will consider operational feasibility, technical feasibility, schedule, and economic feasibility.

#### 1.7.1 Technical Feasibility

Technical feasibility analyzes the current resources for hardware, software, and technology needed to develop DevSphere. This assessment provides insights into whether the appropriate resources and technology required for the project are in place. Our team possesses the necessary technical competence and adaptability to successfully develop the proposed platform. The project teams are highly proficient in key technologies that are essential in our system.

#### 1.7.2 Economic feasibility

Economic feasibility involves evaluating the costs associated with developing DevSphere. For this project, our team will utilize free and open-source software tools. To further reduce expenses, we will use our own personal laptops, eliminating the need for purchasing separate devices or infrastructure.

#### 1.7.3 Schedule Feasibility

This study evaluates the proposed timeline for developing DevSphere is realistic and achievable for a given available resources, constraints and evaluates whether the project can be delivered within the targeted deadlines.

### 1.8 Risks Assessment

#### 1.8.1 Risk

- System Downtime: platform unavailable during critical hackathon period (because of internet or network)  
- Low Engagement: few submissions or inactive users  
- Team: small development team may slow features  

#### 1.8.2 Assumptions

- The development team has sufficient skills and capacity to complete the project within timelines.  
- There is sufficient and growing demand for a unified hackathon management platform from organizers, participants, and sponsors.  
- Both technical and non-technical users will find the platform easy enough to use without extensive training.  

#### 1.8.3 Constraint

- As we are doing the system along with our learning our time for project completion may be limited.  
- We also have a short time to finish the platform which can make the platform only with few features.  

### 1.9 Work BreakDown

| Number | Phase | Activity | Day | Deliverable |
| ---: | --- | --- | ---: | --- |
| 1 | Gather Information | Gather stakeholder requirements | 10 | Finalized Project Scope Document |
|  |  | Analyse project need | 15 | Detailed Requirements Document |
|  |  | Conduct feasibility study | 15 | Approved Feasibility Report |
| 2 | Planning | Allocate resources | 15 | Resource Allocation Plan |
|  |  | Estimate timelines | 10 | Project Timeline (Gantt Chart) |
|  |  | Perform risk analysis | 15 | Risk Mitigation Plan |
| 3 | Analysis & Design | Create system architecture | 5 | Technical Architecture Blueprint |
|  |  | Develop use case models | 6 | Use Case Specification |
|  |  | Design UI prototype | 8 | Interactive UI Prototype |
|  |  | Create sequence diagrams | 5 | System Flow Diagrams |
|  |  | Design class diagrams | 4 | Class Structure Documentation |
|  |  | Develop ER diagram | 4 | Database Schema Design |
|  |  | Map activity workflows | 10 | Process Workflow Diagrams |

**Table 1.1: Work breakdown**

#### 1.9.1 Gantt Chart

_(Placeholder for Gantt chart)_

---

## Chapter Two: Requirement Analysis and Specification

### 2.1 Introduction

Requirement analysis is a critical and foundational phase in the system development lifecycle. It involves gathering, interpreting, and defining what the system must accomplish and the conditions under which it must operate. This process ensures that the final solution addresses user needs while staying technically feasible and sustainable. In this chapter, we present a detailed requirement analysis and specification for DevSphere, a decentralized platform aimed at connecting developers, project maintainers, sponsors, reviewers, and judges within a structured, secure, and user-friendly environment.

### 2.2 Current System

The current method of managing open-source projects and hackathon-based competitions is fragmented and decentralized. Developers host their code independently on platforms like GitHub, while sponsors, reviewers, and organizers must use separate communication channels like emails, private forums, and social media to collaborate. There is no unified platform that bridges the collaboration between funding sources, code contributors, and evaluation mechanisms. As a result, finding projects to sponsor, evaluating quality, and managing hackathon competitions becomes tedious, inefficient, and prone to miscommunication.

Participants often suffer from a lack of visibility, and promising projects sometimes fail to reach potential sponsors or mentors. Similarly, sponsors have no centralized place to find verified, up-to-date, high-quality projects to fund or mentor. Reviewers and judges operate manually, often through spreadsheets or offline mechanisms, creating delays and inconsistencies.

DevSphere addresses this fragmentation by creating an organized ecosystem where all stakeholders can efficiently engage, monitor, and collaborate through a single, role-specific interface.

#### 2.2.1 Players of the Existing System

- Developers: Create and manage code repositories but lack a system to showcase their work to sponsors or engage meaningfully with reviewers and maintainers.  
- Project Maintainers: Curate and manage the quality of projects manually. They often have to review pull requests separately and communicate through informal channels.  
- Sponsors: Seek promising projects to fund but face challenges in identifying quality projects or tracking funded project progress.  
- External Reviewers: Attempt to provide feedback on public projects but lack structured workflows, leading to inconsistent or overlooked contributions.  
- System Administrators: Manually maintain the fragmented systems used to manage participants, repositories, and sponsorship agreements.  
- Judges: In hackathon contexts, judges manually review projects without integrated platforms, often relying on inconsistent information.  

### 2.3 Business Rules

- Project Submission: Developers can only submit project repository links (such as GitHub or GitLab). No direct code uploads are allowed.  
- Approval Workflow: Project Maintainers are solely responsible for reviewing, approving, requesting changes, or rejecting project submissions.  
- Role-based Access: Each user must register under a specific role (Developer, Sponsor, Maintainer, Reviewer, Judge, System Admin) and is restricted to actions permitted by that role.  
- Audit Logging: All system activities (submissions, approvals, sponsorships, feedback, judging) are securely logged and cannot be altered.  
- Sponsorship Rules: Sponsorship offers must undergo approval before they become active. Developers must agree to sponsorship terms formally.  
- Feedback Integrity: Reviewers must submit constructive, professional feedback. Spam or abusive comments are grounds for removal.  
- Judging Integrity: Judges must be manually approved and must disclose conflicts of interest. Judges cannot evaluate projects they are affiliated with.  
- Dispute Management: In the event of sponsorship disputes, Account Managers mediate between developers and sponsors.  
- Security Compliance: All interactions must comply with platform-level security policies, including encrypted communication and OAuth authentication.  

### 2.4 Proposed System

DevSphere will provide a robust, role-aware platform that integrates project management, sponsorship handling, project review, and hackathon judging. It will offer clear pathways for each actor to interact, promoting transparency, scalability, and collaboration across the open-source community. Every role will have a customized experience tailored to their expected actions while maintaining global system consistency and security.

#### 2.4.1 Overview

Key features are structured around distinct user roles:

- Developers: Submit/manage projects, link repositories, accept/reject sponsorship offers, and respond to reviewer feedback.  
- Project Maintainers: Handle approvals, monitor quality, manage documentation, and organize hackathons/competitions.  
- Sponsors: Browse verified projects, offer funding, and monitor progress.  
- Reviewers: Provide structured feedback on code and project quality.  
- System Administrators: Oversee user management, system security, sponsorship compliance, and monitor system health.  
- Judges: Score hackathon projects based on criteria such as innovation, functionality, presentation, and impact.  
- Account Managers: Manage sponsorship agreements, resolve disputes, and ensure milestones are met.  

#### 2.4.2 Functional Requirement

The system must allow:

- Users to log in, register, reset passwords, and manage their profiles.  
- Admin to approve/reject organizer and sponsor accounts, view reports, and suspend/ban users.  
- Organizers to create/manage hackathons, define details/deadlines, specify judging criteria, post events to sponsors/participants, chat with sponsors, create accounts for judges/mentors, assign judges/mentors, award certificates, and be reportable to admin.  
- Users to view hackathon events/projects, chat with organizers and team members, register for events, create teams, request to join open teams, approve join requests, submit projects, and view/download certificates.  
- Maintainers to track team/project progress, approve/reject submissions, chat with teams, score projects, and announce winners.  
- Sponsors to select events/projects to sponsor, create/post ads, and pay for ads.  

#### 2.4.3 Non-Functional Requirement

The system should:

- Load quickly and handle many concurrent users without performance degradation.  
- Protect user data and prevent unauthorized access with secure authentication and authorization.  
- Protect against common web vulnerabilities.  
- Provide a clear, intuitive UI that is easy to learn for all roles.  
- Provide helpful documentation and support.  
- Be available 24/7 with minimal downtime.  
- Have robust error handling and recovery.  
- Integrate with external services like GitHub.  

#### 2.4.4 System Model

This section defines system models that visualize and describe how DevSphere operates. Diagrams are referenced as placeholders.

##### 2.4.4.1 Use Case Model

###### 2.4.4.1.1 Actor Description

- Admin  
- Hackathon Organizer/Manager  
- Sponsor  
- Developers/participants  
- Mentor  
- Judge  

###### 2.4.4.1.2 Use Case Diagram

**Figure 2.2: Use Case Diagram** _(placeholder)_

###### 2.4.4.1.3 Use Case Description

_(The original use case descriptions are kept verbatim below, formatted for readability.)_

**UC01 — User Login**  
Actors: Admin, Organizer, Sponsor, Participant, Mentor, Judge  
Precondition: The user must have a valid account with registered credentials (username and password).  
Main Flow: Navigate to login → enter credentials → click Login → system verifies → redirect to dashboard → welcome message.  
Alternative Flow: Invalid credentials → error message and retry prompt.  
Post Condition: The user is logged into the system.  

**UC02 — Approve Organizer’s and Sponsor’s Accounts**  
Actors: Admin  
Precondition: Admin logged in; pending accounts exist.  
Main Flow: Go to Account Approval → view pending list → review → approve/reject → status updated → user notified → confirmation shown.  
Alternative Flow: Request more information.  
Include: UC01  

**UC03 — Manage Own Account/Profile**  
Actors: Admin, Organizer, Sponsor, Participant, Mentor, Judge  
Precondition: Logged in.  
Main Flow: Account tab → Edit Account → update form → Save → validate → update.  
Alternative Flow: Invalid input → error and correction prompt.  
Include: UC01  

**UC04 — Reset Password**  
Actors: Admin, Organizer, Sponsor, Participant, Mentor, Judge  
Precondition: Registered account.  
Main Flow: Forgot Password → enter email → submit → verify email → send reset link → open link → reset form → validate → update password → confirmation.  
Alternative Flow: Email not registered → error.  
Include: UC01  

**UC05 — Register**  
Actors: Organizer, Sponsor, Participant, Mentor, Judge  
Precondition: No existing account.  
Main Flow: Register page → fill form → submit → validate → create account → send email → success message.  
Alternative Flow: Incomplete / email in use → error.  
Include: UC01  

**UC06 — View Report**  
Actors: Admin  
Precondition: Logged in.  
Main Flow: Reports → select type → retrieve data → display → review → download/print.  
Alternative Flow: No data → message.  
Include: UC01  

**UC07 — Suspend/Ban Users**  
Actors: Admin  
Precondition: Admin logged in; users exist.  
Main Flow: User Management → list users → select → Suspend/Ban → confirm → update status → email notification.  
Alternative Flow: Cancel → no changes.  
Include: UC05  

**UC08 — Create Hackathon Event**  
Actors: Admin, Organizer  
Precondition: Logged in; permission to create event.  
Main Flow: Create Event → fill details (name, description, dates, deadlines, location) → define criteria → review → Create → validate → create → notify.  
Alternative Flow: Missing/invalid fields → error prompt.  
Include: UC01  

**UC09 — Post Hackathon Event to Sponsors**  
Actors: Organizer, sponsor  
Precondition: Logged in; event created and ready.  
Main Flow: Manage Events → select event → Post to Sponsors → confirm → notify sponsors → update status → confirmation.  
Alternative Flow: Cancel.  
Include: UC08  

**UC10 — Post Hackathon Event for Participants**  
Actors: Organizer, participant  
Precondition: Logged in; event created and ready.  
Main Flow: Manage Events → select event → Post to Participants → confirm → notify participants → update status → confirmation.  
Alternative Flow: Cancel.  
Include: UC08  

**UC11 — Chat with Sponsor**  
Actors: Organizer, sponsor  
Precondition: Logged in; permission to chat.  
Main Flow: Sponsors → select sponsor → Chat → open chat → send message → receive replies.  
Alternative Flow: Empty message → error prompt.  
Include: UC01  

**UC12 — Create Account for Judges and Mentors**  
Actors: Admin, Organizer, Judge, Mentor  
Precondition: Logged in; permission to create users.  
Main Flow: Manage Users → Create New User → choose role → fill details → submit → validate → create → welcome email.  
Alternative Flow: Incomplete/duplicate email → error.  
Include: UC01  

**UC13 — Assign Judges for Events**  
Actors: Admin, Organizer, Judge  
Precondition: Logged in; judges registered.  
Main Flow: Manage Events → select event → Assign Judges → choose judge(s) → Assign → update → notify judges.  
Alternative Flow: No judges available → message.  
Include: UC01  

**UC14 — Assign Mentors for Teams**  
Actors: Admin, Organizer  
Precondition: Logged in; mentors registered; teams exist.  
Main Flow: Manage Teams → select team → Assign Mentor → choose mentor → Assign → update → notify mentor.  
Alternative Flow: No mentors available → message.  
Include: UC01  

**UC15 — Award Certificate**  
Actors: Organizer, participant  
Precondition: Logged in; event concluded.  
Main Flow: Manage Certificates → select event → Award → select recipients → Generate → generate → email certificates.  
Alternative Flow: No participants available → message.  
Include: UC01  

**UC16 — Report Organizer to Admin**  
Actors: Admin, organizer, sponsor  
Precondition: Logged in; permission.  
Main Flow: Report Organizer → select organizer → fill report → submit → validate → notify admin → confirmation.  
Alternative Flow: Incomplete form → error.  
Include: UC01  

**UC17 — View Hackathon Events**  
Actors: Participant, Organizer, Admin  
Precondition: Logged in (optional for public).  
Main Flow: Hackathon Events → list events → filter → select event → view details → register if applicable.  
Alternative Flow: No events → message.  
Include: UC01  

**UC18 — View Hackathon Projects**  
Actors: Participant, Organizer, Judge, Admin, Mentor  
Precondition: Logged in (optional for public).  
Main Flow: Hackathon Projects → list submissions → filter → view details → feedback/comments if applicable.  
Alternative Flow: No projects → message.  
Include: UC01  

**UC19 — Chat with the Organizer**  
Actors: Sponsor, Organizer  
Precondition: Logged in.  
Main Flow: Chat → select organizer → open chat → send/receive messages.  
Alternative Flow: Organizer unavailable → message.  
Include: UC01  

**UC20 — Select Hackathon Event to Sponsor**  
Actors: Sponsor, Admin  
Precondition: Logged in; permission.  
Main Flow: Sponsorship Opportunities → list events → view details → select tier → proceed → confirm → process → notify sponsor.  
Alternative Flow: No events available → message.  
Include: UC01  

**UC21 — Select Hackathon Projects to Sponsor**  
Actors: Sponsor, Admin  
Precondition: Logged in; permission.  
Main Flow: Sponsorship Opportunities → list projects → view → select tier → confirm → process → notify.  
Alternative Flow: No projects available → message.  
Include: UC01  

**UC22 — Create and Post Ad**  
Actors: Admin, Organizer, Sponsor  
Precondition: Logged in; permission.  
Main Flow: Create Ad → fill form → choose duration → submit → validate → post to landing page → confirmation.  
Alternative Flow: Non-compliant content → error.  
Include: UC01  

**UC23 — Make Payment for Ad**  
Actors: Admin, Organizer, Sponsor  
Precondition: Logged in; ad requires payment.  
Main Flow: Payment section → show ad + total → choose method → enter info → confirm → process payment → confirmation → email receipt.  
Alternative Flow: Payment fails → error + retry.  
Include: UC01  

**UC24 — Report Organizer to Admin**  
Actors: Participant, Admin  
Precondition: Logged in.  
Main Flow: Report Organizer → list organizers → select → fill reason → submit → confirmation + reference → sent to admin.  
Alternative Flow: No organizers → message.  
Include: UC01  

**UC25 — View Certificate & Download**  
Actors: Participant  
Precondition: Logged in; eligible for certificate.  
Main Flow: Certificates → list → view → Download → generate PDF → download → confirmation.  
Alternative Flow: No certificates → message.  
Include: UC01  

**UC26 — View Hackathon Events**  
Actors: Participant, Sponsor  
Precondition: Logged in.  
Main Flow: Hackathon Events → list → view → details (name, date/time, location/link, description, registration, sponsorship info) → register if applicable.  
Alternative Flow: No events → message.  
Include: UC01  

**UC27 — View Hackathon Projects/Teams**  
Actors: Participant, Sponsor, Organizer, Admin  
Precondition: Logged in.  
Main Flow: Hackathon Projects → list → view → details (project, team, description, tech, status) → feedback/connect if applicable.  
Alternative Flow: No projects → message.  
Include: UC01  

**UC28 — Create Team and Add Members**  
Actors: Participant  
Precondition: Logged in; permission to create team.  
Main Flow: Create Team → fill form → Create → confirmation → add members → search → select → Add → invitations sent.  
Alternative Flow: Missing fields → error.  
Include: UC01  

**UC29 — Request to Join (open) teams**  
Actors: Participant  
Precondition: Logged in; open teams exist.  
Main Flow: Open Teams → list → view team → Request to Join → confirm → notify leader → confirmation.  
Alternative Flow: No open teams → message.  
Include: UC01  

**UC30 — Approve Request to Join Team**  
Actors: Team Leader, Participant  
Precondition: Leader logged in; pending requests exist.  
Main Flow: Team Management → view requests → view participant → Approve → confirm → update list → notify participant → confirmation.  
Alternative Flow: No requests → message.  
Include: UC01  

**UC31 — Chat with Team Members**  
Actors: Participant, Sponsor  
Precondition: Logged in; must be team member.  
Main Flow: Team Chat → view members → send message → real-time replies → history.  
Alternative Flow: Not in team → message.  
Include: UC01  

**UC32 — Submit Project**  
Actors: Participant  
Precondition: Logged in; team member; project ready.  
Main Flow: Submit Project → select project → upload files → Submit → validate → success → notify stakeholders.  
Alternative Flow: Missing/invalid fields → error.  
Include: UC01  

**UC33 — Track Progress of Teams/Projects**  
Actors: Participant, Mentor  
Precondition: Logged in; active team projects exist.  
Main Flow: Project Dashboard → list projects → view progress → view contributions → comment/questions → view history.  
Alternative Flow: No active projects → message.  
Include: UC01  

**UC34 — Approve or Reject Project Submissions**  
Actors: Participant, Mentor, Judge  
Precondition: Logged in; permission; pending submissions exist.  
Main Flow: Project Submissions → list pending → review → evaluate → Approve/Reject → if reject add reason → update status → notify submitter → confirmation.  
Alternative Flow: No pending submissions → message.  
Include: UC01  

**UC35 — View Submitted Projects**  
Actors: Participant, Mentor, Sponsor  
Precondition: Logged in.  
Main Flow: Submitted Projects → list → view → view attachments/docs → comments/feedback if applicable.  
Alternative Flow: No submissions → message.  
Include: UC01  

**UC36 — Evaluate and Score Projects**  
Actors: Participant, Judge, Mentor  
Precondition: Logged in; submissions available.  
Main Flow: Project Evaluation → list projects → select → review criteria → assign scores → add comments → submit → confirmation + update status.  
Alternative Flow: No projects → message.  
Include: UC01  

**UC37 — Announce the Winner**  
Actors: Participant, Judge  
Precondition: Logged in; evaluations complete; winner determined.  
Main Flow: Winner Announcement → view scores → identify top → announce → confirm → add message → Announce → notify stakeholders → update status → confirmation.  
Alternative Flow: No evaluated projects → message.  
Include: UC01  

**UC38 — Manage Hackathon Event**  
Actors: Event Organizer  
Precondition: Logged in; permission; event exists.  
Main Flow: Manage Hackathon Event → select event → view details → update → Save Changes → validate → save → notify.  
Alternative Flow: Invalid data → error.  
Include: UC08  

##### 2.4.4.2 Sequence Diagram

Sequence diagram references:

- Figure 2.3: Sequence Diagram participant _(placeholder)_  
- Figure 2.4: Sequence Diagram organizer _(placeholder)_  
- Figure 2.5: Sequence Diagram sponsor _(placeholder)_  

##### 2.4.4.3 Activity Diagram

- Figure 2.6: Activity diagram for organizer _(placeholder)_  
- Figure 2.7: Activity participant _(placeholder)_  
- Figure 2.8: Activity Sponsor Diagram _(placeholder)_  

##### 2.4.4.4 State Chart Diagram

- Figure 2.8: State chart for login _(placeholder)_  
- Figure 2.9: State chart for Approval _(placeholder)_  
- Figure 2.10: State chart for Payment _(placeholder)_  

##### 2.4.4.5 Class Diagram

- Figure 2.11: Class Diagram _(placeholder)_  

##### 2.4.4.6 Data Model

###### 2.4.4.6.1 ER Diagram

- Figure 2.12: ER Diagram _(placeholder)_  

##### 2.4.4.7 User Interface Prototyping

- Figure 2.13: Home Page _(placeholder)_  
- Figure 2.13: Login Page _(placeholder)_  
- Figure 2.13: Login Page for phone _(placeholder)_  
- Figure 2.13: Manager Dashboard _(placeholder)_  

---

## Chapter Three: System Design

### 3.1 Introduction

In this chapter we mainly focus on the concept of system design, which is vital for developing a structured and efficient system that fulfills specific needs and goals. System design involves defining the architecture, components, modules, interfaces, and data necessary to meet defined requirements. The main objective that we explore in this chapter is to plan and design the system to ensure it aligns with user expectations and achieves intended results.

It offers a concise overview of the design objectives and presents the proposed software architecture. Key aspects discussed include subsystem decomposition and detailed database design to optimize data storage, retrieval, and management.

### 3.2 Purpose of the system

The proposed system, DevSphere, is designed to simplify and enhance the hackathon experience for participants, organizers, sponsors, and mentors by providing a centralized, efficient, and interactive platform. The main goal of DevSphere is to provide a seamless, user-friendly, and scalable platform that facilitates hackathon discovery, management, and participation while fostering innovation, collaboration, and long-term engagement among developers, organizers, and sponsors.

DevSphere serves multiple key purposes to transform the hackathon ecosystem. First, it enables centralized hackathon discovery, allowing participants to easily find events that match their skills, interests, and location through searchable filters and personalized recommendations, solving the problem of fragmented event listings and missed opportunities. Second, it offers streamlined event management by providing organizers with automated tools for participant registrations, team formation and matching, and project submissions and judging, significantly reducing administrative burdens and improving efficiency.

Moreover, DevSphere plays a crucial role in encouraging innovation and skill development by supporting creative problem-solving under time constraints and helping participants learn new technologies, improve teamwork, and gain industry exposure.

The system directly addresses major challenges in the current hackathon landscape. It solves the lack of a unified platform for hackathon discovery with a centralized hub featuring smart filtering, tackles inefficient registration and team formation through automated management tools, improves poor sponsor-participant engagement with integrated networking and recruitment features, and overcomes limited mentorship.

By fulfilling its purpose, DevSphere is expected to deliver significant outcomes, including increased participation rates due to easier event discovery, improved organizer efficiency through automated workflows, enhanced sponsor engagement with better talent and project visibility, higher hackathon success rates via structured mentorship and processes, and long-term innovation encouragement through sustained post-event support.

### 3.3 Design Goals

Core design objectives:

1. Maximize usability  
2. Optimize performance  
3. Ensure data security and privacy  
4. Enhance scalability  
5. Guarantee reliability  
6. Ensure maintainability  
7. Foster interoperability  

### 3.4 Current Software Architecture

The current landscape of hackathon management systems relies on fragmented solutions that combine multiple standalone tools, each addressing only specific aspects of the hackathon lifecycle. These fragmented systems can lead to inefficiencies, as organizers must navigate multiple interfaces and transfer data manually between tools. Common challenges include inconsistent data formats, difficulty in tracking participant engagement, and limited visibility into overall event performance.

DevSphere aims to streamline this process by offering an all-in-one platform that integrates event management, participant registration, team collaboration, and feedback collection. By centralizing these functions, DevSphere enhances user experience and provides organizers with a holistic view of their events.

### 3.5 Proposed Software Architecture

The proposed software architecture for DevSphere is a modular, microservices-based design that centralizes all aspects of hackathon management within a single platform. Each component, such as event registration, participant management, and collaboration tools, operates as an independent service while communicating through well-defined APIs. This architecture allows for scalability, flexibility, and easier integration of new features, ensuring that the system can adapt to evolving user needs.

#### 3.5.1 Subsystem Decomposition

Key subsystems:

1. User Management Subsystem  
2. Hackathon Management Subsystem  
3. Sponsor Management Subsystem  
4. Participant Management Subsystem  
5. Judging & Evaluation Subsystem  
6. Notification & Messaging Subsystem  
7. Payment Subsystem  
8. Database Subsystem  

#### 3.5.2 Component Diagram

**Figure 2.14: Component diagram** _(placeholder)_

#### 3.5.3 Deployment Diagram

**Figure 2.15: Deployment diagram** _(placeholder)_

#### 3.5.4 Persistent Data Management

Persistent data is stored in MySQL. MySQL provides integrity constraints, transaction support, and complex query capabilities. ACID compliance ensures reliable execution of transactions.

#### 3.5.5 Detailed Database Design

##### 3.5.5.1 Relational Table

**Table 2.39: users**

| Field | Type | Constraints |
| --- | --- | --- |
| user_id | UUID | Primary Key |
| full_name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(100) | UNIQUE, NOT NULL |
| password | VARCHAR(255) | NOT NULL |
| role | ENUM | ('organizer', 'mentor', 'judge', 'sponsor', 'participant') |
| bio | TEXT | NULL |
| gender | ENUM | ('male', 'female', 'other') |
| profile_picture | VARCHAR(255) | NULL |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| update_at | TIMESTAMP | ON UPDATE CURRENT_TIMESTAMP |

**Table 2.41: mentors**

| Field | Type | Constraints |
| --- | --- | --- |
| mentor_id | UUID | Primary key |
| user_id | UUID | Foreign key → users.user_id |

**Table 2.42: participants**

| Field | Type | Constraints |
| --- | --- | --- |
| partcipant_id | UUID | Primary key |
| user_id | UUID | Foreign key → users.user_id |
| event_id | UUID | Foreign key → events.event_id |

**Table 2.43: teams**

| Field | Type | Constraints |
| --- | --- | --- |
| team_id | UUID | Primary Key |
| team_name | VARCHAR(100) | NOT NULL |
| project_id | UUID | Foreign key → projects.project_id |
| event_id | UUID | Foreign key → events.event_id |

**Table 2.44: team_members**

| Field | Type | Constraints |
| --- | --- | --- |
| team_id | UUID | Foreign key → teams.team_id |
| participant_id | UUID | FK → participants.partcipant_id |
| (team_id, participant_id) |  | Primary Key |

**Table 2.45: projects**

| Field | Type | Constraints |
| --- | --- | --- |
| project_id | UUID | Primary key |
| title | VARCHAR(150) | NOT NULL |
| description | TEXT | NOT NULL |
| tech_stack | VARCHAR(200) | NULL |
| submission_link | VARCHAR(255) | NULL |
| score | DECIMAL(5,2) | DEFAULT 0.00 |

**Table 2.46: judges**

| Field | Type | Constraints |
| --- | --- | --- |
| judge_id | UUID | Primary Key |
| user_id | UUID | FK → users.user_id |

**Table 2.47: judgings**

| Field | Type | Constraints |
| --- | --- | --- |
| judge_id | UUID | FK → judges.judge_id |
| project_id | UUID | FK → projects.project_id |
| score | DECIMAL(5,2) | NOT NULL |
| comments | TEXT | NULL |
| (judge_id, project_id) |  | Primary key |

**Table 2.48: sponsors**

| Field | Type | Constraints |
| --- | --- | --- |
| sponsor_id | UUID | Primary Key |
| user_id | UUID | FK → users.user_id |

**Table 2.49: sponsorship**

| Field | Type | Constraints |
| --- | --- | --- |
| sponsor_id | UUID | FK → sponsors.sponsor_id |
| event_id | UUID | FK → events.event_id |
| amount | DECIMAL(10,2) | NOT NULL |
| (sponsor_id, event_id) |  | Primary Key |

**Table 2.50: certificates**

| Field | Type | Constraints |
| --- | --- | --- |
| certificate_id | UUID | Primary Key |
| user_id | UUID | FK → users.user_id |
| event_id | UUID | FK → events.event_id |
| type | ENUM | ('participation', 'winner', 'mentor', 'judge') |
| issued_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

##### 3.5.5.2 Database Normalization

_(Text kept as provided; diagram placeholders referenced.)_

**Figure 2.16: Database Normalization** _(placeholder)_

##### 3.5.5.3 Extended Entity Relation Diagram

**Figure 2.17: Extended Entity Relation Diagram** _(placeholder)_

##### 3.5.5.4 OO-Relational mapping

**Figure 2.18: OO-Relational mapping** _(placeholder)_

### 3.5.6 Access Control and Security

DevSphere uses RBAC, encrypted communication, authentication/authorization, data minimization, and monitoring/auditing. Sensitive information is encrypted in transit and at rest.

### 3.5.7 Global Software Control

DevSphere uses request validation, modular subsystem synchronization, an event-driven architecture, message queues for async processing, and data consistency mechanisms.

### 3.5.8 Boundary Condition

This includes startup behavior (service initialization + health checks), graceful shutdown behavior, robust error handling, and extreme condition handling (load balancing, message queues, retry logic for network failures).

---

## Chapter Four: Conclusion and Recommendations

### 4.1 Conclusion

DevSphere represents a transformative approach to the hackathon experience, addressing challenges faced by participants, organizers, sponsors, and mentors. By creating a centralized platform, DevSphere enhances the visibility of hackathons, streamlines registration and team formation, and creates meaningful connections among stakeholders.

The platform's design emphasizes usability, security, and scalability, ensuring that it meets the diverse needs of its users. DevSphere not only encourages innovation but also supports the development of essential skills for participants.

Furthermore, by integrating sponsors into the hackathon ecosystem, DevSphere facilitates greater engagement between talented developers and potential employers, bridging the gap between creativity and opportunity. DevSphere aims to redefine how hackathons are organized and experienced, fostering a collaborative environment that inspires creativity and drives technological advancements.

### 4.2 Recommendations

- Continuously improve UI/UX by regularly gathering feedback.  
- Expand resources (tutorials, best practices, case studies).  
- Encourage organizers to explore a wider range of themes and challenges (social impact, sustainability, emerging tech).  

---

## References

- Hackathon Guide. (2022). "What is a Hackathon?" Retrieved from Hackathon Guide  
- IEEE. (2021). "The Impact of Hackathons on Software Development."  
- ALX. (2023). "The Impact of Hackathons on Learning and Innovation."  
- St. Mary’s University. (2022). "Hackathons as a Tool for Student Engagement and Learning."  
- BITS Pilani. (2023). "Hackathons: Fostering Innovation and Collaboration."  
- Khalil, O. (2021). "The Hackathon Experience: A Comprehensive Overview." Journal of Innovation Management.  
- Schmidt, S., & Kauffmann, P. (2020). "Hackathons as a Tool for Innovation." International Journal of Business and Management.  

---

## Appendix: Interview

### For Organizers

- What measures do you implement to ensure a safe and inclusive environment for all participants?  
- What steps do you take to ensure that a hackathon runs smoothly from start to finish?  
- What strategies do you use to attract sponsors and secure funding for the event?  
- How do you currently evaluate the success of your events?  
- What criteria do you consider when selecting judges for the hackathon?  

### For Participants

- What challenges do you face when organizing or participating in hackathons?  
- What do you hope to achieve by participating in a hackathon?  
- How do you balance creativity with time constraints during the event?  
- What resources do you find most helpful during a hackathon?  
- How do you approach project presentation to ensure your team stands out?  

### For Sponsors

- What do you look for in hackathon projects when considering sponsorship?  
- How do you determine the value of sponsoring a particular hackathon?  
- What benefits do you hope to gain from your sponsorship?  
- How do you engage with participants during the event to identify potential talent?  
- What kind of support do you offer to teams beyond financial sponsorship?  

### For Judges

- What criteria do you use to evaluate projects during a hackathon?  
- How do you ensure that your evaluations are fair and unbiased?  
- What common strengths and weaknesses do you observe in hackathon projects?  
- What advice would you give participants to improve their chances of winning?  
- What aspects of a project presentation do you find most compelling?  

### For Mentors

- How do you assess the needs of teams you are mentoring?  
- What strategies do you use to provide constructive feedback?  
- How do you encourage creativity and innovation among the teams you mentor?  
- What challenges do you face when mentoring participants with varying skill levels?  
- What is the most rewarding aspect of mentoring at hackathons?  

---

## Chapter Four: Implementation

This chapter details the technical execution and practical implementation of the DevSphere hackathon management platform. It shows the systematic process of transforming conceptual designs and specifications into a fully operational software system. This phase ensures all system components integrate seamlessly and perform reliably according to defined requirements.

### 4.1 Development Tools

#### 4.1.1 Server Architecture

##### 4.1.1.1 Server Setup and Configuration

DevSphere uses a modern container-based system where different parts of the application run in separate containers. We use Docker and Docker Compose to manage these containers. This approach provides isolation between services, scalability, and simplified dependency management.

Docker Container Structure (development):

- Frontend Container (React 19 + Vite): Port 5173 (dev) / 80 (prod), base image node:18-alpine  
- Backend Container (Laravel 12 + PHP 8.2): Port 8000, base image php:8.2-fpm  
- Database Container (MySQL 8.0): Port 3306, base image mysql:8.0  
- Cache Container (Redis 7): Port 6379, base image redis:7-alpine  

Production environment includes:

- Nginx Container (Web Server): Port 80/443, base image nginx:alpine, serves React static files and reverse proxies API requests.  

#### 4.1.2 Database

DevSphere uses MySQL 8.0 as its core database system within the Docker container environment. This database stores and organizes all platform data including user information, hackathon details, team compositions, project submissions, and judging evaluations.

MySQL provides ACID compliance and supports concurrent operations during peak activity (registrations and submissions). Redis is used alongside MySQL for caching frequently accessed data.

_(Placeholder: Database image can be added.)_

##### 4.1.2.1 Data Storage and Retrieval

- Data Storage: User actions store data into tables with foreign keys; files are stored in storage directories with metadata recorded in DB.  
- Data Retrieval: Optimized joins/filters/aggregates; caching for frequently accessed data.  
- Performance: Indexing, connection pooling, and transaction management.  

##### 4.1.2.2 MVC Design Pattern Implementation

Models:

- User, Hackathon, Team, Submission, Rating, Certificate  

Views:

- API-centric JSON responses consumed by React.  

Controllers:

- HackathonController, TeamController, SubmissionController, RatingController, AuthController  

##### 4.1.2.3 Back End

Laravel 12 + PHP 8.2 backend handles business logic, DB interactions, and API communications.

Key components:

- MVC architecture, Eloquent ORM, Artisan CLI, service container  
- RESTful, versioned API (`/api/v1/`) with validation and status codes  
- Authentication: Laravel Sanctum, Google OAuth integration  
- Authorization: Spatie permissions (RBAC)  
- Payments: Chapa integration  
- Real-time chat: Stream Chat PHP SDK  
- File management: uploads, validation, downloads  

#### 4.1.3 API Development

DevSphere uses RESTful API architecture between React frontend and Laravel backend.

Example endpoints (as provided):

Hackathon:

- GET /hackathons  
- GET /hackathons/{id}  
- POST /hackathons  
- PUT /hackathons/{id}  
- DELETE /hackathons/{id}  
- GET /organizer/hackathons  
- GET /hackathons/for-sponsors  
- POST /hackathons/{id}/calculate-winners  

Submissions:

- GET /hackathons/{id}/submissions  
- POST /teams/{id}/submissions  
- GET /submissions/{id}  
- PUT /submissions/{id}  
- GET /submissions/{id}/download  

Teams:

- GET /hackathons/{id}/teams  
- POST /hackathons/{id}/teams  
- GET /teams/{id}  
- POST /teams/{id}/join  
- POST /teams/{id}/leave  
- POST /teams/{id}/lock  
- POST /teams/{id}/unlock  
- POST /teams/{id}/transfer-leadership  
- POST /teams/{id}/kick-member  

#### 4.1.4 Database Interactions (CRUD Operations, Data Handling)

CRUD examples included for users, hackathons, teams, submissions, and ratings, plus validation, transaction management, and integrity constraints.

#### 4.1.5 ORM (Object-Relational Mapping)

DevSphere uses Laravel Eloquent ORM with models mapped to tables, fluent query building, relationship loading, and transaction support.

#### 4.1.6 Authentication and Authorization Mechanisms

- Authentication: Email/password + Google OAuth via Sanctum token auth  
- Authorization: Spatie permissions RBAC with six roles  

#### 4.1.7 Session, Tokens, Cookies

Hybrid session/token management using Sanctum for API auth and web sessions for browser interactions. Sessions expire after 120 minutes of inactivity.

#### 4.1.8 Security

Multi-layer security: encrypted passwords, RBAC, secure tokens, protected sessions.

#### 4.1.9 Special Algorithms

- Winner calculation algorithm (multi-criteria scoring, averages, ranking, tie-breaking)  
- Search and filtering algorithms (status, timelines, type, sponsor requirement matching)  
- Judging assignment algorithm (load balancing, conflict avoidance)  
- Team formation algorithm (capacity checks, deadline validation, conflict detection, duplication prevention)  

#### 4.1.10 Third Party API Integration

- Stream Chat API (real-time messaging + notifications)  
- GitHub API (repository URL validation and display)  
- Google OAuth API (social login)  
- Resend Email API (event-driven email automation)  

#### 4.1.11 Payment Service

Chapa Payment API integration for sponsor advertisement payments, webhooks, and audit logging.

#### 4.1.12 Email

Event-driven email system (11 email types) powered by Resend.

#### 4.1.13 Front End

React 19 + Vite + TailwindCSS + Zustand frontend with role-based routing, protected routes, validation (React Hook Form + Yup), Stream Chat React, file uploads, persistence, toast notifications, skeleton loaders, and responsive UI.

##### 4.1.14.1 Some frontend tasks

- Filtering: type/status/organizer/sponsor requirements/deadlines  
- Frontend security: token auth, protected routes, validation, sanitization  
- Routing: role-based routing and protected paths  
- Responsiveness: TailwindCSS responsive layouts  
- API integration: Axios → Laravel endpoints (JSON)  

### 4.2 Prototype of the System

_(Placeholder for prototype screenshots/figures.)_
