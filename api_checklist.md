# API Checklist - DemoQA Book Store

## POST/Account/v1/User

1. Create an Account
2. Create an Account (short, no special characters, no numbers)
3. Create an Account with a blank field
4. Create an Account with a username that is already taken

## POST/Account/v1/GenerateToken

1. Get a token
2. Get a token with a non-existent username and password

## POST/Account/v1/Authorized

1. Log In
2. Log In with Invalid Credentials

## GET/BookStore/v1/Books

1. Browse the book catalog

## GET/BookStore/v1/Book

1. View a book by its existing number
2. View a book by a non-existent number

## POST/BookStore/v1/Books

1. Add books to a user's collection
2. Add a book that doesn't exist
3. Add the same book twice
4. Add a book with an invalid token
5. Add a book without a token

## PUT/BookStore/v1/Books/{ISBN}

1. Replace a book from the catalog
2. Replace a book that does not exist
3. Replace a book without a token

## GET/Account/v1/User/{UUID}

1. Get a user's book list
2. Get the book list for a nonexistent user
3. Get a book list without a token
4. Request another user's profile using your own token

## DELETE/BookStore/v1/Book

1. Removing a Book from a Collection
2. Removing a Book That Doesn't Exist
3. Removing a Book Without a Token

## DELETE/BookStore/v1/Books

1. Delete all books from the collection
2. Delete all books without a token