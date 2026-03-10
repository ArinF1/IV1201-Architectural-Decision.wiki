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


# Iteration 2

**AD-13:** Scope on Vertical Slice

Date: Week 3-4

Decision:
We decided to implement the POST /api/messages endpoint for storing data and the GET /api/messages endpoint when reading data.

Rationale:
The purpose is to focus on just implementing one minimal endpoint to show that all backend layers are connected, this will prove that the architecture holds without adding complexity yet.


**AD-14:** Database set up for developing

Date: Week 3-4

Decision:
We decided to use PostGreSQL to begin developing, we will use Docker compose, and also connect it using a DATABASE_URL environment variable.

Rationale:
This is an easy setup which can be shared with issues across the group, it works well with Sequelize and hosting platforms.

**AD-15:** Integration layer

Date: Week 3-4

Decision:
We decided that Database access is handled in the integration via repository files. The controllers will not access Sequelize models.

Rationale:
The database logic will be kept separate from application logic. This follows the layered architecture we decided to implement.


**AD-16:** Error Handling (Backend)

Date: Week 3-4

Decision:
We decided backend errors are handled through single global error handling that will return the JSON error responses.

Rationale:
We have experience implementing errors in this format, and it will keep the code clean. Additionally the backend behaviour will be easier to debug.


**AD-17:** CORS Config.

Date: Week 3-4

Decision: 
We decided for CORS enabling in the backend. It will be configured to use an environment variable that specifies the frontend origin allowed.

Rationale:
Client-side rendering is required for CORS when running frontend and backend that run separately on different ports/domains.

**AD-18:** Controller logic

Date: Week 3-4

Decision: 
We decided that controller handles HTTP related tasks only, like reading request data, and sending HTTP response. The logic for validating and coordinating database operations will be placed in separate classes, that are for being called by tthe controllers.

Rationale:
The controller is kept simple, focuses on HTTP request, and avoids db access, making the application logic easier to maintain.

**AD-19:** View layer and routing

Date: Week 3-4

Decision:
We decided for Express routers, and to mount all backend routes under /api/... paths in our app.js file. The routes are not expected to have any business logic or db access.

Rationale:
This will help keep the responsibilities separated and also leaves the routing structure clean.


**AD-20:** JSON responses

Week: 3-4

Decision: 
We decided for simple JSON responses via simple format and standard HTTP status codes. Expected is 201 for POST requests and 200 for GET requests.

Rationale:
We are in the early phases and working to build the skeletal template, therefore a simple response format will keep testing and debugging easy. In the future iterations, when more complex code is added and frontend integration begins, then this will be updated for complex responses. 


**AD-21:** Startup and Configuration

Date: Week 3-4

Decision:
We decided for environment variables that will be loaded before db modules usage, and also for db initialization before server starts accepting HTTP requests.

Rationale:
Avoids startup errors due to missing configurations.

**AD-22:** Manual testing verification

Date: Week 3-4

Decision:
We decided to test backend end-to-end flow via manual HTTP requests with curl tool.

Rationale:
This allows us to verify the backend works accordingly and is connected in all layers as expected.

**AD-23:** Iteration 2 completion consideration

Date: Week 3-4

Decision:
We decided that iteration 2 is considered complete when the required work done leads to one HTTP request successfully passing through the backend layers, storing data in the database, and returning the expected response. 

Rationale: 
This will allow us to focus on the necessary work needed to be structured and done rather than working on complex tasks, or even being distracted in other phases. This will then confirm that the backend architecture has been correctly implemented.


# Iteration 3

**AD-25:** Implementing database script with Docker

Date: Week 5-6

Decision:
We decided to implement the required provided db script, existing-database.sql. This will be the basis for our db schema and integrated into our PostgreSQL setup that is localized via docker. Docker will be used for developing and testing in a easy accessible environment by all group members.

Rationale:
This provided SQL script is an expected course requirement and needs to be integrated with the system to be fully functional. Docker ensures workflow between all group members is consistently the same during development and reduces overall environment related issues.

**AD-26:** Sequelize models aligned with database schema

Date: Week 5-6

Decision:
We decided to configure Sequelize models that match the db schema.

Rationale:
Aligns structurally, ensures thats the frontend will have reliable queries which will display persisted data.

**AD-27:** Authentication and hashing

Date: Week 5-6

Decision:
We decided to implement user authentication, and password hashing. This will be done via a hashing library like Bcrypt.

Rationale:
Authentication is a requirement for the project, and password hashing will increase security.

**AD-28:** Recruiter-applicant roles

Date: Week 5-6

Decision:
We decided to implement the role-based system according to authorization restrictions between recruiters and applicants, according to JWT token which after logging in contains user id and role. In the frontend the token will include authorization header for protected requests, and the backend will verify the token and enfore the role accordingly. This is based on the db wherein role_id 1 and 2 which refer to Recruiter and Applicant.

Rationale:
The recruitment system requires different access levels based on the who holds authorization. This means only recruiters should have access to handling applicants and authority over accepting or denying.

**AD-29:** Login page

Date: Week 5-6

Decision:
We decided to implement the frontend GUI for login page wherein credentials like username, password, email, etc, can be used for registering account/applicant. A authentication token will be delegated after successful login, for user specific identification.

Rationale:
Authentication is a requirement in the recruitment system and its functionality. Token usage also keeps frontend and backend separate and supports the client side rendering.

**AD-30:** Application page

Date: Week 5-6

Decision: 
We decided to implement the frontend GUI for the page where applicants can apply for a position. This is a main functionality according to use case 5.3.

Rationale:
This is a core functionality in the system and will utilize all backend layers accordingly.

**AD-31:** Transactions for applicant submissions

Date: Week 5-6

Decision:
We implement application submissions as executions with single db transactions.

Rationale:
Applications compose of multiple db tables. Therefore, tranactional executions require atomicity to prevent incomplete db inputs, as this would create partial persistence.

**AD-32:** Application derives from specified categories/relations

Date: Week 5-6

Decision:
Applications will be derived from the competence and availability tables. 

Rationale:
Classifying an applicant from a combination of existing db tables keeps the data consistent and also aligns with the architectural structure.

**AD-33:** Cloud deployment with environment configuration

Date: Week 5-6

Decision:
We decided to deploy the backend application to heroku cloud platform and configure according to our .env variables that will then be provided by Heroku during runtime.

Rationale:
Cloud deployment increases the production like environment of the application.

**AD-34:** Multi-language application form

Date: Week 5-6

Decision: We decided to implement the “several languages” requirement using client-side internationalization (i18n), with translation keys covering application submission, administration UI labels, and validation messages.

Rationale: The future requirement explicitly calls for a multilingual application form and client-side i18n enables quick language switching without changing stored applicant data.

**AD-35**: Administration sorting/filtering

Date: Week 5-6

Decision: We decided to do sorting and filtering in the recruiter UI (client-side) using the fetched application data, instead of adding separate backend query variants for each sort/filter option at this stage.

Rationale: Keeps the backend API simpler while meeting the recruiter administration needs in the browser-based UI.

**AD-36**: Recruiter view for valid submitted applications

Date: Week 5-6

Decision: We will implement the recruiter view to display all submitted applications, both already in the db schema, and new applicants who submit an application. Only complete applications will be visible, i.e. those with filled out competence and availabilities. The view will fetch application data via the backend enpoint /applications. Pagination will be used to limit result size per page, and the profiles will not only display competence and availability, but also includes applicant names, pnr, and application status, i.e. unhandled, Accept or Reject.

Rationale:
This decision ensures that the recruiter view only displays necessary information like valid applications for handling. Data from the db upholds data integrity and consistency.

**AD-37**: Browser testing

Date: Week 5-6

Decision: We decided to use Selenium for extensive end-to-end acceptance testing.

Rationale: Ensures the system works correctly from a real user perspective via the UI, not just unit or recorded tests.

**AD-38**: Frontend Styling with Tailwind CSS

Date: Week 5-6

Decision: We decided to use Tailwind CSS for styling the frontend components.

Rationale: Makes styling faster, consistent, and responsive without custom CSS.

# Iteration 4

**AD-39**: Improved sorting/filtering feature

Date: Week 7-8

Decision: We decided to use improve and further develop the recruiter filter options. This was done by adding the filters: status, competence, minimum experience, a conditional “Clear filters” button. Furthermore, all filter, sort, and page values are stored as URL query params. 

Rationale: To make it easier for recruiters to find the right candidates and improve usability. Recruiters can now bookmark, share, or reload the exact same filtered view from the URL.

**AD-40**: Improved registration feature

Date: Week 7-8

Decision: We decided to use improve and further develop the registration feature. This was done by adding backend validation to the personal number field during registration, ensuring only digits are accepted. Invalid input returns a 400 BAD_REQUEST with a user-facing error message.

Rationale: Prevents invalid data from reaching the database.

**AD-41**: Application handling

Date: Week 7-8

Decision: We decided to correctly implement the handling of applications via "Accept" & "Decline" actions that will update a application status accordingly in the db. This should then be visible according to set filters that show handled or unhandled applications. As this is a DB change that modifies persisted data, it will be encapsulated as a db transaction.

Rationale: The handling of applications is a core recruiter use case and requires consistent updates to data. Transactions ensure status changes are safely done and removes potential inconsistencies in application states if update errors would occur during execution of a commit.

**AD-42**: Backend unit testing

Date: Week 7-8

Decision: We decided to implement unit tests via Jest for backend.

Rationale: To fulfill point 20 for task affecting grades.