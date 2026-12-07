<div align="center">

# 🔄 SkillSwap: Smart Skill Swap Platform

**Teach what you know. Learn what you love.**

A modern Java desktop application where university students exchange skills: one skill for one skill, no money involved.

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/UI-Swing%20%2B%20FlatLaf-4F46E5)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-JUnit%205%20%7C%20TestNG%20%7C%20JMockit-25A162)

</div>

---

## 📖 Table of contents

- [About the project](#-about-the-project)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Tech stack](#-tech-stack)
- [Architecture](#-architecture)
- [Smart matching algorithm](#-smart-matching-algorithm)
- [Database design](#-database-design)
- [Getting started](#-getting-started)
- [Demo accounts](#-demo-accounts)
- [Project structure](#-project-structure)
- [Testing](#-testing)
- [Security](#-security)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## 🎯 About the project

Many students have skills they could share (programming, languages, music, design, public speaking) and skills they want to learn, but they have no organised place to find each other. Paid courses are expensive, and informal chat groups are hard to search and impossible to trust.

**SkillSwap** solves this. Students list what they can **teach** and what they want to **learn**, and the platform ranks every other student by how well your skills complement each other. You then send a swap request, schedule a session, chat, and rate each other after the swap is completed.

> Built as a university project for **Software Construction and Development** (Department of Software Engineering, MUET SZAB Campus Khairpur Mir's).

---

## ✨ Features

| Module | What it does |
|---|---|
| 🔐 **Authentication** | Registration and login with validation, duplicate-email check and **BCrypt** password hashing |
| 📊 **Dashboard** | Stat cards (skills, active swaps, pending requests, rating), swap-activity chart and your top matches |
| 🧠 **My Skills** | Add, edit and delete skills you can teach and want to learn, with category and proficiency level |
| 🔍 **Discover** | Students ranked by a **match score**, live search, category filter, profile card and one-click swap request |
| 🔁 **Swap Requests** | Accept, reject, cancel, **schedule a session** (online or in person), mark complete and rate your partner |
| 💬 **Messages** | One-to-one chat with a conversation list and auto-refresh |
| 📈 **Analytics** | Most taught skills, skills by category and requests over time (JFreeChart) |
| 👤 **Profile** | Profile card, completeness and goal progress bars, editable details and reviews received |

**UI/UX highlights**

- Premium SaaS-style dashboard: navy sidebar, indigo accents, rounded cards, status badges and clean tables
- One reusable **design system** (`Theme`, `StyledButton`, `RoundedPanel`, `StatCard`, `TableView`, `Renderers`, `Dialogs`, `Form`) shared by every screen
- Custom vector icons drawn with Java2D, so they stay sharp at any size
- Responsive layouts (no absolute positioning), empty states, confirmation dialogs, inline validation and a global loading bar
- All database work runs off the Swing thread, so the UI never freezes

---

## 🖼 Screenshots

> Add your screenshots to `docs/screenshots/` using the file names below and they will appear here.

| Login | Dashboard |
|:---:|:---:|
| ![Login](docs/screenshots/login.png) | ![Dashboard](docs/screenshots/dashboard.png) |
| **Discover** | **Swap Requests** |
| ![Discover](docs/screenshots/discover.png) | ![Swap Requests](docs/screenshots/swaps.png) |
| **Messages** | **Analytics** |
| ![Messages](docs/screenshots/messages.png) | ![Analytics](docs/screenshots/analytics.png) |

---

## 🛠 Tech stack

| Area | Technology |
|---|---|
| Language | Java 17 or newer |
| Desktop UI | Java Swing with [FlatLaf](https://www.formdev.com/flatlaf/) |
| Database | MySQL 8.x via plain JDBC (prepared statements only) |
| Build tool | Maven |
| Password security | [jBCrypt](https://www.mindrot.org/projects/jBCrypt/) |
| Charts | [JFreeChart](https://www.jfree.org/jfreechart/) |
| Testing | JUnit 5, TestNG, JMockit |

---

## 🏗 Architecture

A clean layered design: the UI never touches SQL, and the services never touch Swing.

```mermaid
flowchart TD
    UI["🖥 Swing UI<br/>LoginFrame · MainFrame · 7 screens<br/>(shared design system)"]
    SVC["⚙️ Services<br/>AuthService · MatchService · SeedData"]
    DAO["🗄 DAOs (JDBC)<br/>UserDao · SkillDao · SwapDao · MessageDao · ReviewDao · StatsDao"]
    DB[("MySQL 8<br/>database: sssp")]
    UI --> SVC --> DAO --> DB
    UI -. "reads/writes via Async (background thread)" .-> DAO
```

---

## 🧠 Smart matching algorithm

Two students are a good match when **each can teach what the other wants to learn**. The score (0 to 100) is calculated in `MatchService`:

```
learn  = how much of what I want they can teach
teach  = how much of what they want I can teach

score  = 55% × learn  +  45% × teach
         +10 bonus points when both directions match (mutual swap)
```

- **Same skill name** (case-insensitive) = full credit
- **Same category, different skill** (for example Java and Python) = 40% credit
- The result is capped at 100

| Situation | Score |
|---|:---:|
| Both can teach what the other wants (mutual) | **100** |
| Only one direction matches | **55** |
| Same category only | **22** |
| No overlap | **0** |

---

## 🗃 Database design

Five tables with foreign keys, cascading deletes, unique constraints (no duplicate skills, one review per swap per person) and a `CHECK` on ratings. The schema is created automatically on first launch from [`schema.sql`](src/main/resources/schema.sql).

```mermaid
erDiagram
    USERS ||--o{ SKILLS : owns
    USERS ||--o{ SWAP_REQUESTS : "sends / receives"
    USERS ||--o{ MESSAGES : "sends / receives"
    SWAP_REQUESTS ||--o{ REVIEWS : "has up to 2"
    USERS ||--o{ REVIEWS : "writes / receives"

    USERS {
        int id PK
        string full_name
        string email UK
        string password_hash
        string university
        string bio
    }
    SKILLS {
        int id PK
        int user_id FK
        string name
        string category
        enum level
        enum kind "OFFER or WANT"
    }
    SWAP_REQUESTS {
        int id PK
        int requester_id FK
        int receiver_id FK
        string offered_skill
        string wanted_skill
        enum status
        datetime scheduled_at
        string mode
    }
    MESSAGES {
        int id PK
        int sender_id FK
        int receiver_id FK
        string body
    }
    REVIEWS {
        int id PK
        int swap_id FK
        int reviewer_id FK
        int reviewee_id FK
        int rating "1 to 5"
        string comment
    }
```

Swap status flow: `PENDING` → `ACCEPTED` → `COMPLETED` (or `REJECTED` / `CANCELLED`).

---

## 🚀 Getting started

### Prerequisites

- **JDK 17** or newer
- **Maven 3.8+**
- **MySQL 8.x** running locally

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/skill-swap-platform.git
cd skill-swap-platform
```

### 2. Configure the database connection

Open [`src/main/resources/db.properties`](src/main/resources/db.properties) and set your MySQL user and password:

```properties
server.url=jdbc:mysql://localhost:3306/?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
url=jdbc:mysql://localhost:3306/sssp?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
user=root
password=YOUR_PASSWORD
```

> You do **not** need to create the database or tables yourself. On first launch the app creates the `sssp` database, all tables and demo data.

Configuration lookup order: `-Ddb.config=<file>`, then a `db.properties` next to the jar (or in the working directory), then the bundled one. This lets you change the password after building without rebuilding.

### 3. Build and run

```bash
# build a runnable jar
mvn clean package
java -jar target/skill-swap-platform-1.0.0.jar

# or run directly during development
mvn exec:java
```

In **IntelliJ IDEA**: open the folder as a Maven project and run `com.sssp.Main`.

---

## 👥 Demo accounts

Demo students, skills, swaps, reviews and messages are inserted the first time the app runs on an empty database.

| Name | Email | Password |
|---|---|---|
| Alex Morgan | `alex@demo.com` | `Password123` |
| Sara Khan | `sara@demo.com` | `Password123` |
| Omar Farouk | `omar@demo.com` | `Password123` |
| Lina Chen | `lina@demo.com` | `Password123` |
| Daniel Okoye | `daniel@demo.com` | `Password123` |
| Mia Rossi | `mia@demo.com` | `Password123` |
| Hassan Ali | `hassan@demo.com` | `Password123` |
| Emma Wilson | `emma@demo.com` | `Password123` |

You can also register your own account from the login screen.

---

## 📁 Project structure

```
skill-swap-platform
├── pom.xml
├── src
│   ├── main
│   │   ├── java/com/sssp
│   │   │   ├── Main.java              # start-up: DB init, seeding, splash screen
│   │   │   ├── model/Models.java      # immutable records (User, Skill, Swap, Msg, Review, Match)
│   │   │   ├── dao/                   # JDBC data access (prepared statements only)
│   │   │   ├── service/               # AuthService, MatchService, SeedData
│   │   │   ├── util/                  # Db, Validator, Session
│   │   │   └── ui/                    # design system + all screens
│   │   └── resources
│   │       ├── db.properties          # database connection settings
│   │       └── schema.sql             # tables and constraints
│   └── test
│       ├── java/com/sssp              # unit tests (JUnit 5, TestNG, JMockit)
│       │   └── integration/           # integration tests against a real database
│       └── resources/test-db.properties
└── docs/screenshots/                  # images used by this README
```

---

## 🧪 Testing

```bash
mvn test
```

JUnit 5, TestNG (through `testng-engine`) and JMockit run together via Maven Surefire.

| Test class | Framework | Module |
|---|---|---|
| `ValidatorTest`, `AuthServiceValidationTest`, `PasswordHashTest` | JUnit 5 | Authentication |
| `ValidatorTestNGTest` | TestNG (data providers) | Authentication |
| `AuthServiceJMockitTest` | JMockit (mocked `UserDao`) | Authentication |
| `MatchServiceTest` | JUnit 5 | Smart Matching |
| `MatchServiceTestNGTest` | TestNG (data providers) | Smart Matching |
| `MatchServiceJMockitTest` | JMockit (mocked `SkillDao`, `UserDao`) | Smart Matching |
| `SkillSwapIntegrationTest` (6 tests) | JUnit 5 + real MySQL | All modules together |

- **Unit tests** need no database.
- **Integration tests** use a separate database called `sssp_test` (settings in `src/test/resources/test-db.properties`). It is created automatically and wiped before each test, the tests refuse to run on any database whose name does not end with `_test`, and they skip themselves when MySQL is not running.
- JMockit runs as a Java agent configured in `pom.xml` (`argLine`). If you run tests from an IDE and JMockit complains, add `-javaagent:<path-to>/jmockit-1.56.0.jar` to the run configuration's VM options.

---

## 🔒 Security

- Passwords are hashed with **BCrypt** (random salt per password); plain text is never stored
- The same message is shown for an unknown email and a wrong password, so attackers cannot tell which one was wrong
- Every SQL statement is a **prepared statement**, which protects against SQL injection
- All input is validated (email format, password strength, lengths) before it reaches the database
- Integration tests cannot touch your real data (guarded `_test` database name)

---

## 🩺 Troubleshooting

| Problem | Solution |
|---|---|
| **"Database connection failed"** on start | Make sure MySQL is running and the `user` / `password` in `db.properties` are correct |
| Changed the password but the app still fails | Rebuild after editing `db.properties`, or place a copy of the file next to the jar |
| Text or layout looks plain | Check that FlatLaf downloaded correctly (`mvn clean package`) |
| Integration tests are skipped | MySQL is not reachable with the settings in `src/test/resources/test-db.properties` |
| `ClassNotFoundException: com/intellij/...` in the console | Harmless IntelliJ clipboard message; it does not affect the application |

---

## 🗺 Roadmap

- [ ] Administrator module (user and skill moderation)
- [ ] Password reset and email verification
- [ ] Profile pictures
- [ ] Desktop notifications for new requests and messages
- [ ] Web or mobile client on top of the same service layer

---

## 👨‍💻 Author

**Nasir Ali**
Software Engineering, Mehran University of Engineering and Technology, SZAB Campus Khairpur Mir's

---

<div align="center">

If you find this project useful, please consider giving it a ⭐

</div>
