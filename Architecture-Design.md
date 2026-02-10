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
