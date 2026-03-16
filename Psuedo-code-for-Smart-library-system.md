# Pseudocode

## Main Program Flow

seed books, users, and rules<br>

loop
  prompt login (username, password) <br>
  if authenticate fails -> show error and continue<br>
  if role == Member -> show member menu<br>
  if role == Librarian -> show librarian menu<br>
  if role == Admin -> show admin menu<br>
  if user chooses logout -> return to login<br>

end loop

## Borrow Book

function borrowBook(member, bookId, today):<br>

  book = catalog.findById(bookId)
  if book not found -> return "Book not found"<br>
  expire reservations older than rules.reservationExpiryDays<br>
  if book.status == RESERVED and reservation not by member -> return "Book reserved"<br>
  if book.status == BORROWED -> return "Book already borrowed"<br>
  if member.activeLoansCount >= rules.borrowLimit -> return "Borrow limit reached"<br>

  dueDate = today + rules.loanDays<br>
  create new Loan(book, member, today, dueDate)<br>
  mark book.status = BORROWED<br>
  notify(member, "Borrowed with due date " + dueDate)<br>
  return "Borrowed successfully"<br>

## Return Book

function returnBook(member, bookId, today):<br>

  loan = find active loan by member and bookId<br>
  if not found -> return "Loan not found"<br>
  mark loan.returned = true<br>
  if reservations exist for book -> book.status = RESERVED<br>
  notify(nextMember, "Reservation available")<br>
  else -> book.status = AVAILABLE<br>
  return "Return successful"<br>

## Reserve Book

function reserveBook(member, bookId, today):<br>

  book = catalog.findById(bookId)<br>
  if book not found -> return "Book not found"<br>
  if book.status == AVAILABLE -> return "Book available; please borrow"<br>
  if member already reserved this book -> return "Already reserved"<br>
  create Reservation(book, member, today)<br>
  book.status = RESERVED<br>
  notify(member, "Reservation placed")<br>
  return "Reservation successful"<br>

## Overdue Report

function getOverdueLoans(today):<br>

  overdue = []<br>
  for each loan in loans:<br>
    if not loan.returned and loan.dueDate < today:<br>
      add loan to overdue<br>
  return overdue<br>

