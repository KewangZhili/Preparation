# 48 — LLD: Library Management System

## 1. Requirements

- Books with multiple copies.
- Members register; can borrow up to N books.
- Loan period; overdue charges.
- Search by author, title, ISBN.
- Reserve a book if all copies out.
- Librarian: add / remove books, manage members.

---

## 2. Entities

- **Book** (catalog metadata; ISBN, title, author).
- **BookCopy** (physical copy; barcode, status).
- **Member** (borrower).
- **Librarian**.
- **Loan** (record of borrow).
- **Reservation**.
- **Catalog** (search).
- **Library** (the whole).

---

## 3. Class skeleton

```java
enum CopyStatus { AVAILABLE, LOANED, RESERVED, LOST }

class Book {
    String isbn;
    String title;
    List<String> authors;
}
class BookCopy {
    String barcode;
    Book book;
    CopyStatus status;
}

class Member {
    String memberId;
    String name;
    int currentLoanCount;
    int loanLimit;
}

class Loan {
    String loanId;
    BookCopy copy;
    Member member;
    LocalDate issuedAt;
    LocalDate dueAt;
    LocalDate returnedAt;
}

class Reservation {
    String resId;
    Book book;
    Member member;
    LocalDateTime reservedAt;
}

class Catalog {
    Map<String, Book> isbnIndex;
    Map<String, List<Book>> authorIndex;
    Map<String, List<Book>> titleIndex;       // simple inverted index by tokens

    List<Book> searchByAuthor(String author);
    List<Book> searchByTitle(String title);
    Book lookupIsbn(String isbn);
}

class Library {
    Catalog catalog;
    Map<String, BookCopy> copies;
    Map<String, Member> members;
    List<Loan> activeLoans;
    Queue<Reservation> reservationsByIsbn;

    public Loan borrow(Member m, String isbn) {
        if (m.currentLoanCount >= m.loanLimit) throw new RuntimeException("Limit reached");
        BookCopy copy = findAvailableCopy(isbn);
        if (copy == null) {
            placeReservation(m, isbn);
            throw new RuntimeException("Reserved instead");
        }
        copy.status = CopyStatus.LOANED;
        m.currentLoanCount++;
        Loan l = new Loan(UUID.randomUUID().toString(), copy, m, LocalDate.now(), LocalDate.now().plusDays(14), null);
        activeLoans.add(l);
        return l;
    }

    public Receipt returnBook(Loan loan) {
        loan.returnedAt = LocalDate.now();
        loan.copy.status = CopyStatus.AVAILABLE;
        loan.member.currentLoanCount--;
        long fine = 0;
        if (loan.returnedAt.isAfter(loan.dueAt)) {
            fine = ChronoUnit.DAYS.between(loan.dueAt, loan.returnedAt) * 100;     // 1 USD/day
        }
        // notify next reservation if any
        notifyReservation(loan.copy.book.isbn);
        return new Receipt(loan, fine);
    }
    // ...
}
```

---

## 4. Concurrency

Multiple librarians + members can act concurrently. Synchronize per-copy operations:
```java
synchronized (copy) {
    if (copy.status != CopyStatus.AVAILABLE) throw ...;
    copy.status = CopyStatus.LOANED;
}
```

---

## 5. Extensions

- Different book types (textbook, fiction) with different loan periods.
- Multiple branches; transfer copies.
- Digital books / audiobooks.

---

**Next:** [49-lld-splitwise](../49-lld-splitwise/)
