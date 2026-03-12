# Test Strategy and Test Cases

## Strategy
- Manual console testing.
- Compare expected vs actual results.

## Test Cases

| ID | Requirement | Steps | Expected Result |
|----|------------|-------|----------------|
| T1 | FR1 | Login with valid credentials | Member menu displayed |
| T2 | FR1 | Login with invalid credentials | "Invalid credentials." |
| T3 | FR2 | Search by title "Clean" | "Clean Code" listed |
| T4 | FR2 | Search by author "Bloch" | "Effective Java" listed |
| T5 | FR3 | Borrow book within limit | Borrow successful |
| T6 | FR4 | Return borrowed book | Status updated to AVAILABLE |
| T7 | FR5 | Reserve borrowed book | Reservation successful |
| T8 | FR5 | Borrow reserved book by another member | Borrow blocked |
| T9  | FR6 | Add book | Book appears in catalog |
| T10 | FR6 | Update book | Updated fields visible |
| T11 | FR6 | Remove book | Book removed from catalog |
| T12 | FR8 | View overdue books | Overdue report displayed |
| T13 | FR9 | Add user | User appears in list |
| T14 | FR9 | Remove user | User removed from list |
| T15 | FR10 | Change borrow limit | Limit enforced |
| T16 | FR11 | Borrow then return book | Status BORROWED → AVAILABLE |
| T17 | FR12 | Borrow book | Due date notification printed |
| T18 | FR12 | Return reserved book | Reservation notification sent |
| T19 | FR5 | Reserve available book | Prompt to borrow instead |
| T20 | FR5 | Duplicate reservation | "Already reserved." |
| T21 | NFR2 | Inspect code structure | Proper inheritance used |
| T22 | NFR4 | Borrow invalid ID | "Book not found." |


