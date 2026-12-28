# 📅 Personal Agenda — JavaFX & Oracle

A desktop agenda application with a weekly calendar view, built with Java 21, JavaFX and Oracle Database 21c XE. Developed as a graded lab for an Advanced Object-Oriented Programming course.

<img width="1619" height="979" alt="image" src="https://github.com/user-attachments/assets/fda461e4-f5ed-496b-bdca-93b037ac3f5b" />

<img width="1622" height="988" alt="image" src="https://github.com/user-attachments/assets/67bf9a5f-3feb-46b0-87f4-22c5092055dc" />

## Features

**Event management**
- Create, edit and delete events (with delete confirmation)
- Multi-day events (leave, trips, training) and custom start/end times
- Input validation: required title and start date, consistent date range
- Mark events as important

**Calendar and navigation**
- Scrollable weekly grid (6 AM – 10 PM), block height proportional to duration
- Click an empty slot to pre-fill date and time (rounded to 30 minutes)
- Interactive mini calendar and list of upcoming events

**Search and display**
- Search by title, category or date (`YYYY-MM-DD`)
- Instant filtering across 9 color-coded categories
- Tunisian public holidays generated automatically
- Light and dark themes

## Tech Stack

| Technology | Version |
|---|---|
| Java (JDK) | 21 LTS |
| JavaFX + FXML (Scene Builder) | 21 LTS |
| Oracle Database XE (Docker) | 21c |
| JDBC driver | ojdbc11 |
| Apache NetBeans | 20 |

## Architecture (MVC)

| File | Role |
|---|---|
| `evenement.java` | Event model |
| `gestionevenement.java` | DAO: CRUD and search with `PreparedStatement` |
| `connexion.java` | Singleton JDBC connection |
| `agendaUI.fxml` | View |
| `controleur.java` | Controller |
| `JoursFeries.java` | Tunisian holidays |
| `Projet.java` | Entry point |

## Getting Started

### Prerequisites
JDK 21, JavaFX 21, NetBeans 20, Docker and the `ojdbc11.jar` driver.

### 1. Start Oracle
```bash
docker run -d --name oracle-xe -p 1521:1521 -e ORACLE_PASSWORD=<admin_password> gvenzl/oracle-xe:21-slim
```

### 2. Create the user and table
As an administrator, connected to `XEPDB1`:
```sql
CREATE USER agenda_user IDENTIFIED BY <your_password>;
GRANT CONNECT, RESOURCE, UNLIMITED TABLESPACE TO agenda_user;
```
Then, as `agenda_user`:
```sql
CREATE TABLE EVENEMENTS (
  id          NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  titre       VARCHAR2(100) NOT NULL,
  date_event  DATE NOT NULL,
  date_fin    DATE,
  heure       VARCHAR2(5),
  heure_fin   VARCHAR2(5),
  description VARCHAR2(500),
  type_event  VARCHAR2(50),
  important   NUMBER(1) DEFAULT 0
);
```

### 3. Run
1. Open the project in NetBeans and add JavaFX and `ojdbc11.jar` to the libraries.
2. Set your password in `connexion.java` (URL: `jdbc:oracle:thin:@localhost:1521/XEPDB1`).
3. Run `Projet.java`.

## Known Limitations
- Islamic holiday dates are approximations, covering 2024–2027 only.
- Database credentials are set directly in the source code.

## Author
**Syrine Guermazi** — BIS student
