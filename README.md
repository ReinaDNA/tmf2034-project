# FitLife Wellness Centre Database System
Database system for FitLife Wellness Centre (UNIMAS TMF2034 — Database Concept and Design, Group 8).

## Problem
Wellness centres often track members, subscriptions, trainers, classes, and payments separately, making address data inconsistent, losing historical trainer assignments, and complicating reporting.

## Solution
FitLife Wellness Centre Database System uses a 3NF relational database with web-based management and reporting pages to keep records consistent, track time-variant trainer assignments, and generate SQL summary views.

## Features
- CRUD management for Members, Memberships, Enrolments, Trainers, Program Trainer, Programs, Classes, Payments, and Postcodes
- Payment history filtering by Cash, Card, and Online
- Time-variant trainer-program assignment tracking (`Start_Date`, `End_Date`)
- Data manipulation reports: Member Activity Summary, Class Schedule, Trainer Performance Report, Membership Fee Report, and Top 5 Most Popular Programs

## Demo
- Report & ERD: `Team08_103615_102511_104462_106256_106704_Report.pdf` (Crow's Foot ERD on page 2, screenshots on pages 4–12)

## Tech Stack
- Database: Relational SQL database (3NF schema; specific DBMS not stated in report)
- Frontend / App: Web-based management UI (specific framework/language not stated in report)

## Installation
1. Clone the repository
```bash
git clone <YOUR_REPO_URL>
cd <YOUR_REPO_FOLDER>
```
2. Load the SQL schema file from the repo into your database server (exact filename and command not listed in report).
3. Configure your database connection and run the app per the repo's entry point (avoid committing credentials or personal dummy data).

## How to Use
1. Start the app and open a module page (Members, Membership, Enrolment, Trainers, Program Trainer, Program, Classes, Payments, or Postcodes).
2. Use the navigation links (`Home`, `Add`, `View`, `Delete`) and row `Update` actions to manage records.
3. Open **Data Manipulation** to inspect summaries, schedules, trainer metrics, fee totals, and top programs.

## Team
- Chan Huan Yee - 103615
- Darren Huang Huat Yao - 102511
- Jacky Bong Chun Wui - 104462
- Seng Zhi Jie - 106256
- William Tan Jun Khai - 106704

## Future Improvements
- Document the exact SQL schema filename, DBMS setup, and startup commands
- Expand reporting and payment workflows (none explicitly listed in report)
