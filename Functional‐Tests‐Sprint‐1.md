# Manual Functional Testing – Sprint 1

## Methodology

Test cases were designed following the format:

> "Given the situation [context], when [action] occurs, then [expected result] should happen."

Each test case is associated with a user story and its acceptance criteria. Errors found during execution were recorded as bugs in the project management tool.

---

## US-01 | User Registration

### Acceptance Criteria

- CA-01-1: The user can register with a valid email and password  
- CA-01-2: Required fields are validated  
- CA-01-3: Duplicate emails are not allowed  
- CA-01-4: The user is redirected after successful registration  

### Test Cases

| ID       | Test Case | Expected Result | Status |
|----------|----------|----------------|--------|
| CP-01-1  | Given the user is on the registration form, when they enter name, valid email, and password and click "Register", the account should be created and the user redirected to login | Successful redirection to login | ✅ Pass |
| CP-01-2  | Given the user is on the registration form, when they leave required fields empty and click "Register", an error message should be displayed | Validation message is visible | ✅ Pass |
| CP-01-3  | Given an account already exists with the email "miguel@test.com", when another user tries to register with the same email, an error should be displayed | "Email already registered" message | ✅ Pass |
| CP-01-4  | Given the registration is successful, when the system processes the request, the user should be redirected to the login screen | Redirection to /login | ✅ Pass |

---

## US-02 | User Login

### Acceptance Criteria

- CA-02-1: The user can log in with valid credentials  
- CA-02-2: An error is shown for invalid credentials  
- CA-02-3: The session is successfully created  

### Test Cases

| ID       | Test Case | Expected Result | Status |
|----------|----------|----------------|--------|
| CP-02-1  | Given the user has a registered account, when they enter correct email and password and click "Login", they should be redirected to the Dashboard | Redirection to Dashboard with token in localStorage | ✅ Pass |
| CP-02-2  | Given the user is on the login page, when they enter an incorrect password and click "Login", an error message should be displayed | "Invalid email or password" message visible | ✅ Pass |
| CP-02-3  | Given the user enters an email that does not exist, when they click "Login", an error message should be displayed | Error message visible | ✅ Pass |
| CP-02-4  | Given the user logs in successfully, when inspecting the browser localStorage, a JWT token should be present | JWT token stored in localStorage | ✅ Pass |

---

## US-03 | User Logout

### Acceptance Criteria

- CA-03-1: The user can successfully log out  
- CA-03-2: The session is properly terminated  

### Test Cases

| ID       | Test Case | Expected Result | Status |
|----------|----------|----------------|--------|
| CP-03-1  | Given the user is authenticated in the Dashboard, when they click "Logout" in the navbar, they should be redirected to login | Redirection to /login | ✅ Pass |
| CP-03-2  | Given the user logs out, when inspecting the browser localStorage, the JWT token should no longer be present | localStorage without token | ✅ Pass |
| CP-03-3  | Given the user has logged out, when they try to manually access /dashboard, they should be redirected to login | Route protection enforced | ✅ Pass |

---

## US-05 | Create User Profile

### Acceptance Criteria

- CA-05-1: The user can enter training goals  
- CA-05-2: Profile information is saved correctly  

### Test Cases

| ID       | Test Case | Expected Result | Status |
|----------|----------|----------------|--------|
| CP-05-1  | Given the user is on the Dashboard, when they click "Edit Profile", enter their training goals, and save, a confirmation message should be displayed | "Profile updated successfully" alert | ✅ Pass |
| CP-05-2  | Given the user saved their goals, when they reload the page and open the profile again, the goals should be persisted | Goals stored in DynamoDB | ✅ Pass |

---

## US-07 | Create Workout Plan

### Acceptance Criteria

- CA-07-1: The user can create a workout plan  
- CA-07-2: The plan is associated with the user  
- CA-07-3: The plan is stored correctly  

### Test Cases

| ID       | Test Case | Expected Result | Status |
|----------|----------|----------------|--------|
| CP-07-1  | Given the user is on the Dashboard, when they click "+ Add" in workouts, fill out the form, and save, the workout should appear in the list | Workout visible in the list | ✅ Pass |
| CP-07-2  | Given the user created a workout, when they reload the page, the workout should still be visible | Workout persisted in DynamoDB | ✅ Pass |
| CP-07-3  | Given the workout is created, when checking the database, it should contain the authenticated user's userId | userId field present | ✅ Pass |

---

## US-12 | Register Supplement

### Acceptance Criteria

- CA-12-1: The user can add a supplement with name and dosage  
- CA-12-2: Supplement data is stored correctly  

### Test Cases

| ID       | Test Case | Expected Result | Status |
|----------|----------|----------------|--------|
| CP-12-1  | Given the user is on the Dashboard, when they click "+ Add" in supplements, enter name and dosage, and save, it should appear in the list | Supplement visible in the list | ✅ Pass |
| CP-12-2  | Given the user created a supplement, when they reload the page, the supplement should still be visible | Supplement persisted in DynamoDB | ✅ Pass |
| CP-12-3  | Given the form has required fields, when the user tries to submit without name or dosage, the form should not be submitted | Required field validation enforced | ✅ Pass |

---

## Execution Summary

| User Story | Test Cases Designed | Test Cases Executed | Test Cases Passed | Bugs Reported |
|------------|-------------------|--------------------|-------------------|---------------|
| US-01      | 4                 | 4                  | 4                 | 0             |
| US-02      | 4                 | 4                  | 4                 | 0             |
| US-03      | 3                 | 3                  | 3                 | 0             |
| US-05      | 2                 | 2                  | 2                 | 0             |
| US-07      | 3                 | 3                  | 3                 | 0             |
| US-12      | 3                 | 3                  | 3                 | 0             |
| **Total**  | **19**            | **19**             | **19**            | **0**         |