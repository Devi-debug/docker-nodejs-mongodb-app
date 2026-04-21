

#  Dockerized Node.js + MongoDB Application

A simple full-stack application demonstrating how to containerize a Node.js app using Docker and connect it with MongoDB using Docker Compose.

This project is built as a hands-on learning exercise to understand Docker fundamentals like containers, images, volumes, and multi-service orchestration.

---

##  Features

* Node.js backend server
* MongoDB database
* Mongo Express UI for database management
* Dockerized setup using `Dockerfile` and `docker-compose`
* Persistent data storage using volumes

---

##  Tech Stack

* Node.js
* Express.js
* MongoDB
* Docker
* Docker Compose

---

##  Project Structure

```
docker-testapp/
│── public/
│   ├── index.html
│   └── style.css
│── server.js
│── package.json
│── Dockerfile
│── mongodb.yaml
│── README.md
```

---

##  Prerequisites

Make sure you have installed:

* Docker Desktop
* Node.js (optional for local testing)

---

##  Getting Started

### 1️ Clone the repository

```
git clone https://github.com/your-username/docker-nodejs-mongodb-app.git
cd docker-nodejs-mongodb-app
```

---

### 2️ Run the application

```
docker-compose -f mongodb.yaml up
```

---

### 3️ Access the services

* 🌐 App: http://localhost:3000 *(if your app runs on 3000)*
* 🛢 MongoDB: `localhost:27017`
* 📊 Mongo Express UI: http://localhost:8081

**Login Credentials:**

```
Username: admin
Password: qwerty
```

---

##  What I Learned

* How to create Docker images using a `Dockerfile`
* Running containers with volume mounts
* Using Docker Compose for multi-container apps
* Connecting services via Docker network
* Persisting database data using volumes

---

##  Docker Commands (Useful)

Build image:

```
docker build -t node-app .
```

Run container:

```
docker run -p 3000:3000 node-app
```

Stop containers:

```
docker-compose down
```

Remove volumes:

```
docker-compose down -v
```

---

##  Volumes

MongoDB data is persisted using Docker volumes or bind mounts:

```
/data/db
```

This ensures your database data is not lost when containers stop.

---

##  Notes

* Ensure Docker Desktop is running before executing commands
* If ports are busy, change them in `mongodb.yaml`
* Avoid spaces in file paths for smoother Docker volume mounting (Windows users)

---

##  Future Improvements

* Add frontend framework (React/Vue)
* Add authentication system
* Use environment variables (.env)
* Deploy using Docker on cloud (AWS / Azure)

---

##  Contributing

Feel free to fork this repo and improve it!

---

##  License

This project is open-source and available under the MIT License.

---

##  Acknowledgment

This project was built as part of learning Docker and containerized application development.

---

