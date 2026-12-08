# tasklist-mern-docker-lab08

[English](#english) · [Ελληνικά](#ελληνικά)

## English

The code is by Elissavet Pekridou, PhD candidate at the University of Western Macedonia: [elsapek/tasklist-mern-docker](https://github.com/elsapek/tasklist-mern-docker). This repository is a copy of it with a README added.

It is a small task list app built with MongoDB, Express, React and Node.js, run with Docker Compose. It is used in Lab 08 of the Network Programming course (HMMY105, University of Western Macedonia).

### Requirements

Docker Desktop (or Docker Engine with the Compose plugin).

### Running it

```
git clone https://github.com/Christos-16/tasklist-mern-docker-lab08.git
cd tasklist-mern-docker-lab08
docker compose up --build
```

The first build takes a couple of minutes. When the frontend log shows `Compiled successfully!`:

| Service | Address |
|---|---|
| Frontend (React) | http://localhost:3000 |
| Backend (Express) | http://localhost:3001 |
| MongoDB (e.g. from Compass) | `mongodb://root:root@localhost:27018/todo?authSource=admin` |

The code is copied into the images, so there is no hot reload. After changing a file, run `docker compose up --build -d` again.

### Structure

```
backend/
  models/todoList.js    Mongoose schema
  server.js             Express routes
frontend/
  src/components/Todo.js   the whole UI: table, edit, add form
docker-compose.yml      mongo, backend, frontend on the network mynet
```

### API

| Action | Method and route | Mongoose |
|---|---|---|
| List tasks | `GET /api/getTodoList` | `find({})` |
| Add a task | `POST /api/addTodoList` | `create()` |
| Update a task | `POST /api/updateTodoList/:id` | `findByIdAndUpdate()` |
| Delete a task | `DELETE /api/deleteTodoList/:id` | `findByIdAndDelete()` |

The update route uses POST, as in the original project.

### Known issues

- When you press Edit, the Deadline input looks empty. The API returns an ISO date (`2026-12-10T00:00:00.000Z`) and `<input type="date">` only accepts `YYYY-MM-DD`. The date is still in the state, so Save does not lose it. A fix is to use `rowData.deadline.slice(0, 10)` in `toggleEditable`.
- The frontend and backend images use `node:14`, which no longer gets updates. It still builds and runs.
- The MongoDB user and password (`root` / `root`) are for local use only.

---

## Ελληνικά

Ο κώδικας είναι της Ελισσάβετ Πεκρίδου, υποψήφιας διδάκτορος του Πανεπιστημίου Δυτικής Μακεδονίας: [elsapek/tasklist-mern-docker](https://github.com/elsapek/tasklist-mern-docker). Αυτό το repository είναι αντίγραφό του, με ένα README παραπάνω.

Είναι μια μικρή εφαρμογή λίστας εργασιών με MongoDB, Express, React και Node.js, που τρέχει με Docker Compose. Χρησιμοποιείται στο Εργαστήριο 8 του μαθήματος Δικτυακός Προγραμματισμός (HMMY105, Πανεπιστήμιο Δυτικής Μακεδονίας).

### Τι χρειάζεται

Docker Desktop (ή Docker Engine με το Compose plugin).

### Πώς τρέχει

```
git clone https://github.com/Christos-16/tasklist-mern-docker-lab08.git
cd tasklist-mern-docker-lab08
docker compose up --build
```

Το πρώτο build θέλει μερικά λεπτά. Όταν το log του frontend γράψει `Compiled successfully!`:

| Service | Διεύθυνση |
|---|---|
| Frontend (React) | http://localhost:3000 |
| Backend (Express) | http://localhost:3001 |
| MongoDB (π.χ. από το Compass) | `mongodb://root:root@localhost:27018/todo?authSource=admin` |

Ο κώδικας αντιγράφεται μέσα στα images, οπότε δεν υπάρχει hot reload. Μετά από κάθε αλλαγή σε αρχείο χρειάζεται ξανά `docker compose up --build -d`.

### Δομή

```
backend/
  models/todoList.js    το schema του Mongoose
  server.js             τα routes του Express
frontend/
  src/components/Todo.js   όλο το UI: πίνακας, edit, φόρμα προσθήκης
docker-compose.yml      mongo, backend, frontend στο δίκτυο mynet
```

### API

| Ενέργεια | Μέθοδος και route | Mongoose |
|---|---|---|
| Λίστα tasks | `GET /api/getTodoList` | `find({})` |
| Προσθήκη | `POST /api/addTodoList` | `create()` |
| Αλλαγή | `POST /api/updateTodoList/:id` | `findByIdAndUpdate()` |
| Διαγραφή | `DELETE /api/deleteTodoList/:id` | `findByIdAndDelete()` |

Το update γίνεται με POST, όπως στο αρχικό project.

### Γνωστά θέματα

- Όταν πατάς Edit, το πεδίο Deadline φαίνεται κενό. Το API δίνει ημερομηνία σε μορφή ISO (`2026-12-10T00:00:00.000Z`) και το `<input type="date">` δέχεται μόνο `YYYY-MM-DD`. Η ημερομηνία μένει στο state, οπότε το Save δεν τη χάνει. Διορθώνεται με `rowData.deadline.slice(0, 10)` στο `toggleEditable`.
- Τα images του frontend και του backend χρησιμοποιούν `node:14`, που δεν παίρνει πια ενημερώσεις. Χτίζει και τρέχει κανονικά.
- Ο χρήστης και ο κωδικός της MongoDB (`root` / `root`) είναι μόνο για τοπική χρήση.
