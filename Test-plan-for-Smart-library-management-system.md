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
