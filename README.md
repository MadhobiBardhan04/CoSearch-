

## Website Description
The CoSearch is a global, web-based application platform for university students and researchers from various academic disciplines. It provides a centralized platform where individuals and research teams can store and manage their research methodologies, experiments, datasets, carbon emission records, and research papers. Users can discover research resources, find potential collaborators, and access research and career opportunities. Researchers can work independently or invite others to contribute to shared research projects. The platform aims to promote interdisciplinary collaboration, knowledge sharing, and sustainable research practices worldwide.

## Requirements

### 1. Goal

The goal of this project is to develop a centralized, web-based research management and collaboration platform where students and researchers from various academic disciplines can manage research activities, share knowledge, and discover collaboration opportunities.

### 2. Objectives

- Manage research projects, methodologies, experiments, datasets, and papers in one platform.
- Encourage collaboration across different academic disciplines.
- Track energy consumption and carbon emissions.
- Provide AI-powered research assistance and recommendations.
- Ensure data security and privacy.
- Provide a modern and user-friendly interface.

## Tools & Technologies Used

In this website, all user interfaces, dashboards, research workspaces, navigation layouts, and visual components are designed to provide a modern, organized, and user-friendly experience for students and researchers across different academic disciplines.

- **Frontend:** React and Javascript
- **Backend:** Laravel (PHP) REST API
- **Database:** PostgreSQL
- **Rendering Method:** Client-Side Rendering (CSR)
- **Authentication:** JWT
- **AI:** Google Gemini AI
- **Database Design:** Draw.io
- **UI/UX Design:** Figma
- **Version Control:** Git and GitHub
- **IDE:** Visual Studio Code
- **Platform:** Web Application



## Functionalities

#### 1. User Management

- User registration and login.
- Managing academic profiles, skills, and research interests.
- Searching and connecting with other researchers.

#### 2. Research Project Management

- Creating, editing, and deleting research projects.
- Creating research teams and inviting members.
- Assigning tasks and tracking project progress.
- Managing project visibility.

#### 3. Research Resource Management

- Uploading and managing research papers and documents.
- Managing citations, authors, and research reviews.

#### 4. Administrative Module

- Monitoring research projects and platform activities.
- Moderating research posts, papers, and discussions.
- Managing research opportunities.
- Monitoring system security and database integrity.
- Maintaining overall platform functionality.

#### 5. AI-Powered Research Assistance

- Summarizing research papers.
- Recommending relevant papers and methodologies.
- Generating carbon emission reports.
- Calculating estimated CO₂ emissions.

## Core Features

CoSearch aims to provide essential features that support efficient research management, academic collaboration, and knowledge sharing across different academic disciplines.

- **Centralized Research Management:** Organizes research projects, documents, methodologies, and datasets in one platform.
- **Collaborative Workspace:** Enables researchers to work together and share research resources.
- **Academic Networking:** Connects researchers based on their skills, interests, and academic fields.
- **Research Opportunities:** Allows users to discover and contribute to research projects and individual tasks.
- **AI-Powered Assistance:** Supports paper summarization and intelligent recommendations.
- **Carbon Emission Tracking:** Supports optional carbon footprint estimation for sustainable research practices.
- **Integrated Communication:** Enables direct messaging, discussion threads, and collaboration requests.
- **Administrative Control:** Supports user management, content moderation, and system monitoring.
- **Data Security and Privacy:** Protects research information through authentication and access control.
- **Normalized Database Design:** Ensures data consistency and minimizes redundancy.
- **Scalable Design:** Supports future expansion of features and functionalities.

## CRUD Operations

| Data | Create | Read | Update | Delete |
| --- | --- | --- | --- | --- |
| Profile | Register | View | Edit skills and interests | Remove account |
| Project, milestone, task | Add | View | Edit, assign, change status | Remove |
| Paper | Upload | Read, search | Edit details | Withdraw |
| Job or micro-task | Post | Filter, search | Edit, close | Remove |
| Application | Apply | View | Accept, reject | Withdraw |
| Algorithm | Add | Rank, compare | Edit results | Remove |

## API Endpoints



### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/register` | Create an account |
| `POST` | `/api/login` | Log in |
| `POST` | `/api/logout` | Log out |

### Profiles

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/users` | List and search users |
| `GET` | `/api/users/{id}` | View a profile |
| `PUT` | `/api/profile` | Update your profile |

### Projects and Workspace

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` `POST` | `/api/projects` | List or create projects |
| `PUT` `DELETE` | `/api/projects/{id}` | Update or delete a project |
| `GET` `POST` | `/api/projects/{id}/tasks` | List or add tasks |
| `GET` `POST` | `/api/projects/{id}/milestones` | List or add milestones |
| `GET` `POST` | `/api/projects/{id}/drafts` | List or upload drafts |
| `GET` `POST` | `/api/projects/{id}/messages` | Read or send chat messages |

### Papers and Collaboration

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` `POST` | `/api/papers` | List or upload papers |
| `GET` `PUT` `DELETE` | `/api/papers/{id}` | View, update or withdraw a paper |
| `POST` | `/api/papers/{id}/apply` | Apply to collaborate |
| `PUT` | `/api/applications/{id}` | Accept or reject an application |

### Jobs and Micro-tasks

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` `POST` | `/api/jobs` | List or post jobs and tasks |
| `POST` | `/api/jobs/{id}/apply` | Apply for a job or task |

### Algorithms and Carbon Estimates

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` `POST` | `/api/algorithms` | List or add algorithms |
| `POST` | `/api/carbon/estimate` | Estimate carbon emissions |

### AI Features

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/papers/{id}/summary` | Summarize a paper |
| `POST` | `/api/ideas` | Submit a research idea |
| `GET` | `/api/ideas/{id}/matches` | Find matching collaborators |

## Milestones 

**Milestone 1:** Login, profiles and workspace

**Milestone 2:** Paper uploads, Collaboration, Jobs

**Milestone 3:** Carbon calculator, AI features


## Mock UI Design

The mock user interface of CoSearch is designed using Figma to represent the website's layout, navigation, and core functionalities.

- **Design Tool:** Figma
- **Design Link:** https://www.figma.com/design/G9Coo7LEiAS7BGHiHyxbOd/CoSearch?node-id=1-2&t=RJUUDTxUC8vdl2Lh-1

<img width="750" height="1600" alt="FrontPage" src="https://github.com/user-attachments/assets/ba65b61f-fa26-47ff-a5db-deb395e5773e" />

## How to Run the Project

Instructions will be provided after the implementation of the project.

## Project Contribution

- Madhobi Bardhan
- Nafisa Islam
- Ayesha Binte Habib
- Nishat Tasnim
