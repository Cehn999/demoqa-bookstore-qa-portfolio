# UI Test Cases - DemoQA Book Store

## TC-001

**Title:** Add a book to a collection
**Preconditions:** Logged in with valid credentials, on the Book Store page
**Test Data:** Username: kirya777, Password: Test123!

**Steps:**
1. Go to the "Book Store" page
2. Open the book "Git Pocket Guide"
3. Click the "Add" button

**Expected Result:** The book is added to the collection

## TC-002

**Title:** Add Several Books to a Collection
**Preconditions:** Logged in with valid credentials, on the demoqa.com website 
**Test Data:** Username: kirya777, Password: Test123!

**Steps:**
1. Go to the "Book Store" page
2. Open the book "Git Pocket" Guide
3. Click the "Add" button
4. Return to the list
5. Repeat for the next book

**Expected Result:** The books are added to the collection

## TC-003

**Title:** Displaying Books in a Collection
**Preconditions:** Logged in with valid credentials, on the demoqa.com website
**Test Data:** Username: kirya777, Password: Test123!

**Steps:**
1. Go to the "Book Store" page
2. Open the book "Learning JavaScript Design Patterns"
3. Click the "Add" button
4. Go to the "Profile" page

**Expected Result:** The book has been added to the collection and is displayed in the "Books" list

## TC-004

**Title:** Removing a Single Book from a Collection
**Preconditions:** Logged in with valid credentials, on the demoqa.com website
**Test Data:** Username: kirya777, Password: Test123!

**Steps:**
1. Go to the "Book Store" page
2. Open the book "Learning JavaScript Design Patterns"
3. Click the "Add" button
4. Go to the "Profile" page
5. Click the trash can icon next to the book

**Expected Result:** The book has been removed from the collection

## TC-005

**Title:** Removing Multiple Books from a Collection
**Preconditions:** Logged in with valid credentials, on the demoqa.com website
**Test Data:** Username: kirya777, Password: Test123!

**Steps:**
1. Go to the "Book Store" page
2. Open the book "You Don't Know JS"
3. Click the "Add" button
4. Return to the list
5. Repeat for the next book
6. Go to the "Profile" page
7. Click the "Delete All Books" button
8. Confirm

**Expected Result:** The books have been removed from the collection

## TC-006

**Title:** Displaying Books After Refreshing the Page
**Preconditions:** Logged in with valid credentials; the book "You Don't Know JS"
has been added to the collection and is displayed on the "Profile" page
**Test Data:** Username: kirya777, Password: Test123!

**Steps:**
1. Go to the "Profile" page
2. Refresh the page

**Expected Result:** The book is still displayed in the collection

## TC-007

**Title:** Displaying Books After "Log Out"
**Preconditions:** Logged in with valid credentials; the book "You Don't Know JS" 
has been added to the collection and is displayed on the "Profile" page
**Test Data:** Username: kirya777, Password: Test123!

**Steps:**
1. Click the "Log out" button
2. Enter valid credentials in the fields
3. Click the "Log in" button
4. Go to the "Profile" page

**Expected Result:** The book is still displayed in the collection

## TC-008

**Title:** Adding the Same Book Twice to a Collection
**Preconditions:** Logged in with valid credentials, on the demoqa.com website
**Test Data:** Username: kirya777, Password: Test123!

**Steps:**
1. Go to the "Book Store" page
2. Open the book "You Don't Know JS"
3. Click the "Add" button
4. Repeat the action

**Expected Result:** After repeating the action, an alert appears with the text "Book already present in your collection!"