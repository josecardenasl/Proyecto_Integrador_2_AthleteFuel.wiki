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

- Registered users: 200 – 2,000 users.

- Concurrent users (peak): 20 – 100 users.

- Requests per second (RPS):

- Average: 1 – 5 RPS

- Peak: 10 – 30 RPS

- Scheduled events:

- Each user may have 5–10 workouts per week.

- Each user may have 7–21 supplement intake events per week.

- For 1,000 users: approximately 12,000–31,000 reminders per week.

- Expected latency:

- Typical CRUD operations: under 500 ms.

Availability target:

- MVP availability between 95% and 99%.

Persistence:

- Relational database with daily backups.

