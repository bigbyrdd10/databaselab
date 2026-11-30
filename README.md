# CSCI 1260 Lab: Databases

**Name:** Jackson Byrd
**Language:** C# with Avalonia
**Build and run:** `dotnet run` opens the window. `dotnet run -- check` prints the lab check.

## What I built

This program is a lost-and-found desk for adding, searching, viewing, and claiming found items. The items are stored in a SQLite database file named `lostandfound.db`, so they remain available when the application closes and reopens.

## One thing that surprised me

I was surprised that all database values can be kept separate from the SQL through parameters, including apostrophes and search text. That makes database access safer and prevents a typed value from changing the SQL statement.
