# Hackathon Web Platform: Database Schema and API Contract Design

## 1. Introduction

This document details the database schemas and API contracts for the hackathon web platform. A dual-database approach is adopted, leveraging the strengths of both PostgreSQL for structured relational data and MongoDB for flexible, semi-structured data. API contracts are defined using the OpenAPI specification to ensure clarity, consistency, and ease of integration between microservices.

## 2. Database Schema Design

### 2.1 PostgreSQL Schema

PostgreSQL will be used to store core relational data, including user profiles, teams, hackathon events, and submissions. The schema is designed to be normalized to reduce data redundancy and ensure data integrity.

**Users Table:**
- `user_id` (Primary Key, UUID)
- `username` (VARCHAR, UNIQUE)
- `email` (VARCHAR, UNIQUE)
- `password_hash` (VARCHAR)
- `first_name` (VARCHAR)
- `last_name` (VARCHAR)
- `role` (VARCHAR, e.g., 'participant', 'organizer', 'admin')
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

**Profiles Table:**
- `profile_id` (Primary Key, UUID)
- `user_id` (Foreign Key to Users, UUID)
- `skills` (TEXT[])
- `interests` (TEXT[])
- `resume_url` (VARCHAR)
- `github_url` (VARCHAR)
- `linkedin_url` (VARCHAR)
- `portfolio_url` (VARCHAR)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

**Teams Table:**
- `team_id` (Primary Key, UUID)
- `team_name` (VARCHAR, UNIQUE)
- `hackathon_id` (Foreign Key to Hackathons, UUID)
- `created_by` (Foreign Key to Users, UUID)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

**Team Members Table:**
- `team_member_id` (Primary Key, UUID)
- `team_id` (Foreign Key to Teams, UUID)
- `user_id` (Foreign Key to Users, UUID)
- `role` (VARCHAR, e.g., 'leader', 'member')
- `joined_at` (TIMESTAMP)

**Hackathons Table:**
- `hackathon_id` (Primary Key, UUID)
- `name` (VARCHAR)
- `description` (TEXT)
- `start_date` (TIMESTAMP)
- `end_date` (TIMESTAMP)
- `created_by` (Foreign Key to Users, UUID)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

**Submissions Table:**
- `submission_id` (Primary Key, UUID)
- `team_id` (Foreign Key to Teams, UUID)
- `hackathon_id` (Foreign Key to Hackathons, UUID)
- `project_name` (VARCHAR)
- `project_description` (TEXT)
- `source_code_url` (VARCHAR)
- `demo_url` (VARCHAR)
- `submitted_at` (TIMESTAMP)

### 2.2 MongoDB Schema

MongoDB will be used for storing resume data, real-time tracking logs, and other semi-structured data that benefits from a flexible schema.

**Resumes Collection:**
- `_id` (ObjectId)
- `user_id` (UUID)
- `original_resume` (Binary Data or URL)
- `parsed_resume` (Embedded Document)
  - `skills` (Array of Strings)
  - `experience` (Array of Embedded Documents)
  - `education` (Array of Embedded Documents)
- `created_at` (Date)
- `updated_at` (Date)

**Tracking Logs Collection:**
- `_id` (ObjectId)
- `user_id` (UUID)
- `hackathon_id` (UUID)
- `session_id` (UUID)
- `location` (GeoJSON Point)
- `timestamp` (Date)

## 3. API Contract Design

API contracts will be defined using the OpenAPI 3.0 specification. Each microservice will expose a set of well-defined endpoints. Below are examples of API contracts for key microservices.

### 3.1 User Management Service

- `POST /users/register`: Register a new user.
- `POST /users/login`: Authenticate a user and return a JWT.
- `GET /users/{userId}`: Get user profile information.
- `PUT /users/{userId}`: Update user profile information.

### 3.2 Team Formation Service

- `POST /teams`: Create a new team.
- `GET /teams/{teamId}`: Get team information.
- `POST /teams/{teamId}/members`: Add a member to a team.
- `DELETE /teams/{teamId}/members/{userId}`: Remove a member from a team.
- `GET /teams/suggestions`: Get team suggestions based on user profile.

### 3.3 Resume Analysis Service

- `POST /resumes`: Upload a resume for analysis.
- `GET /resumes/{userId}`: Get the parsed resume for a user.

### 3.4 Real-time Tracking Service

- `POST /tracking/check-in`: Log a user check-in at a session or location.
- `GET /tracking/{hackathonId}`: Get real-time tracking data for a hackathon.

## 4. AI Agent Flows and Interfaces

AI agents will interact with microservices via their APIs and the event bus.

- **Resume Analysis Flow:**
  1. User uploads a resume via the Resume Analysis Service.
  2. The service publishes a `resume_uploaded` event to the event bus.
  3. A Profile Parsing Agent consumes the event, downloads the resume, and parses it.
  4. The agent calls the Resume Analysis Service API to store the parsed resume data in MongoDB.

- **Team Matching Flow:**
  1. A user requests team suggestions via the Team Formation Service.
  2. The service publishes a `team_suggestion_requested` event.
  3. A Skill-Based Matching Agent consumes the event, retrieves the user's profile and skills, and queries for compatible users.
  4. The agent returns a list of suggested teammates to the Team Formation Service, which then presents them to the user.

## 5. Conclusion

This database schema and API contract design provides a clear and robust framework for developing the hackathon web platform. The combination of PostgreSQL and MongoDB allows for efficient storage and retrieval of both structured and semi-structured data. The OpenAPI-defined API contracts and well-defined AI agent flows will ensure seamless communication and integration between all components of the system.




### 3.5 OpenAPI Specification Example (User Management Service)

```yaml
openapi: 3.0.0
info:
  title: User Management Service API
  version: 1.0.0
  description: API for managing user accounts and profiles.
servers:
  - url: https://api.hackathon.com/users
paths:
  /register:
    post:
      summary: Register a new user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - username
                - email
                - password
              properties:
                username:
                  type: string
                  example: johndoe
                email:
                  type: string
                  format: email
                  example: john.doe@example.com
                password:
                  type: string
                  format: password
                  example: securePassword123
      responses:
        201:
          description: User registered successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: User registered successfully
                  userId:
                    type: string
                    format: uuid
        400:
          description: Invalid input
  /login:
    post:
      summary: Authenticate a user and return a JWT
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - email
                - password
              properties:
                email:
                  type: string
                  format: email
                  example: john.doe@example.com
                password:
                  type: string
                  format: password
                  example: securePassword123
      responses:
        200:
          description: Login successful
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: Login successful
                  token:
                    type: string
                    example: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
        401:
          description: Invalid credentials
  /{userId}:
    get:
      summary: Get user profile information
      parameters:
        - in: path
          name: userId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the user to retrieve
      responses:
        200:
          description: User profile retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  userId:
                    type: string
                    format: uuid
                  username:
                    type: string
                  email:
                    type: string
                  firstName:
                    type: string
                  lastName:
                    type: string
                  role:
                    type: string
                  createdAt:
                    type: string
                    format: date-time
        404:
          description: User not found
    put:
      summary: Update user profile information
      parameters:
        - in: path
          name: userId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the user to update
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                username:
                  type: string
                email:
                  type: string
                  format: email
                firstName:
                  type: string
                lastName:
                  type: string
                skills:
                  type: array
                  items:
                    type: string
                interests:
                  type: array
                  items:
                    type: string
      responses:
        200:
          description: User profile updated successfully
        400:
          description: Invalid input
        404:
          description: User not found
```
```

### 3.6 OpenAPI Specification Example (Team Formation Service)

```yaml
openapi: 3.0.0
info:
  title: Team Formation Service API
  version: 1.0.0
  description: API for managing teams and team formation.
servers:
  - url: https://api.hackathon.com/teams
paths:
  /:
    post:
      summary: Create a new team
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - teamName
                - hackathonId
                - createdBy
              properties:
                teamName:
                  type: string
                  example: TeamAlpha
                hackathonId:
                  type: string
                  format: uuid
                  example: 123e4567-e89b-12d3-a456-426614174000
                createdBy:
                  type: string
                  format: uuid
                  example: 123e4567-e89b-12d3-a456-426614174001
      responses:
        201:
          description: Team created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: Team created successfully
                  teamId:
                    type: string
                    format: uuid
        400:
          description: Invalid input
  /{teamId}:
    get:
      summary: Get team information
      parameters:
        - in: path
          name: teamId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the team to retrieve
      responses:
        200:
          description: Team information retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  teamId:
                    type: string
                    format: uuid
                  teamName:
                    type: string
                  hackathonId:
                    type: string
                    format: uuid
                  createdBy:
                    type: string
                    format: uuid
                  createdAt:
                    type: string
                    format: date-time
                  members:
                    type: array
                    items:
                      type: object
                      properties:
                        userId:
                          type: string
                          format: uuid
                        role:
                          type: string
        404:
          description: Team not found
  /{teamId}/members:
    post:
      summary: Add a member to a team
      parameters:
        - in: path
          name: teamId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the team to add a member to
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - userId
                - role
              properties:
                userId:
                  type: string
                  format: uuid
                  example: 123e4567-e89b-12d3-a456-426614174002
                role:
                  type: string
                  example: member
      responses:
        200:
          description: Member added successfully
        400:
          description: Invalid input
        404:
          description: Team or user not found
  /{teamId}/members/{userId}:
    delete:
      summary: Remove a member from a team
      parameters:
        - in: path
          name: teamId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the team
        - in: path
          name: userId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the user to remove
      responses:
        200:
          description: Member removed successfully
        404:
          description: Team or member not found
  /suggestions:
    get:
      summary: Get team suggestions based on user profile
      parameters:
        - in: query
          name: userId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the user requesting suggestions
      responses:
        200:
          description: Team suggestions retrieved successfully
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    teamId:
                      type: string
                      format: uuid
                    teamName:
                      type: string
                    membersCount:
                      type: integer
                    matchingScore:
                      type: number
                      format: float
        400:
          description: Invalid input
```

### 3.7 OpenAPI Specification Example (Resume Analysis Service)

```yaml
openapi: 3.0.0
info:
  title: Resume Analysis Service API
  version: 1.0.0
  description: API for uploading and parsing resumes.
servers:
  - url: https://api.hackathon.com/resumes
paths:
  /:
    post:
      summary: Upload a resume for analysis
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              required:
                - userId
                - resumeFile
              properties:
                userId:
                  type: string
                  format: uuid
                  example: 123e4567-e89b-12d3-a456-426614174003
                resumeFile:
                  type: string
                  format: binary
                  description: The resume file (PDF, DOCX, etc.)
      responses:
        202:
          description: Resume upload accepted for processing
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: Resume upload accepted. Processing will begin shortly.
                  resumeId:
                    type: string
                    format: uuid
        400:
          description: Invalid input or file type
  /{userId}:
    get:
      summary: Get the parsed resume for a user
      parameters:
        - in: path
          name: userId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the user whose parsed resume to retrieve
      responses:
        200:
          description: Parsed resume retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  userId:
                    type: string
                    format: uuid
                  parsedResume:
                    type: object
                    properties:
                      skills:
                        type: array
                        items:
                          type: string
                      experience:
                        type: array
                        items:
                          type: object
                          properties:
                            title:
                              type: string
                            company:
                              type: string
                            years:
                              type: string
                      education:
                        type: array
                        items:
                          type: object
                          properties:
                            degree:
                              type: string
                            institution:
                              type: string
                            year:
                              type: integer
        404:
          description: Parsed resume not found for user
```

### 3.8 OpenAPI Specification Example (Real-time Tracking Service)

```yaml
openapi: 3.0.0
info:
  title: Real-time Tracking Service API
  version: 1.0.0
  description: API for logging and retrieving real-time tracking data.
servers:
  - url: https://api.hackathon.com/tracking
paths:
  /check-in:
    post:
      summary: Log a user check-in at a session or location
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - userId
                - hackathonId
                - sessionId
                - location
              properties:
                userId:
                  type: string
                  format: uuid
                  example: 123e4567-e89b-12d3-a456-426614174004
                hackathonId:
                  type: string
                  format: uuid
                  example: 123e4567-e89b-12d3-a456-426614174000
                sessionId:
                  type: string
                  format: uuid
                  example: 123e4567-e89b-12d3-a456-426614174005
                location:
                  type: object
                  properties:
                    latitude:
                      type: number
                      format: float
                    longitude:
                      type: number
                      format: float
      responses:
        202:
          description: Check-in accepted for processing
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: Check-in accepted.
        400:
          description: Invalid input
  /{hackathonId}:
    get:
      summary: Get real-time tracking data for a hackathon
      parameters:
        - in: path
          name: hackathonId
          schema:
            type: string
            format: uuid
          required: true
          description: ID of the hackathon to retrieve tracking data for
      responses:
        200:
          description: Real-time tracking data retrieved successfully
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    userId:
                      type: string
                      format: uuid
                    sessionId:
                      type: string
                      format: uuid
                    location:
                      type: object
                      properties:
                        latitude:
                          type: number
                          format: float
                        longitude:
                          type: number
                          format: float
                    timestamp:
                      type: string
                      format: date-time
        404:
          description: Hackathon not found
```




## 4.1 Detailed AI Agent Flows

### 4.1.1 Profile Parsing Agent Flow

**Objective:** Extract structured information from raw resume documents.

1.  **Trigger:** `resume_uploaded` event published to the event bus by the Resume Analysis Service.
2.  **Agent Action:** The Profile Parsing Agent (PPA) consumes the `resume_uploaded` event.
3.  **Data Retrieval:** PPA retrieves the raw resume document (e.g., PDF, DOCX) from a designated storage location (e.g., Google Cloud Storage) using the `resume_url` provided in the event.
4.  **Parsing:** PPA utilizes an internal NLP model or a third-party resume parsing library to extract key entities such as:
    *   Personal Information (Name, Contact)
    *   Skills (Programming languages, frameworks, tools)
    *   Work Experience (Company, Title, Dates, Responsibilities)
    *   Education (Institution, Degree, Dates)
    *   Projects, Certifications, etc.
5.  **Data Transformation:** The extracted data is transformed into a standardized JSON format, conforming to the `parsed_resume` structure defined in the MongoDB schema.
6.  **Data Storage:** PPA makes an API call to the Resume Analysis Service (e.g., `PUT /resumes/{userId}/parsed`) to store the structured `parsed_resume` data in MongoDB.
7.  **Event Emission:** Upon successful parsing and storage, PPA publishes a `resume_parsed` event to the event bus, including `user_id` and `resume_id`.
8.  **Error Handling:** If parsing fails, PPA logs the error and publishes a `resume_parsing_failed` event.

### 4.1.2 Skill-Based Matching Agent Flow

**Objective:** Identify potential teammates based on skill compatibility and project requirements.

1.  **Trigger:** `team_suggestion_requested` event published by the Team Formation Service, or a scheduled event for proactive matching.
2.  **Agent Action:** The Skill-Based Matching Agent (SBMA) consumes the event, which includes `user_id` and optionally `hackathon_id` or `project_requirements`.
3.  **Profile Retrieval:** SBMA retrieves the `parsed_resume` (skills, interests) for the requesting user and other participants from the Resume Analysis Service (e.g., `GET /resumes/{userId}`). It may also query the User Management Service for general user profiles.
4.  **Matching Algorithm:** SBMA applies a matching algorithm that considers:
    *   **Skill Overlap/Complementarity:** Matching users with complementary skills or identifying skill gaps within a potential team.
    *   **Interests:** Aligning users with similar project interests or hackathon themes.
    *   **Availability/Preferences:** Considering user-defined preferences for team size, roles, etc.
    *   **Historical Data:** (Optional) Leveraging past hackathon performance or team success metrics.
5.  **Scoring & Ranking:** Potential matches are scored based on compatibility and ranked.
6.  **Result Delivery:** SBMA sends the ranked list of suggested teammates to the Team Formation Service (e.g., `POST /teams/suggestions/results`) which then stores and presents these suggestions to the user.
7.  **Event Emission:** SBMA publishes a `team_suggestions_generated` event.

### 4.1.3 Team Forming Agent Flow

**Objective:** Assist in the creation of balanced and effective teams.

1.  **Trigger:** User accepts a team suggestion, or explicitly requests team formation assistance via the Team Formation Service.
2.  **Agent Action:** The Team Forming Agent (TFA) consumes a `team_formation_request` event.
3.  **Constraint Analysis:** TFA analyzes constraints such as desired team size, required roles, and specific skill sets for a project.
4.  **Optimization:** Using an optimization algorithm, TFA proposes a final team composition, potentially iterating on suggestions from the SBMA or user input.
5.  **Team Creation:** TFA interacts with the Team Formation Service (e.g., `POST /teams`, `POST /teams/{teamId}/members`) to create the team and add members to the PostgreSQL database.
6.  **Event Emission:** TFA publishes a `team_formed` event, including `team_id` and `member_ids`.

### 4.1.4 Live Check-in and Tracking Agent Flow

**Objective:** Process real-time location and session data for live tracking dashboards.

1.  **Trigger:** User check-in event from the Real-time Tracking Service (e.g., `POST /tracking/check-in`).
2.  **Agent Action:** The Live Check-in and Tracking Agent (LCTA) consumes a `user_checked_in` event.
3.  **Data Validation & Enrichment:** LCTA validates the incoming data (e.g., location accuracy, session validity) and may enrich it with additional context (e.g., session details, hackathon phase).
4.  **Data Storage:** LCTA stores the processed tracking data in the MongoDB `Tracking Logs` collection.
5.  **Real-time Update:** LCTA publishes a `tracking_data_updated` event to a dedicated WebSocket channel, which frontend dashboards subscribe to for real-time updates.

### 4.1.5 Cross-System Notification Agent Flow

**Objective:** Deliver timely notifications to users across various channels.

1.  **Trigger:** Various events from other services/agents (e.g., `team_formed`, `new_message`, `hackathon_update`).
2.  **Agent Action:** The Cross-System Notification Agent (CSNA) consumes these events.
3.  **Notification Logic:** CSNA determines the appropriate notification message, target users, and delivery channels based on the event type and user preferences.
4.  **Channel Integration:** CSNA integrates with external notification services (e.g., email API, push notification service, in-app messaging).
5.  **Delivery:** CSNA dispatches the notification through the selected channels.
6.  **Logging:** CSNA logs notification delivery status.

## 4.2 Agent Interfaces

Each agent will expose a clear interface for interaction, primarily through consuming and publishing events on the event bus, and making API calls to relevant microservices. Internal agent logic will be encapsulated. The primary interface for agents will be the event bus, ensuring loose coupling.

**Example Agent Interface (Conceptual):**

```typescript
interface Agent {
  name: string;
  description: string;
  subscribeToEvents: string[]; // List of event types the agent listens to
  publishEvents: string[];     // List of event types the agent can publish
  handleEvent(event: Event): Promise<void>;
  // Other methods for internal logic, API interactions, etc.
}

interface Event {
  type: string;
  payload: any;
  timestamp: Date;
  source: string; // e.g., 


microservice-name, agent-name
}
```

This structured approach ensures that agents can operate independently while contributing to the overall platform functionality through well-defined event-driven interactions.

