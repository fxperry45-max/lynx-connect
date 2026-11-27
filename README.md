# Lynx Connect PHP backend

## Requirements

- PHP 8.1 or later
- PHP PDO SQLite extension enabled (`pdo_sqlite`)

## Run locally

Open PowerShell in this project folder and start PHP's built-in server:

```powershell
php -S 127.0.0.1:8000 -t .
```

Then open `http://127.0.0.1:8000/LYNX%20HTML/login.html`. Do not open the HTML files with `file://`; the pages need the PHP server for API requests.

The SQLite database is created on first API request at `../lynx-data/lynx.sqlite`, outside the public web root. Back up that file to preserve accounts, posts, likes, comments, and messages.

## Connected features

- Sign-up and sign-in use PHP sessions and hashed passwords.
- Text, photo, link, and poll posts are saved and displayed in Home and News.
- Likes and comments on database-backed posts are saved per account.
- Messages to the existing sample contacts are saved per account and loaded when that conversation is opened.

The contact list is still the website's fixed demo list, not a user directory or real-time user-to-user messaging system. Existing sample cards hard-coded in Home remain demo content; posts created through the composer are the database-backed feed content.
