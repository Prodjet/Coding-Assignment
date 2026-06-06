# PRODJET Coding Assignment
## Frontend Intern

![Frontend Assignment Reference](./assets/frontend-assignment-reference.png)

## Project Title
**PRODJET Conditional Waitlist Form**

---

# Assignment

## Problem Statement

Build a waitlist form for **PRODJET**.

The main focus is:

> Based on the selected user type, show different form fields.

This is a frontend-only assignment. Backend is not required.

---

## User Flow

1. User opens the page.
2. User selects one user type:
   - Student
   - Brand
   - College
3. Based on the selected type, different fields appear.
4. User fills the form.
5. User submits the form.
6. A simple success screen is shown.

---

## Required Features

### 1. User Type Selection

User should be able to select one of the following:

- Student
- Brand
- College

You can use buttons, cards, radio buttons, or a dropdown.

---

### 2. Conditional Fields

#### Common Fields

These fields should be shown for everyone:

- Full Name
- Email
- Phone Number

---

#### If Student is Selected

Show these fields:

- College Name
- Course / Degree
- Graduation Year
- City

---

#### If Brand is Selected

Show these fields:

- Brand Name
- Industry
- Company Size
- Website
- Contact Person Name

---

#### If College is Selected

Show these fields:

- College Name
- Designation
- Number of Students
- City
- Official Email

---

### 3. Form Validation

Basic validation is enough.

Required validations:

- Full Name should not be empty
- Email should not be empty
- Phone Number should not be empty
- Selected user type fields should not be empty

Advanced validation is optional and will be treated as a bonus.

---

### 4. Submit Button

The form should have a submit button.

If validation fails, show a simple error message.

If validation passes, show the success screen.

---

### 5. Success Screen

After submit, show a simple success screen.

Example:

```txt
Registration Complete!

You are on the PRODJET waitlist.

Waitlist Number: #757
Referral Code: USR757
```

Do not make referral sharing mandatory.

---

## Important Note

Backend is not required for frontend candidates.

You can use:

- Local state
- Hardcoded mock success response
- Static waitlist number
- Static referral code

Example success data:

```txt
Waitlist Number: #757
Referral Code: USR757
Referral Link: prodjet.in/join?ref=USR757
Referrals Joined: 0/3
```

---

## Bonus Features

Attempt bonus features only after completing the required features.

| Bonus Feature | Bonus Points |
|---|---:|
| Mobile frame background | 6 |
| Better mobile responsiveness in UI | 5 |
| Simple animations | 3 |
| Better validation messages | 3 |
| Reusable components | 3 |
| TypeScript | 3 |

---

## Expected Output

A working frontend application where:

- User can select Student, Brand, or College
- Correct fields appear based on selected user type
- Required field validation works
- On submit, a success screen is shown
- Code is clean and easy to understand

---

## Final Note

Please focus on building a working and clean solution first.

Do not spend too much time on perfect styling, animations, or advanced features. Complete the required features first, then move to bonus features.

We are more interested in how you think, structure your code, handle basic cases, and explain your solution.
