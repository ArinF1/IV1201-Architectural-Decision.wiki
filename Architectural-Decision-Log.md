# Iteration 1

**AD-00:** Project Version Selection

Date: Week 2

Decision:
We will implement Version 2: Client-Side Rendering with a Monolithic Architecture.

Rationale:
We did research on the topic and learned that it is a highly relevant skill, and has real world implementation.


**AD-01:** Development Tools & Environment

Date: Week 2

Decision: 
We decided to use Github as our version control, VS Code will be the IDE used throughout the project, Astah will be our System design tool for the architecture.

Rationale: 
These are tools we are familiar with, and also recommended by the course.

**AD-02:** Team Collaboration & Remote Work

Date: Week 2

Decision: 
We have decided to work remotely unless otherwise necessary to meet, Discord will be our main communication tool.

Rationale: 
The group is familiar with the tool, and remote work simplifies time adjustments and meetings. 

**AD-03:** Tech Stack

Date: Week 2

Decision: 
We've decided with Node.js/Express for the backend and React for the frontend.

Rationale: 
It matches the description and course sample from version 2. The team also has relevant experience in these, and allows for more time focusing on the actual architecture, rather then learning new frameworks.

**AD-04:** Data Persistence

Date: Week 2

Decision: 
Decided for PostgreSQL database through Sequelize as the Object Relational Mapping (ORM)

Rationale:
The recruitment system requires relational data and sequelize simplifies database interactions.

**AD-05:** API Style

Date: Week 2

Decision:
We decided for REST API using JSON for data exchange.

Rationale: 
It is a Industry standard, necessary for handling Cross-Origin Requests (CORS) between frontend and backend, and also the team is familiar with this from previous works.

**AD-06:** Architectural Layering

Date: Week 2

Decision: 
We decided follow the structure layout provided from the course literature, wherein it will be  a 4-layer Architecture: View, Controller, Model, Integration layers.

Rationale:
It follows the standard architectural pattern provided by the course, ensures low coupling, and is familiar to the team from previous works.

**AD-07:** Git Usage & Integration Strategy

Date: Week 2

Decision: 
We decided to use git branches for development and changes are integrated through pull requests to the main branch. Furthermore, code from different group members is merged and tested together in the shared repository.

Rationale: This supports frequent integration as required by the course and ensures that all group members contribute more or less equally to the codebase.

**AD-08**: Decision-Making Process 

Date: Week 2 

Decision:
All architectural and technical decisions are made collaboratively within the group. Decisions are discussed during meetings and documented as AD:s on the GitHub Wiki.

Rationale: This will keep teammates informed, and avoids communication complications

**AD-09**: Cloud Hosting Platform

Date: Week 2 

Decision:
Heroku was agreed upon as the cloud host.

Rationale:
It's displayed in the lectures which shows that it is viable and even recommended, it integrates well with Github, supports JavaScript and Express applications.

**AD-10**: Build tool

Date: Week 2

Decision:
We decided and agreed with using npm as the build tool for both frontend and backend.

Rationale:
the standard build tool for Node.js and Javascript apps is npm, and it integrates smoothly with Express and pipelines like CI/CD if implemented. 

**AD-11**: Frontend Project Setup

Date: Week 2

Decision:
We set up Frontend via Vite for React, more specifically Javascript + SWC.

Rationale:
This is a fast and stable environment for development, it aligns with course expectations, and avoids architecturally introducing other commitments like TypeScript.

**AD-12:** Backend Project Setup

Date: Week 2

Decision: 
We set up Backend as a Node.js app via Express, structured according to 4 layer MVC (+ Integration), added core backend dependencies such as Sequelize and libraries like CORS and dotenv.

Rationale:
These are all core practices explained in lectures, they are compatible with the task and are in accordance to course lectures. These are also standard libraries for configuration and overall project requirements which will simplify the development process.

 