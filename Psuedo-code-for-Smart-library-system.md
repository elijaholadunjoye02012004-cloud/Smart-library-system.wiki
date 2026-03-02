seed books
seed users with roles (Member, Librarian, Admin)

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

END LOOP
