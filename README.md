# 🧩 ProjectBoard – Smart Team Task Manager

A full-stack **Task Management Web App** built with **Spring Boot (Java)** and a **modern interactive frontend**.  
It allows teams to **create, edit, manage, and visualize tasks** with statuses, priorities, and due dates in a clean Kanban-style interface.

---

## 🚀 Features

- ✅ Add, edit, and delete tasks instantly  
- 📅 Set **due dates** and **priority levels**  
- 🔍 Search and filter tasks by title, description, or status  
- 📊 Auto-updated counts of tasks by status  
- 💡 Responsive, modern UI with animations  
- 🕒 Real-time CRUD powered by REST API  
- 🌐 Cross-Origin enabled for easy frontend-backend integration  

---

## 🏗️ Project Structure

```
task-manager/
│
├── src/
│   ├── main/
│   │   ├── java/com/example/task_manager/
│   │   │   ├── controller/TaskController.java
│   │   │   ├── model/Task.java
│   │   │   ├── repository/TaskRepository.java
│   │   │   └── service/TaskService.java
│   │   ├── resources/
│   │   │   ├── static/
│   │   │   │   └── index.html     ← Frontend (UI)
│   │   │   └── application.properties
│   └── test/
│       └── ...
│
├── pom.xml
└── README.md
```

---

## ⚙️ Backend (Spring Boot)

**Tech Stack:**
- Java 22  
- Spring Boot 3.x  
- Spring Data JPA  
- H2 / MySQL (configurable)
- Maven

### 📡 REST API Endpoints

| Method | Endpoint | Description |
|---------|-----------|-------------|
| `GET` | `/api/tasks` | Get all tasks |
| `GET` | `/api/tasks/{id}` | Get task by ID |
| `POST` | `/api/tasks` | Create a new task |
| `PUT` | `/api/tasks/{id}` | Update existing task |
| `DELETE` | `/api/tasks/{id}` | Delete a task |

Each `Task` object includes:
```json
{
  "id": 1,
  "title": "Design Homepage",
  "description": "Create wireframes and prototypes",
  "status": "ONGOING",
  "priority": "HIGH",
  "dueDate": "2025-10-15",
  "createdAt": "2025-10-06T12:34:56",
  "updatedAt": "2025-10-06T12:34:56"
}
```

---

## 💻 Frontend (Static HTML + JS)

**File:** `src/main/resources/static/index.html`

### ✨ Features
- Built-in **task form** with auto-reset and validation  
- **Dynamic rendering** of tasks with animations  
- **Search, sort, and filter** controls  
- **Status counters** (Ongoing, Completed, Upcoming, Paused)  
- **Responsive grid layout** for cards  
- Integrated API calls to backend endpoints via `fetch()`  

### 🧠 API URL
By default, frontend connects to:
```js
const API = "http://localhost:8080/api/tasks";
```
You can modify this for deployment.

---

## 🧰 How to Run Locally

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/task-manager.git
cd task-manager
```

### 2️⃣ Build and run the Spring Boot app
```bash
mvn spring-boot:run
```

Backend will start at:
```
http://localhost:8080
```

### 3️⃣ Open the UI
Open the following file in your browser:
```
src/main/resources/static/index.html
```

Or serve it via Spring Boot by visiting:
```
http://localhost:8080/index.html
```

---

## ⚙️ Optional: Use MySQL Instead of H2

Edit your `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/task_manager
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## 🧩 Sample Screens

| Feature | Description |
|----------|--------------|
| 💼 Task Board | All tasks displayed as cards |
| ✏️ Edit / Delete | Modify or remove tasks instantly |
| 🔍 Search & Sort | Quickly find tasks |
| 📊 Status Counts | Real-time count of tasks by status |

---

## 🧑‍💻 Developer Notes

- CORS is enabled via `@CrossOrigin` in `TaskController`
- Tasks automatically update timestamps via JPA lifecycle hooks
- Clean separation of layers (`Controller`, `Service`, `Repository`, `Model`)

---

## 🏁 Future Enhancements
- ✅ Drag-and-drop Kanban reordering  
- ✅ Authentication (JWT / Spring Security)  
- ✅ Team-based collaboration  
- ✅ Task reminders via email or notifications  

---

## 📜 License
This project is licensed under the **MIT License**.
