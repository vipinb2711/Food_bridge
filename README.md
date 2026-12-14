# 🍲 Food Bridge

> "Don't waste food when someone is waiting for a meal. Food Bridge connects surplus food with those who need it."

Food Bridge is a web app where **donors** list surplus food, and **people / NGOs in need** and **animal feeders** find it, request it and collect it.

Built with **Streamlit** (interface), **Python** (logic) and **MySQL** (database, through the PyMySQL library).

## Goals

1. **Reduce food wastage:** surplus food is listed before it is thrown away.
2. **Help needy people:** available food reaches underprivileged communities.
3. **Support animal feeders:** food suitable for stray dogs and other animals is shown to them.

## Features

- Sign up and sign in with phone number and password (passwords are stored as salted hashes)
- Three roles: Donor, Person / NGO in need, Animal Feeder
- Donors post food with quantity, safe-to-eat time, area, address and a food safety confirmation
- Receivers see only food suitable for them (people or animals), soonest expiry first
- Expired food is hidden automatically
- Request, accept and decline flow, with a 4-digit pickup code to confirm collection
- Food can't be over-promised: accepting a request locks the stock
- Optional delivery, and a Google Maps link to the pickup address
- Receivers can report spoiled or unsafe food
- Impact page: meals delivered, food saved, live listings, pickups, donors, people served, top donors

## Project structure

```
Food_bridge/
├── app.py                 # The whole application (Streamlit + Python + MySQL)
├── setup.sql              # Creates the MySQL database and user (run once)
├── requirements.txt       # Python libraries needed
├── FoodBridge_App.ipynb   # Google Colab version (app + start-up cell)
├── .gitignore             # Files Git should ignore (.venv, logs)
└── README.md              # This file
```

### Inside `app.py`

| Section | What it does |
|---|---|
| Settings (`DB`, `SCHEMA`) | MySQL connection details and the three table definitions |
| Database helpers (`query`, `execute`, `init_db`) | Connect with PyMySQL, run SQL, create tables on first run |
| Actions (`register`, `login`, `add_food`, `request_food`, `accept_request`, `collect`, ...) | The business rules |
| Screens (`page_home`, `page_account`, `page_donate`, `page_find`, `page_my_food`, `page_my_requests`, `page_impact`) | Each page the user sees |
| `main()` | Sets up the menu for the signed-in role and shows the chosen page |

### Database tables

| Table | Holds |
|---|---|
| `fb_users` | name, phone, role, password hash |
| `fb_food` | donor, food name, type, suitable for, quantity, available, best-before time, area, address, notes |
| `fb_requests` | food, receiver, quantity, delivery, pickup code, status, report |

The tables are created automatically the first time the app starts.

## How to run on your computer (Windows + VS Code)

### 1. Install

- [Python 3.13](https://www.python.org/downloads/windows/) (tick **Add python.exe to PATH**). Very new versions such as 3.15 may be blocked by Windows security.
- [MySQL Community Server](https://dev.mysql.com/downloads/installer/) (remember the root password you set)
- [VS Code](https://code.visualstudio.com/)

### 2. Create the database (once)

Open **MySQL Workbench**, connect with your root password, choose **File → Open SQL Script**, select `setup.sql` and click the ⚡ button. Or paste this:

```sql
CREATE DATABASE IF NOT EXISTS foodbridge CHARACTER SET utf8mb4;
CREATE USER IF NOT EXISTS 'foodbridge'@'localhost' IDENTIFIED BY 'foodbridge123';
GRANT ALL ON foodbridge.* TO 'foodbridge'@'localhost';
```

### 3. Install the libraries (once)

In VS Code, open the project folder, then **Terminal → New Terminal**:

```
py -3.13 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

### 4. Start the app

```
.venv\Scripts\python -m streamlit run app.py
```

Open **http://localhost:8501**. Press **Ctrl + C** in the terminal to stop it.

> Don't use VS Code's ▶ Run button. Streamlit apps must be started with `streamlit run`.

### 5. Try it

1. Click **➕ Load demo data** in the sidebar.
2. Sign in with a demo account. The password for all of them is `demo123`.

| Role | Phone |
|---|---|
| Donor | 9000000001 |
| Person / NGO in need | 9000000002 |
| Animal feeder | 9000000003 |

## Demo walkthrough

1. **Donor:** open **Donate food**, post some food.
2. **NGO or feeder:** open **Find food** and request it.
3. **Donor:** open **My food and requests** and click **Accept**.
4. **Receiver:** open **My requests** and note the 4-digit pickup code.
5. **Donor:** enter the code and click **Confirm pickup**.
6. Open **Impact** to see the numbers go up.

## Run on Google Colab (temporary)

Upload `FoodBridge_App.ipynb` to [Google Colab](https://colab.research.google.com), run **Step 1**, then **Step 2**, and open the link it prints. Data in Colab is lost when the session ends.

## Using a different MySQL setup

The app reads these environment variables. The defaults match `setup.sql`.

| Variable | Default |
|---|---|
| `MYSQL_HOST` | `localhost` |
| `MYSQL_PORT` | `3306` |
| `MYSQL_USER` | `foodbridge` |
| `MYSQL_PASSWORD` | `foodbridge123` |
| `MYSQL_DATABASE` | `foodbridge` |

## Troubleshooting

| Problem | Fix |
|---|---|
| "Cannot connect to MySQL" | Start the MySQL service and run `setup.sql` |
| `streamlit` or `pymysql` not found | Run the install command in step 3 |
| "Session state does not function" warning | You started it without `streamlit run`; use step 4 |
| "Application Control policy has blocked this file" | Use Python 3.13 in a `.venv` as in step 3 |

## Limitations and future scope

This is a prototype. It has no phone verification (OTP), notifications, live map or distance search, and food safety relies on the donor's confirmation. Planned: OTP sign-in, maps and distance, SMS alerts, volunteer delivery, verified donors, and a cloud-hosted database and mobile app.

## Security note

The demo password and database password in this project are for local testing only. Change them before sharing the app with real users.
