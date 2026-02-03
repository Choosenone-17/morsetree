# 🔐 Morse Code Translator — Binary Tree Powered (Spring Boot)

A **full-stack Morse Code Encoder & Decoder** built with **Spring Boot** and a **Binary Tree data structure**, featuring a modern spy-themed UI with audio & visual feedback.

This project goes beyond a basic Morse translator by implementing **DSA concepts (Binary Trees & Traversals)** inside a real backend system and exposing them via REST APIs.

---

## 🚀 Features

* 🔁 Encode **English → Morse Code**
* 🔁 Decode **Morse Code → English**
* 🌳 Binary Tree–based Morse representation (dot = left, dash = right)
* ⚡ Spring Boot REST APIs
* 🎧 Audio feedback for dots & dashes
* 💡 LED-style visual blinking output
* 🧠 Clean layered architecture (Controller → Service → DSA Core)
* 🌐 Interactive modern UI (spy / hacker vibe)

---

## 🧠 Why Binary Tree instead of HashMap?

Most Morse implementations use a `HashMap`. This project intentionally uses a **Binary Tree** to:

* Demonstrate **core DSA knowledge**
* Visualize how Morse is naturally structured
* Use **tree traversal** for decoding
* Generate Morse paths using DFS for encoding

This makes the project both **educational and production-ready**.

---

## 🏗️ Project Architecture

```
com.example.morsetree
├── MorsetreeApplication   # Spring Boot entry point
├── controller             # REST APIs
│   └── MorseController
├── service                # Business logic
│   └── MorseService
├── morse                  # DSA core
│   └── MorseTree          # Binary Tree implementation
└── resources
    └── static
        └── index.html     # Frontend UI
```

---

## 🔌 API Endpoints

### Encode Text to Morse

```
POST /morse/encode
Content-Type: text/plain

HELLO WORLD
```

**Response**

```
.... . .-.. .-.. --- / .-- --- .-. .-.. -..
```

---

### Decode Morse to Text

```
POST /morse/decode
Content-Type: text/plain

.... . .-.. .-.. --- / .-- --- .-. .-.. -..
```

**Response**

```
HELLO WORLD
```

---

## 🖥️ Frontend

* Built with **HTML, CSS, JavaScript**
* Spy / hacker inspired vibrant UI
* Button-based interactions
* Audio + LED simulation for Morse output
* Talks directly to Spring Boot backend

Open in browser:

```
http://localhost:8080/
```

---

## 🛠️ Tech Stack

* **Java 17**
* **Spring Boot**
* **Maven**
* **Binary Tree (DSA)**
* **HTML / CSS / JavaScript**
* **Postman / IntelliJ HTTP Client**

---

## 🧪 How to Run Locally

```bash
git clone https://github.com/your-username/morsetree.git
cd morsetree
./mvnw spring-boot:run
```

Then open:

```
http://localhost:8080
```

---
Aspiring Software Engineer | Java | Spring Boot | DSA | Full-Stack

---

⭐ If you like this project, consider starring the repo — it helps a lot!
