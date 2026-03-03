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


END LOOP
