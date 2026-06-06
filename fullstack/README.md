# PRODJET Coding Assignment
## Full Stack Intern

![Fullstack Assignment Reference](./assets/fullstack-assignment-reference.png)

## Project Title
**PRODJET Waitlist Form with Backend Submit**

---

# Assignment

## Problem Statement

Build the **PRODJET Waitlist Form** and connect it with a backend API.

The main focus is:

> Frontend form + backend registration API + success response.

This is not a large application. Keep it simple and complete the core flow first.

---

## User Flow

1. User opens the frontend app.
2. User selects one user type:
   - Student
   - Brand
   - College
3. Based on the selected type, different fields appear.
4. User fills the form.
5. User submits the form.
6. Frontend calls the backend API.
7. Backend validates the request and returns a success response.
8. Frontend shows the success screen using backend response.

---

## Required Frontend Features

The frontend should have:

1. User type selection
2. Conditional fields based on selected user type
3. Form validation
4. Submit button
5. API call to backend
6. Success screen using backend response

---

## User Type Selection

User should be able to select one of the following:

- Student
- Brand
- College

---

## Conditional Fields

### Common Fields

These fields should be shown for everyone:

- Full Name
- Email
- Phone Number

---

### If Student is Selected

Show these fields:

- College Name
- Course / Degree
- Graduation Year
- City

---

### If Brand is Selected

Show these fields:

- Brand Name
- Industry
- Company Size
- Website
- Contact Person Name

---

### If College is Selected

Show these fields:

- College Name
- Designation
- Number of Students
- City
- Official Email

---

## Required Backend Feature

Only one API is required.

```http
POST /waitlist/register
```

---

## Backend Should Do

The backend should:

- Accept form data
- Validate user type
- Validate required fields based on user type
- Generate waitlist number
- Generate referral code
- Return success response

---

## Example Request for Student

```json
{
  "fullName": "Rahul Sharma",
  "email": "rahul@example.com",
  "phoneNumber": "9876543210",
  "userType": "STUDENT",
  "collegeName": "ABC College",
  "course": "B.Tech",
  "graduationYear": 2026,
  "city": "Bangalore"
}
```

---

## Example Request for Brand

```json
{
  "fullName": "Priya Mehta",
  "email": "priya@brand.com",
  "phoneNumber": "9876543210",
  "userType": "BRAND",
  "brandName": "UrbanWear",
  "industry": "Fashion",
  "companySize": "11-50",
  "website": "https://urbanwear.com",
  "contactPersonName": "Priya Mehta"
}
```

---

## Example Request for College

```json
{
  "fullName": "Amit Verma",
  "email": "amit@college.edu",
  "phoneNumber": "9876543210",
  "userType": "COLLEGE",
  "collegeName": "XYZ University",
  "designation": "Placement Officer",
  "numberOfStudents": 1200,
  "city": "Delhi",
  "officialEmail": "placement@xyz.edu"
}
```

---

## Example Success Response

```json
{
  "message": "Registration complete",
  "waitlistNumber": 757,
  "referralCode": "USR757"
}
```

---

## Success Screen

After successful API response, show a simple success screen.

Example:

```txt
Registration Complete!

You are on the PRODJET waitlist.

Waitlist Number: #757
Referral Code: USR757
```

---

## Backend Business Rules

1. User type should be one of:
   - `STUDENT`
   - `BRAND`
   - `COLLEGE`

2. Common fields are required:
   - Full Name
   - Email
   - Phone Number
   - User Type

3. Required fields should be validated based on selected user type.

4. Waitlist number should be generated.

5. Referral code should be generated.

---

## Simple Validation Rules

### For Student

Required:

- College Name
- Course / Degree
- Graduation Year
- City

### For Brand

Required:

- Brand Name
- Industry
- Company Size
- Website
- Contact Person Name

### For College

Required:

- College Name
- Designation
- Number of Students
- City
- Official Email

---

## Bonus Features

Attempt bonus features only after completing the required flow.

| Bonus Feature | Bonus Points |
|---|---:|
| Mobile frame background | 6 |
| Better mobile responsiveness in UI | 5 |
| Simple animations | 3 |
| Prevent duplicate email on backend | 5 |
| Loading and error states on frontend | 4 |
| Better backend validation | 4 |
| TypeScript | 3 |
| Clean API service layer on frontend | 3 |
| Store users in JSON file or database | 5 |

---

## Expected Output

A working full stack application where:

- User can select Student, Brand, or College
- Correct fields appear based on selected user type
- Required field validation works
- Frontend sends data to backend
- Backend validates the request
- Backend returns waitlist number and referral code
- Frontend shows a success screen

---

## Suggested Folder Structure

You may use your own folder structure. This is only a suggestion.

```txt
project/
  frontend/
    src/
      components/
      App.jsx
      main.jsx

  backend/
    src/
      routes/
      controllers/
      services/
      app.js
      server.js
```

---

## Final Note

Please focus on building a working and clean solution first.

Do not spend too much time on perfect styling, animations, or advanced features. Complete the required features first, then move to bonus features.

We are more interested in how you think, structure your code, handle basic cases, connect frontend with backend, and explain your solution.
