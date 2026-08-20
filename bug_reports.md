# Bug Reports - DemoQA Book Store

## BUG-001

**Title:** POST /Account/v1/GenerateToken returns 200 instead of 400 when credentials are invalid

**Context:**
- API: demoqa.com
- Documentation: Swagger UI
- Tool: Postman v11
- Test date: 08/11/2026

**Steps:**
1. Send a POST request to /Account/v1/GenerateToken with the following body:
   `{ "userName": "nonexistent_user_11082026", "password": "Korol123!" }`
2. View the response code
3. Send the same request with an existing username and a deliberately incorrect password:
   `{ "userName": "<existing username>", "password": "WrongPass1!" }`

**Actual result:** Response code 200. Body: token: null, expires: null, status: "Failed", result: "User authorization failed."

**Expected result:** Response code 400. The body contains the code and message fields.
Source: Swagger, POST /Account/v1/GenerateToken - Responses - 400 Error.

**Severity:** Minor

**Screenshots:**

![Postman response](screenshots/bug-001-postman-response.png)

![Swagger documentation](screenshots/bug-001-swagger-400.png)

## BUG-002

**Title:** Error message on invalid registration disappears from the screen after about one second

**Context:**
- Site: demoqa.com
- Test date: 08/11/2026

**Steps:**
1. Open demoqa.com
2. Click the "Register an Account" button
3. Fill in the fields with your information
4. In the password field, enter "Jame123!"
5. Click the "Register" button

**Actual result:** After clicking "Register", an error message about invalid registration appears for about 1 second and then disappears from the registration page.

**Expected result:** The error message stays on the screen until the user corrects the information.

**Severity:** Minor

## BUG-003

**Title:** The list of books is not updated after clicking "Delete All Books"

**Context:**
- Site: demoqa.com
- Test date: 08/11/2026

**Steps:**
1. Open demoqa.com
2. Log in with valid credentials
3. Go to the "Book Store" page
4. Add a book from the list
5. Go to the "Profile" page
6. Click the "Delete All Books" button and confirm

**Actual result:** Nothing happens on the page: the books are not removed from the list and the confirmation banner stays on the screen. After refreshing the page (F5) the books are gone, so the deletion was successful on the server.

**Expected result:** The confirmation message disappears and the books are removed from the list.

**Severity:** Minor
