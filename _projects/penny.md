---
layout: page
title: Penny
description: A Flask expense tracker for college students, built with a team of three
img: assets/img/penny-expenses.png
importance: 2
category: web
---

**[Source code](https://github.com/Dan1731/ExpenseTracker)**

**Role:** Developer on a team of three, with Miles Devine and Claudia Vargas<br>
**Timeline:** 10 weeks, September–December 2026, software development coursework<br>
**Stack:** Python, Flask, Jinja, SQLite, SQLAlchemy, HTML/CSS, Plotly, unittest

Penny is a web app that helps college students record, organize, and understand their spending. Users create an account, log expenses by category, and see where their money goes on a dashboard. I built the user profile page, the navigation shared across the app, and the session handling that keeps users signed in as they move between pages.

<img src="{{ '/assets/img/penny-expenses.png' | relative_url }}" alt="Penny's expense table, with a navigation sidebar, summary cards for total expenses, transactions, and largest expense, search and filter controls, and a list of expenses" style="width: 100%; height: auto;" />

_The expense table, built by Claudia, inside the navigation sidebar I built. All screenshots show made-up data._

---

## The problem

College students juggle classes, work, and social lives, and their spending is often scattered across different apps. We wanted one place to record expenses and turn them into something useful.

We agreed on a small first version: accounts, adding and editing expenses, an expense history, and a dashboard. Income tracking, debt tools, and social features went on the list for later.

## Who built what

| Team member    | Main contributions                                                                             |
| :------------- | :--------------------------------------------------------------------------------------------- |
| **Me**         | Profile page, navigation sidebar, sessions and logout, first dashboard page, dashboard research |
| Miles Devine   | Database models, add-expense and category forms, dashboard queries and charts                  |
| Claudia Vargas | Sign-in and sign-up, expense table, editing and deleting expenses, sign-up and expense tests   |

I also drafted our first user stories and wrote most of our weekly status reports.

---

## What I built

### User profile page

The profile page lets users view and update their name, username, and email. I built it end to end: the Flask route, the Jinja template, and the styling.

The route checks each change before saving. It rejects an empty username, a username someone else already has, and an email without an @ sign, and it shows the error on the page. After a successful save it redirects, so refreshing the browser doesn't submit the form twice.

<img src="{{ '/assets/img/penny-profile.png' | relative_url }}" alt="Penny's profile page, with a greeting and editable fields for first name, last name, username, and email" style="width: 100%; height: auto;" />

_The profile page._

### Sessions and logout

Early on, signing in checked your password but nothing remembered who you were on the next page. I added session tracking, which stores the user after a successful sign-in, and a logout route that clears it.

Claudia owned the sign-in code, so I added this in the main app file without changing hers. My teammates then used the session in their own pages to send signed-out visitors back to sign-in and to tie each expense to the right person. I also wrote a unit test confirming that logging out clears the session.

### Shared navigation

Each of us was building separate pages, so I made one sidebar template that the signed-in pages extend. A page gets the navigation by adding its content to the template, and a new link only has to be added in one place.

### Choosing a dashboard tool

I researched how to build the spending dashboard and recommended Plotly over Tableau. Tableau dashboards are built around a shared dataset, which made it hard to limit each user to their own expenses. With Plotly, the app builds the charts on each request, using only the signed-in user's data.

I created the first dashboard page and its route. Miles then wrote the queries, charts, and filters.

<img src="{{ '/assets/img/penny-dashboard.png' | relative_url }}" alt="Penny's spending dashboard, with date, amount, and category filters above a bar chart and a pie chart of expenses by category" style="width: 100%; height: auto;" />

_The finished dashboard, with charts and filters by Miles._

---

## How we worked

We met weekly on Zoom and tracked tasks on a Trello board. Splitting the app into separate pages let us work in parallel without waiting on each other. Each feature had its own section of the Flask code, called a blueprint, which kept most of our changes apart.

## What we learned

- **Keep the first version small.** Holding to our original feature list is what let us finish a working app.
- **Check data access on every page.** Late in the project, the expense table was still showing every user's expenses. Miles fixed it, and it taught us that a sign-in check isn't enough: each query also has to filter by user.
- **Merge often, and review before pushing.** A few files and lines were lost in merges and had to be restored.
- **Test as you go.** Writing tests when a feature is finished is easier than adding them at the end.

---

## Known issues

Penny was finished as a course project and isn't in active development. These issues are still open, with the fix I'd make if the project continued:

- **Profile access:** the profile page doesn't check that the visitor owns the account. I'd compare the signed-in user with the requested profile before showing or saving anything. This is the first thing I'd fix.
- **Duplicate emails:** changing your profile email to one that's already in use causes a server error. I'd check for it first and show a message, as the page already does for usernames.
- **Category filter:** the expense table's filter lists custom categories created by other users. I'd limit it to the built-in categories and the user's own.
- **Profile tests:** the unit tests for the profile page are incomplete and don't run. I'd finish them and add cases for the access and email fixes.
- **Small windows:** the sidebar covers part of the add-expense form in windows narrower than about 1,400 pixels. I'd make the layout adjust to the space beside the sidebar.
- **Crowded pie chart:** small categories show up as thin slices with cramped labels. I'd group them into an "Other" slice.
- **Database limits:** SQLite suits a small app but not many users at once. I'd move to a database such as PostgreSQL.

## Future features

- Monthly spending summaries and expense sorting
- Income tracking alongside expenses
- Importing transactions from a bank instead of typing them in
- Password reset
