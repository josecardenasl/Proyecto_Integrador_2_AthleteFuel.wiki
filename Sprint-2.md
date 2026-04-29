# Sprint 2 – Changes Documentation

---

## New Features

### US-05 · User Profile
The profile update endpoint was extended to accept additional fields: `weight`, `height`, `age`, `gender`, and `timezone`, in addition to the existing `goals`. Only the fields included in the request are updated. The `ProfileForm` component was rebuilt to include inputs for all these fields.

### US-06 · Time Zone
The time zone is stored as part of the user profile. Once configured, it is automatically applied to every workout session and supplement schedule created by the user. It is also displayed in the calendar header and in each event's detail tooltip.

### US-07 · Edit Workout Plan
A new lambda (`updateWorkout.js`) handles `PUT /workouts/update/{id}`. It verifies ownership before updating the workout's name, type, duration, and notes. The `WorkoutForm` component now accepts an `initial` prop to pre-fill the form when editing.

### US-09 · Delete Workout Plan
A new lambda (`deleteWorkout.js`) handles `DELETE /workouts/delete/{id}`. It verifies ownership before removing the item. A confirmation dialog is shown before deletion, and the list updates immediately after.

### US-10 · Schedule Workout Session
A new lambda (`createSession.js`) handles `POST /workouts/sessions`. Each session stores a reference to the workout plan, a date, a time, and the user's time zone. Sessions are retrieved via `getSessions.js` on `GET /workouts/sessions`.

### US-11 · Workout Calendar
A `CalendarView` component was built without external libraries. It renders a monthly grid, highlights today, and displays scheduled sessions as colored chips inside each day cell. Clicking a chip shows a tooltip with the full event details and edit/delete actions. An upcoming events list is shown below the calendar.

### US-13 · Schedule Supplement Intake
The existing `scheduleIntake.js` lambda was updated to require a `date` field, allowing supplement schedules to appear on a specific day in the calendar. Each schedule also stores an array of intake times and the user's time zone. The schedule form lets users add or remove multiple intake times.

### US-14 · Edit Supplement
A new lambda (`updateSupplement.js`) handles `PUT /supplements/update/{id}`. Works the same way as the workout edit — verifies ownership, updates the fields, and the form pre-fills with existing data.

### US-15 · Delete Supplement
A new lambda (`deleteSupplement.js`) handles `DELETE /supplements/delete/{id}`. Includes a confirmation dialog before deletion.

---

## Additional UI Changes

- **Navbar name fix:** The `login.js` lambda was updated to include the user's `name` in the JWT payload. Previously only `email` was included, so the navbar was showing the email address instead of the name. Users need to log out and back in once to get an updated token.
- **Dashboard tabs:** The dashboard was reorganized into three tabs — Workouts, Supplements, and Calendar — to reduce visual clutter.
- **Stats counters:** Four counters are now shown: workout plans, supplements, scheduled sessions, and supplement schedules. All update in real time when items are added or deleted.
- **Calendar color coding:** Workout sessions appear in red, supplement schedules in blue.

---

## Files Changed

### New backend files

| File | Route | Method |
|---|---|---|
| `lambdas/workouts/updateWorkout.js` | `/workouts/update/{id}` | PUT |
| `lambdas/workouts/deleteWorkout.js` | `/workouts/delete/{id}` | DELETE |
| `lambdas/workouts/createSession.js` | `/workouts/sessions` | POST |
| `lambdas/workouts/getSessions.js` | `/workouts/sessions` | GET |
| `lambdas/workouts/updateSession.js` | `/workouts/sessions/{id}` | PUT |
| `lambdas/workouts/deleteSession.js` | `/workouts/sessions/{id}` | DELETE |
| `lambdas/supplements/updateSupplement.js` | `/supplements/update/{id}` | PUT |
| `lambdas/supplements/deleteSupplement.js` | `/supplements/delete/{id}` | DELETE |
| `lambdas/supplements/scheduleIntake.js` | `/supplements/schedule` | POST |
| `lambdas/supplements/getScheduledIntakes.js` | `/supplements/schedule` | GET |
| `lambdas/supplements/updateScheduledIntake.js` | `/supplements/schedule/{id}` | PUT |
| `lambdas/supplements/deleteScheduledIntake.js` | `/supplements/schedule/{id}` | DELETE |

### Modified backend files

| File | Change |
|---|---|
| `lambdas/auth/login.js` | Added `name` to JWT payload |
| `lambdas/auth/updateProfile.js` | Extended to support weight, height, age, gender, timezone |
| `lambdas/supplements/scheduleIntake.js` | Added required `date` field |
| `serverless.yml` | Registered all new routes |

### Frontend files

| File | Change |
|---|---|
| `components/CalendarView.jsx` | New — interactive monthly calendar with tooltips and event management |
| `components/ProfileForm.jsx` | Rebuilt with new profile fields |
| `components/WorkoutForm.jsx` | Added `initial` prop for edit mode |
| `components/SupplementForm.jsx` | Added `initial` prop for edit mode |
| `pages/Dashboard.jsx` | Tabs, 4 counters, schedule forms, calendar integration |
| `services/api.js` | Added all new API functions |

---

## Database

No changes to the DynamoDB table structure. New item types are identified by their `id` prefix: `session_` for workout sessions and `supp_schedule_` for supplement schedules.