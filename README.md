# 🐳 Docker Projects

A collection of hands-on Docker projects to learn containerization by building real things.

---

## 📁 Project Structure

```
docker-projects/
└── my-projects/
    └── Nginx-Dockerfile/      ← Project 1: Website served with Nginx
        ├── Dockerfile
        ├── index.html
        ├── about.html
        ├── contact.html
        ├── products.html
        ├── product-detail.html
        ├── faq.html
        ├── sign-in.html
        ├── sign-up.html
        ├── css/
        ├── js/
        ├── images/
        └── fonts/
```

---

## 🚀 Project 1 — Nginx Dockerfile

### What does this project do?

This project takes a **complete HTML website** (a fashion/retail template) and runs it inside a **Docker container** using **Nginx** as the web server.

Think of it like this:
> Instead of installing a web server on your computer, you pack the website + web server together into a small box (Docker container) and run it anywhere.

---

### 🗂️ What's inside?

| File/Folder | What it is |
|---|---|
| `Dockerfile` | The recipe that tells Docker how to build the container |
| `index.html` | The homepage of the website |
| `about.html` | About page |
| `contact.html` | Contact page |
| `products.html` | Products listing page |
| `product-detail.html` | Single product detail page |
| `faq.html` | FAQ page |
| `sign-in.html` | Login page |
| `sign-up.html` | Register page |
| `css/` | Stylesheets (Bootstrap + custom styles) |
| `js/` | JavaScript files (jQuery, Bootstrap, Slick slider) |
| `images/` | All images used on the website |
| `fonts/` | Icon fonts (Bootstrap Icons) |

---

### 🔬 The Dockerfile Explained

```dockerfile
FROM nginx:1.23.0-alpine
ADD . /usr/share/nginx/html/
MAINTAINER Tejas
```

Line by line in plain English:

1. **`FROM nginx:1.23.0-alpine`**
   → Start with a tiny, pre-built version of Nginx (a web server). Alpine means it's a very small Linux image — lightweight and fast.

2. **`ADD . /usr/share/nginx/html/`**
   → Copy everything in the current folder (all the HTML, CSS, JS, images) into the folder where Nginx looks for website files to serve.

3. **`MAINTAINER Tejas`**
   → Just a label saying who made this Dockerfile.

That's it — 3 lines to containerize an entire website! 🎉

---

### ▶️ How to Run This Project

Make sure you have [Docker](https://www.docker.com/get-started) installed, then:

**Step 1 — Clone the repository**
```bash
git clone https://github.com/your-username/docker-projects.git
cd docker-projects/my-projects/Nginx-Dockerfile
```

**Step 2 — Build the Docker image**
```bash
docker build -t my-nginx-website .
```
> This reads the `Dockerfile` and creates an image called `my-nginx-website`.

**Step 3 — Run the container**
```bash
docker run -d -p 8080:80 my-nginx-website
```
> `-d` = run in background  
> `-p 8080:80` = open port 8080 on your computer, connected to port 80 inside the container

**Step 4 — Open in browser**

Go to: [http://localhost:8080](http://localhost:8080) 🌐

---

### 🛑 How to Stop the Container

```bash
# List running containers
docker ps

# Stop the container (replace <container_id> with the actual ID)
docker stop <container_id>
```

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| **Docker** | Containerization platform |
| **Nginx** | Web server to serve the HTML files |
| **Alpine Linux** | Tiny base OS used inside the container |
| **HTML/CSS/JS** | The actual website content |
| **Bootstrap 5** | CSS framework for styling |
| **jQuery** | JavaScript library |
| **Slick.js** | Image slider/carousel |

---

## 💡 What You'll Learn From This Project

- How to write a basic `Dockerfile`
- How to build a Docker image with `docker build`
- How to run a container with `docker run`
- How to map ports between your machine and a container
- How Nginx serves static HTML websites

---

## 📋 Prerequisites

Before you start, make sure you have:
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed
- Basic knowledge of using the terminal/command prompt

---

## 👤 Author

**Tejas**  
GitHub: [Tejas Firke](https://github.com/tejas-firke)

---

## 📄 License

The HTML website template is from [Tooplate.com](https://www.tooplate.com) and is free to use for personal and commercial projects.  
The Docker configuration is open source — feel free to use and modify it.

---

> ⭐ If this helped you learn Docker, give it a star on GitHub!
