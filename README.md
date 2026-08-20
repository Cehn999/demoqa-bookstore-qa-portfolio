# DemoQA Book Store - QA Portfolio

This repository contains testing materials for the DemoQA Book Store, a public demo site for practising web and API testing.

The project involved the UI - where I tested how the buttons worked, the login process, adding books to a collection, and removing them - and the API - where I tested account registration and adding books.

## Tools

- Postman
- Jira
- Confluence
- Swagger UI
- Chrome DevTools
- Git 

## Findings

1. (BUG-001) POST /Account/v1/GenerateToken returns 200 instead of 400 when credentials are invalid
2. (BUG-002) When registering with incorrect information, the error message appears briefly and then disappears; it should remain on the screen so that the user can read it.
3. (BUG-003) When you remove all books from a collection, they aren't actually deleted and the list isn't updated, but when you refresh the page, all the books are removed from the collection.

## Repository Contents

- `ui_checklist.md` - a list of UI checks for the Book Store
- `api_checklist.md` - a list of API checks for the Book Store
- `test_cases.md` - UI test cases for the Book Store
- `bug_reports.md` - UI/API Bugs Found in "The Book Store"
- `screenshots` - Screenshots showing the API bug discovery

## Limitations

1. The Postman collection is not attached, so the API checks cannot be repeated from this repository. 
2. The site has no requirements, so the expected results for the API were taken from Swagger, and the expected results for the UI are assumptions based on common interface behaviour.