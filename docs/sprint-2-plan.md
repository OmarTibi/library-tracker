# Sprint 2 Plan

## Sprint Information
**Sprint Number:** 2
**Duration:** 2 weeks
**Start Date:** December 21, 2026
**End Date:** January 4, 2027
**Team Capacity:** 20 hours (13 story points)

## Sprint Goal
Users can add new books, search the library catalog, and borrow or return books seamlessly through the Java console application.

## Selected User Stories

### Story #1: Search and View Book Catalog
**Points:** 5
**Assigned to:** Omar Al-Tibi, Mahmoud Dalloul
**Priority:** Must-Have
**Description:**
As a student, I want to search for books by title, author, or ISBN, so that I can quickly check if a book is available in the library.
**Tasks:**
- [ ] Implement search logic by title, author, and ISBN - Omar Al-Tibi
- [ ] Create formatted console output table for displaying books - Mahmoud Dalloul
- [ ] Handle cases where no matching books are found - Omar Al-Tibi
- [ ] Write unit tests for search functionality - Khalil Hassouna
**Acceptance Criteria:**
1. Given there are books in the library system When I search by a valid title or author Then I should see a list of matching books with their status (Available/Borrowed)
2. Given I enter a keyword that matches no books When I perform a search Then I should see "No books found matching your search"

---

### Story #2: Borrow a Book
**Points:** 5
**Assigned to:** Khalil Hassouna, Omar Al-Tibi
**Priority:** Must-Have
**Description:**
As a student, I want to borrow an available book using its ID/ISBN, so that I can check it out and read it.
**Tasks:**
- [ ] Update Book model to track borrower info and due date - Khalil Hassouna
- [ ] Implement borrow logic and update book availability status - Khalil Hassouna
- [ ] Save updated book state to data file - Omar Al-Tibi
- [ ] Write unit tests for borrowing flow - Mohammad Al-Jerjawy
**Acceptance Criteria:**
1. Given a book is marked as "Available" When I select to borrow it with a valid student ID Then the status should change to "Borrowed" and a confirmation message should appear
2. Given a book is already "Borrowed" When I try to borrow it Then I should see "Sorry, this book is currently unavailable"

---

### Story #3: Return a Book
**Points:** 3
**Assigned to:** Mahmoud Dalloul, Mohammad Al-Jerjawy
**Priority:** Must-Have
**Description:**
As a student, I want to return a borrowed book to the system, so that it becomes available for other students to borrow.
**Tasks:**
- [ ] Implement return book menu option in console UI - Mahmoud Dalloul
- [ ] Reset book status to "Available" and clear borrower record - Mahmoud Dalloul
- [ ] Update data storage file after return - Mahmoud Dalloul
- [ ] Write unit tests for returning books - Mohammad Al-Jerjawy
**Acceptance Criteria:**
1. Given a book is currently "Borrowed" When I enter its ID in the Return menu Then its status should update to "Available" and display "Book returned successfully"
2. Given a book is already "Available" When I attempt to return it Then I should see "Error: This book is not currently borrowed"

---

## Definition of Done
A story is considered done when:
- [ ] All tasks completed
- [ ] Code follows Java coding standards
- [ ] All acceptance criteria met
- [ ] Unit tests written and passing (minimum 70% coverage)
- [ ] Integration tests pass
- [ ] Code reviewed by at least one team member
- [ ] Pull request approved
- [ ] Merged to main branch
- [ ] Manually tested by Product Owner (Omar Al-Tibi)
- [ ] No critical bugs
- [ ] Documentation updated (if needed)

## Sprint Schedule

### Week 1 (Days 1-7)
**Monday:**
- Sprint 2 planning meeting (1 hour)
- Start Story #1: Search and View Book Catalog

**Wednesday:**
- Daily standup (15 min)
- Continue Story #1 & Begin Story #2: Borrow a Book

**Friday:**
- Daily standup (15 min)
- Complete Story #1 & Progress on Story #2

**Weekend:**
- Continue work on Story #2 & Start Story #3: Return a Book

### Week 2 (Days 8-14)
**Monday:**
- Daily standup (15 min)
- Complete Story #2 & Continue Story #3

**Wednesday:**
- Daily standup (15 min)
- Complete Story #3 & Begin testing and bug fixing

**Friday:**
- Final testing
- Sprint review preparation
- Sprint review meeting (1 hour)
- Sprint retrospective (45 min)

## Daily Standup Schedule
**Time:** 8:00 PM
**Days:** Monday, Wednesday, Friday
**Duration:** 15 minutes maximum
**Location:** Discord / WhatsApp Call
**Format:**
Each member answers:
1. What did I complete since last standup?
2. What will I work on next?
3. Any blockers or help needed?

## Sprint Review Plan
**Date/Time:** January 4, 2027 - 12:00 PM
**Attendees:** Team + Instructor (Product Owner)
**Agenda:**
1. Review sprint goal - Mohammad Al-Jerjawy (Scrum Master) (5 min)
2. Demo completed features - Developers (30 min)
   - Story #1: Search and View Book Catalog
   - Story #2: Borrow a Book
   - Story #3: Return a Book
3. Review incomplete work - Team (5 min)
4. Get feedback - Instructor (15 min)
5. Discuss next sprint priorities - Omar Al-Tibi & Instructor (5 min)

## Sprint Retrospective Plan
**Date/Time:** January 4, 2027 - 1:00 PM
**Attendees:** Team only
**Format:**
1. What went well?
2. What didn't go well?
3. What will we improve?
4. Action items for Sprint 3

## Risks and Mitigation
**Risk 1: Team member unavailable**
- Mitigation: Pair programming, knowledge sharing, documented code

**Risk 2: Technical complexity higher than estimated**
- Mitigation: Ask for help early, reduce scope if needed

**Risk 3: Integration issues**
- Mitigation: Integrate early and often, pull from main frequently

**Risk 4: Time constraints (other courses, exams)**
- Mitigation: Communicate early, adjust workload if needed

## Communication Plan
**Daily:**
- Check WhatsApp group
- Update progress on GitHub
- Move cards on project board

**Monday/Wednesday/Friday:**
- 15-minute standup

**As Needed:**
- Technical discussions on GitHub issues
- Pair programming sessions
- Code review

**Weekly:**
- Sprint ceremonies (planning, review, retro)

## Success Metrics
Sprint 2 will be successful if:
- [ ] Sprint goal achieved
- [ ] All selected stories completed (13 points)
- [ ] All acceptance criteria met
- [ ] Working software demonstrated
- [ ] No major bugs
- [ ] Good code quality (reviews passed)
- [ ] Test coverage ≥ 70%
- [ ] Team learned and improved
- [ ] Ready to start Sprint 3

## Notes
Data persistence will continue using the existing `/data` directory structure before migrating to a full database if needed in later sprints.

---

**Prepared by:** Mohammad Al-Jerjawy (Scrum Master)
**Date:** December 21, 2026
**Reviewed by Team:** Omar Al-Tibi, Mohammad Al-Jerjawy, Mahmoud Dalloul, Khalil Hassouna

**Team Commitment:**
We commit to working together, communicating openly, supporting each other, and delivering our best work this sprint.

**Signatures:**
Omar Al-Tibi (Team Lead / Product Owner) - Dec 21, 2026
Mohammad Al-Jerjawy (Scrum Master) - Dec 21, 2026
Mahmoud Dalloul (Developer) - Dec 21, 2026
Khalil Hassouna (Developer) - Dec 21, 2026
