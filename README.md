<div align="center">

<img src="logo.png" alt="SmileBot logo" width="180" />

# 🦷 SmileBot — AI Chatbot for GentleCare Dental Clinic

**An open-source, end-to-end Business Analysis case study: from problem statement to prototype**

<a href="https://kbfame1800-spec.github.io/dental-chatbot-demo/">
  <img src="https://img.shields.io/badge/🚀%20TRY%20THE%20LIVE%20DEMO-SmileBot%20Chatbot-2ea44f?style=for-the-badge&logoColor=white" alt="Try the live demo" height="48" />
</a>

![Project Type](https://img.shields.io/badge/Type-Business%20Analysis%20Case%20Study-blue?style=flat-square)
![Prototype](https://img.shields.io/badge/Prototype-Voiceflow-6f42c1?style=flat-square)
![Docs](https://img.shields.io/badge/Docs-BRD%20%7C%20SRS%20%7C%20Use%20Cases-orange?style=flat-square)
![Open Source](https://img.shields.io/badge/Open%20Source-Contributions%20Welcome-brightgreen?style=flat-square)

[**Live Demo**](https://kbfame1800-spec.github.io/dental-chatbot-demo/) · [**Documentation**](docs/) · [**Diagrams**](images/) · [**Contributors**](#-contributors)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Solution: What SmileBot Does](#-solution-what-smilebot-does)
- [Live Demo](#-live-demo)
- [Skills Demonstrated](#-skills-demonstrated)
- [Project Deliverables](#-project-deliverables)
- [Process & Design Diagrams](#-process--design-diagrams)
- [Tools & Technologies](#-tools--technologies)
- [Repository Structure](#-repository-structure)
- [How to Navigate This Project](#-how-to-navigate-this-project)
- [Contributors](#-contributors)
- [Contributing](#-contributing)

---

## 📌 Overview

**SmileBot** is an AI-powered chatbot concept designed for **GentleCare Dental Clinic**. It automates routine patient interactions — such as answering questions and managing appointments — so that front-desk staff can focus on in-clinic care.

This repository is a complete **Business Analyst (BA) case study**, built from scratch. It documents how a BA would take a real-world operational problem and deliver a structured, stakeholder-ready solution: gathering requirements, modeling processes, writing formal specifications, and validating the idea with a working prototype.

---

## 🎯 Business Problem

Dental clinic receptionists spend a large share of their day handling repetitive requests — clinic hours, location, services, and appointment changes — by phone and in person. This creates:

- Heavy, repetitive workload for front-desk staff
- Limited patient access to information outside working hours
- Inefficient manual booking, rescheduling, and cancellation handling

The full analysis is available in the [Problem Statement](docs/Problem_Statement.md).

---

## 🧠 Solution: What SmileBot Does

| Capability | Description |
|---|---|
| **Clinic information** | Provides clinic timings, address, and services |
| **FAQ support** | Answers common patient questions instantly |
| **Appointment booking** | Guides patients through booking a new appointment |
| **Rescheduling** | Lets patients move an existing appointment |
| **Cancellation** | Lets patients cancel an appointment |
| **Dental care tips** | Offers basic dental care suggestions |

**Expected business value:** reduced receptionist workload and improved patient engagement.

---

## 🚀 Live Demo

<div align="center">

### 👉 [**Open SmileBot Live Demo**](https://kbfame1800-spec.github.io/dental-chatbot-demo/) 👈

`https://kbfame1800-spec.github.io/dental-chatbot-demo/`

</div>

The demo was built with **Voiceflow** and simulates a real dental clinic chatbot conversation.

**Try asking SmileBot:**

- *"What are your clinic timings?"*
- *"I'd like to book an appointment."*
- *"Can I reschedule my appointment?"*
- *"How do I take care of my teeth?"*

> 💡 The demo link is also stored in [`prototype/`](prototype/) alongside the supporting prototype files.

---

## 🧰 Skills Demonstrated

| Area | Evidence in this repository |
|---|---|
| Requirement gathering | Problem Statement, BRD, Functional & Non-Functional Requirements |
| Stakeholder analysis | Stakeholder Analysis document |
| Formal documentation | Business Requirements Document (BRD), Software Requirements Specification (SRS) |
| Process modeling | AS-IS and TO-BE workflows, high-level business process flow |
| Use case design | Use Case Document |
| Agile artifacts | User stories with acceptance criteria |
| Visual modeling | Process flow diagrams and wireframes |
| Prototyping | Voiceflow chatbot demo |
| Communication | Structured, linked documentation for technical and business audiences |

---

## 📁 Project Deliverables

All Business Analysis documents are in the [`/docs`](docs/) folder.

| # | Deliverable | Purpose |
|---|---|---|
| 1 | [Problem Statement](docs/Problem_Statement.md) | Defines the business problem and the opportunity |
| 2 | [Stakeholder Analysis](docs/stakeholder_analysis.md) | Identifies stakeholders, their interests, and influence |
| 3 | [Business Requirements Document (BRD)](docs/BRD_GentleCare_SmileBot.md) | Captures business goals, scope, and requirements |
| 4 | [Functional Requirements](docs/functional_requirements.md) | Describes what the system must do |
| 5 | [Functional + Non-Functional Requirements](docs/functional_and_nonfunctional_requirements.md) | Adds performance, security, and usability expectations |
| 6 | [Software Requirements Specification (SRS)](docs/SRS-GentleCare-Chatbot.md) | Formal, detailed system specification |
| 7 | [AS-IS & TO-BE Process Documentation](docs/AS-IS_TO-BE_Process.md) | Compares the current process with the improved one |
| 8 | [Use Case Document](docs/use_case_document.md) | Actor–system interactions and scenarios |
| 9a | [User Stories with Acceptance Criteria](docs/User_Stories_with_Acceptance_Criteria.md) | Detailed agile stories with testable criteria |
| 9b | [Simple User Story List](docs/user-stories.md) | Quick-reference story backlog |
| 10 | [System Workflow](09_System_Workflow/) | Step-by-step description of how the system behaves |
| 11 | [Wireframes Description](docs/Wireframes_Description.md) | Descriptions of the chatbot interface screens |

---

## 🖼️ Process & Design Diagrams

Diagrams were created in **draw.io** and are stored in the [`/images`](images/) folder.

### AS-IS vs. TO-BE

<div align="center">

**Current (AS-IS) Workflow**

<img src="images/current_flow.drawio.png" alt="AS-IS workflow" width="720" />

<br/>

**Improved (TO-BE) Workflow**

<img src="images/TO-BE_flow.drawio.png" alt="TO-BE workflow" width="720" />

</div>

### All Diagrams

- [High-Level Business Process Flow](images/high_level_business_process_flow.drawio.png)
- [Current AS-IS Workflow](images/current_flow.drawio.png)
- [TO-BE Improved Workflow](images/TO-BE_flow.drawio.png)
- [Booking Appointment Flow](images/Book_Appointmnt_Flow.drawio.png)
- [Rescheduling Flow](images/Reschedule.drawio.png)
- [FAQ Flow](images/FAQs.drawio.png)
- [Wireframe — Main Screen](images/Main_Screen_Frame.drawio.png)
- [System Workflow Diagram](images/workflow_Diagram.drawio.png)

---

## 🛠️ Tools & Technologies

| Purpose | Tool |
|---|---|
| Chatbot prototype | Voiceflow |
| Prototype hosting | GitHub Pages |
| Diagramming & wireframes | draw.io (diagrams.net) |
| Documentation | Markdown |
| Version control | Git & GitHub |

---

## 🗂️ Repository Structure

```text
smilebot-business-analyst/
│
├── docs/                     # BA documentation
│   ├── Problem_Statement.md
│   ├── stakeholder_analysis.md
│   ├── BRD_GentleCare_SmileBot.md
│   ├── functional_requirements.md
│   ├── functional_and_nonfunctional_requirements.md
│   ├── SRS-GentleCare-Chatbot.md
│   ├── AS-IS_TO-BE_Process.md
│   ├── use_case_document.md
│   ├── User_Stories_with_Acceptance_Criteria.md
│   ├── user-stories.md
│   └── Wireframes_Description.md
│
├── 09_System_Workflow/       # System workflow description
├── images/                   # Process flows, workflows, and wireframes
├── prototype/                # Prototype files and live demo link
├── logo.png                  # Project logo
└── README.md
```

---

## 🧭 How to Navigate This Project

Recommended reading order for reviewers and recruiters:

1. **Try the [live demo](https://kbfame1800-spec.github.io/dental-chatbot-demo/)** to see the end result.
2. Read the **[Problem Statement](docs/Problem_Statement.md)** for the business context.
3. Review the **[BRD](docs/BRD_GentleCare_SmileBot.md)** and **[Stakeholder Analysis](docs/stakeholder_analysis.md)**.
4. Compare the **AS-IS and TO-BE** flows to see the improvement.
5. Dive into the **[SRS](docs/SRS-GentleCare-Chatbot.md)**, **[Use Cases](docs/use_case_document.md)**, and **[User Stories](docs/User_Stories_with_Acceptance_Criteria.md)** for detailed specifications.

---

## 👥 Contributors

This is an **open-source** project built collaboratively by:

<table>
  <tr>
    <td align="center" width="260">
      <a href="https://github.com/onkartanpure3-ds">
        <img src="https://github.com/onkartanpure3-ds.png?size=100" width="100" alt="Onkar Tanpure" /><br />
        <b>Onkar Tanpure</b>
      </a><br />
      Contributor<br />
      <sub>GitHub: <a href="https://github.com/onkartanpure3-ds">@onkartanpure3-ds</a></sub>
    </td>
    <td align="center" width="260">
      <a href="https://github.com/kbfame1800-spec">
        <img src="https://github.com/kbfame1800-spec.png?size=100" width="100" alt="Kirti Bhalla" /><br />
        <b>Kirti Bhalla</b>
      </a><br />
      Business Analyst — AI &amp; Automation Projects<br />
      <sub>GitHub: <a href="https://github.com/kbfame1800-spec">@kbfame1800-spec</a></sub>
    </td>
  </tr>
</table>

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. **Fork** this repository
2. Create a feature branch: `git checkout -b feature/your-improvement`
3. Commit your changes: `git commit -m "Add: short description of change"`
4. Push to your branch: `git push origin feature/your-improvement`
5. Open a **Pull Request**

You can also open an [issue](https://github.com/onkartanpure3-ds/smilebot-business-analyst/issues) to suggest new requirements, flows, or documentation fixes.

---

<div align="center">

⭐ If you find this case study useful, consider giving the repository a star.

</div>
