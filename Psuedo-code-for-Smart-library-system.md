### seed users with roles (Member, Librarian, Admin)

LOOP
  prompt login (username, password)

  if username not found
    print "Authentication failed"
    continue loop

  print "Login successful"

  if role == Member
    print "Member menu"
  if role == Librarian
    print "Librarian menu"
  if role == Admin
    print "Admin menu"

### Borrow books

function borrowBook(member, bookId):

book = find book by id

if book not found
return "Book not found"

if book.status == BORROWED
return "Book already borrowed"

mark book.status = BORROWED
return "Borrowed successfully"

### Borrow limits with due dates

define rules:
  borrowLimit = 3
  loanDays = 14

function borrowBook(member, bookId, today):

  book = find book by id
  if book not found -> return "Book not found"

  if member.activeLoansCount >= borrowLimit
    return "Borrow limit reached"

  dueDate = today + loanDays

  create Loan(book, member, today, dueDate)
  mark book.status = BORROWED

  return "Borrowed with due date"

### reservation feature

function reserveBook(member, bookId, today):

  book = find book by id
  if book not found -> return "Book not found"

  if book.status == AVAILABLE
    return "Book available; please borrow"

  if member already reserved this book
    return "Already reserved"

  create Reservation(book, member, today)
  mark book.status = RESERVED

  return "Reservation successful"

### prevent borrowing reserved books 

function borrowBook(member, bookId, today):

  book = find book by id
  if book not found -> return "Book not found"

  if book.status == RESERVED and reservation not by member
    return "Book reserved"

  if book.status == BORROWED
    return "Book already borrowed"

  if member.activeLoansCount >= borrowLimit
    return "Borrow limit reached"

  dueDate = today + loanDays
  create Loan(book, member, today, dueDate)

  mark book.status = BORROWED

  return "Borrowed successfully"


END LOOP
