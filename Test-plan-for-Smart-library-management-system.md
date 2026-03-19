# Test Strategy and Test Cases

## Strategy
- Manual testing via console UI.
- Each test maps to a requirement ID (FR/NFR).
- Record expected vs actual and note fixes/re-tests.

## Test Cases

| ID | Requirement | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| T1 | FR1 | 1. Run program. 2. Enter username "alice" and password "pass1". | Member menu shown. | Member menu displayed. | Pass |
| T2 | FR1 | 1. Run program. 2. Enter username "alice" and password "wrong". | "Invalid credentials." displayed. | "Invalid credentials." displayed. | Pass |
| T3 | FR2 | 1. Login as alice/pass1. 2. Select option 1 (Search by title). 3. Enter "Clean". | Book list includes "Clean Code". | B001 listed as "Clean Code". | Pass |
| T4 | FR2 | 1. Login as alice/pass1. 2. Select option 2 (Search by author). 3. Enter "Bloch". | Book list includes "Effective Java". | B002 listed as "Effective Java". | Pass |
| T5 | FR3, C1 | 1. Login as alice/pass1. 2. Borrow books B002–B006 via option 3. 3. Attempt to borrow a 6th book. | 6th borrow blocked with "Borrow limit reached." | 6th borrow returned "Borrow limit reached." | Pass |
| T6 | FR4 | 1. Login as alice/pass1. 2. Select option 4 (Return). 3. Enter "B001". | "Return successful." and status changes to AVAILABLE. | "Return successful." displayed. | Pass |
| T7 | FR5, C2 | 1. Login as bob/pass2. 2. Select option 5 (Reserve). 3. Enter "B001" (currently borrowed). | Reservation created, status RESERVED. | "Reservation successful." + notify printed. | Pass |
| T8 | FR5 | 1. Ensure B001 is reserved by bob. 2. Login as alice/pass1. 3. Select option 3 (Borrow). 4. Enter "B001". | Blocked with "Book is reserved by another member." | "Book is reserved by another member." displayed. | Pass |
| T9 | FR6, FR7 | 1. Login as lina/lib1. 2. Select option 1 (Add book). 3. Enter ID "B009", title, author. | Book appears in catalog list. | B009 appears in list after add. | Pass |
| T10 | FR6, FR7 | 1. Login as lina/lib1. 2. Select option 2 (Update book). 3. Enter "B009" and new title/author. | Updated fields shown in list. | B009 shows updated title. | Pass |
| T11 | FR6, FR7 | 1. Login as lina/lib1. 2. Select option 3 (Remove book). 3. Enter "B009". | Book not found in list. | B009 removed from list. | Pass |
| T12 | FR8 | 1. Login as lina/lib1. 2. Select option 4 (List overdue loans). | Overdue loans listed. | Overdue loan listed for B001. | Pass |
| T13 | FR9 | 1. Login as adam/admin1. 2. Select option 1 (Add user). 3. Enter role "librarian", ID, name, username "newlib", password. | New account appears in user list. | newlib listed as LIBRARIAN. | Pass |
| T14 | FR9 | 1. Login as adam/admin1. 2. Select option 2 (Remove user). 3. Enter "newlib". | Account no longer in user list. | newlib removed from list. | Pass |
| T15 | FR10 | 1. Login as adam/admin1. 2. Select option 3 (Update rules). 3. Set borrow limit to 2. 4. Login as member and attempt 3rd borrow. | 3rd borrow blocked. | Third borrow blocked after limit set to 2. | Pass |
| T16 | FR11 | 1. Login as alice/pass1. 2. Borrow B002 via option 3. 3. Return B002 via option 4. | Status transitions BORROWED to AVAILABLE. | B002 shows AVAILABLE after return. | Pass |
| T17 | FR12 | 1. Login as alice/pass1. 2. Select option 3 (Borrow). 3. Enter "B002". | Notification printed with due date. | Due date notification printed. | Pass |
| T18 | FR12 | 1. Have bob reserve B001. 2. Login as alice/pass1. 3. Return B001 via option 4. | Reservation notification sent to bob. | "Reservation available" notification printed. | Pass |
| T19 | FR5 | 1. Login as alice/pass1. 2. Select option 5 (Reserve). 3. Enter "B002" (currently AVAILABLE). | "Book is available; please borrow." | "Book is available; please borrow." displayed. | Pass |
| T20 | FR5 | 1. Have alice reserve B001. 2. Select option 5 (Reserve). 3. Enter "B001" again. | "Already reserved." | "Already reserved." displayed. | Pass |
| T21 | NFR2 | Inspect code: User base class with Member, Librarian, Admin subclasses using virtual getRole(). | Inheritance and polymorphism used for role-based design. | Member/Librarian/Admin extend User with role override. | Pass |
