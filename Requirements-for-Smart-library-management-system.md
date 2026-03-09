# SLMS Requirements

## Scope
Console-based SLMS with in-memory storage.

## Assumptions
- Users authenticate with username/password.
- Seed data is provided.

## Functional Requirements
- Members can log in and view active loans.
- Members can search by title or author.
- Members can borrow books within limit.
- Members can return books.
- Members can reserve borrowed books.
- Librarians can add books.
- Librarians can update books.
- Librarians can remove books.
- Librarians can view catalog.
- Librarians can view overdue books.
- Admins can create member accounts.
- Admins can remove accounts.
- Admins can configure rules:
  - Borrow limit
  - Loan duration
  - Reservation expiry
  - Late penalty

## Non-Functional Requirements
- System responds within 1 second.
- Uses object-oriented design.
- Code is readable and well-structured.
- Input validation prevents invalid operations.

## Constraints
- Borrow limit: 5 books.
- Reservation expiry: 3 days.
- Loan period: 14 days.
- Book status: Available, Borrowed, Reserved.


