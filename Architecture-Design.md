## scope (MVP)
The AthleteFuel MVP aims to provide a web-based solution that allows athletes and physically active users to organize their workout routines and supplement intake schedules in a simple and structured manner.

### The MVP will include the following functionalities:

- User registration and authentication.

- User profile configuration, including training goals and time zone.

- Creation and management of workout plans and scheduled workout sessions.

- Registration of supplements and scheduling of supplement intake (time, dosage, and frequency).

- Generation and delivery of reminders for workouts and supplement intake.

- Notifications (email notifications may be included as an optional feature).

- Visualization of schedules through a calendar or agenda view.

### Out of Scope (Future Versions)

- AI-based recommendations for workouts or supplements.

- Integration with wearable devices (e.g., smartwatches).

- Multi-user coaching plans (trainer → athletes).

- Payment systems or subscriptions.

- Mobile push notifications.


## System Dimensions and Non-Functional Requirements
### System Dimensions (Estimated for MVP)

- Registered users: 1 – 5 users. (most of them team members)

- Concurrent users (peak): 1 – 5 users.

- Requests per second (RPS):

- Average: 1 – 5 RPS

- Peak: 1 – 6 RPS

- Scheduled events:

- Each user may have 5–10 workouts per week.

- Each user may have 7–21 supplement intake events per week.

- Expected latency:

- Typical CRUD operations: between 0.1 and 0.5 seconds.

### Availability target:

- MVP availability between 95% and 99%.

### Persistence:

- Relational database with daily backups.
Non-Functional Requirements

### Security

- Secure password storage using hashing algorithms (bcrypt or argon2).

- Authentication using sessions or JWT.

- HTTPS for all client–server communication.

- Access control to ensure users can only access their own data.

- Input validation and CSRF protection where applicable.

### Usability

- Simple and intuitive user interface.

- Clear flows for creating routines and supplement schedules.

- Visual calendar or agenda representation.

- User feedback for successful or failed actions.

### Accessibility

- Adequate color contrast and readable typography.

- Proper form labeling.

- Basic keyboard navigation support.

### Scalability

- Separation of web/API services from background job processing.

- Asynchronous processing for reminders and notifications.

### Observability

- Logging of errors and reminder delivery status.

- Basic metrics such as number of reminders sent per day.
## Domain Modeling
### Main Domain Entities

- #### User:

- Stores user data such as name, email, encrypted password, time zone, goals, and notification preferences.

- #### WorkoutPlan:

- Represents a training plan created by the user.

- #### WorkoutSession:

- A scheduled workout session with date, time, duration, type, and completion status.

- #### Supplement:

- Represents a supplement registered by the user.

- #### SupplementIntakeSchedule:

- Defines when and how a supplement should be consumed (time, dosage, frequency, date range).

- #### Reminder:

- Represents a scheduled reminder for a workout or supplement intake.

- #### Notification:

Represents an in-app notification delivered to the user.

- #### Entity Relationships:

- A User can have multiple WorkoutPlans.

- A WorkoutPlan contains multiple WorkoutSessions.

- A User can register multiple Supplements.

- A User can have multiple SupplementIntakeSchedules, each associated with one Supplement.

- A User can have multiple Reminders.

- Reminders are associated with either a WorkoutSession or a SupplementIntakeSchedule.

- Notifications are generated from Reminders and belong to a User.
### Context diagram
<img width="732" height="761" alt="image" src="https://github.com/user-attachments/assets/98663e6e-60de-4b88-ab0a-4eae4dae2ebf" />

## Component Description
### System Components
### 1. Web Frontend

- Responsibility: User interaction, schedule visualization, data input.

- Features: Authentication, workout and supplement management, notifications display.

- Technologies:

- Option A: Django Templates + Bootstrap/Tailwind.

- Option B: React + Tailwind CSS consuming a REST API.

### 2. Backend API

Responsibility: Business logic, validation, authentication, authorization, and data processing.

Technologies:

Django + Django REST Framework (recommended).

### 3. Database

Responsibility: Persistent storage of users, routines, supplements, reminders, and notifications.

Technology:

PostgreSQL or SQLite.

### 4. Reminder and Notification Service (Background Processing)

Responsibility: Scheduling and execution of reminder delivery.

Technologies:

- Celery Worker for asynchronous tasks.

- Celery Beat for scheduling.

- Redis as a message broker.

### 5. External Email Service (Optional)

Responsibility: Delivery of email reminders.

Examples:

SendGrid, Mailgun, or SMTP-based email service.

#### Component Interfaces:

- Frontend ↔ Backend API: HTTPS (JSON).

- Backend API ↔ Database: SQL via ORM.

- Worker ↔ Database: Query scheduled reminders.

- Worker ↔ Email Service: API or SMTP.

- Backend API ↔ Notification Storage: Create in-app notifications.