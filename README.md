# irtiqaa-school-portal
<!DOCTYPE html>
<html>
<head>
  <title>Irtiqaa Student Projects</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <img src="logo.png" class="logo">
  <h1>Irtiqaa International School</h1>
</header>

<section>
  <h2>Login (Teacher)</h2>
  <input id="email" placeholder="Email">
  <input id="password" type="password" placeholder="Password">
  <button onclick="login()">Login</button>
</section>

<section>
  <h2>Add Project</h2>
  <input id="title" placeholder="Project Title">
  <input id="description" placeholder="Description">
  <input id="image" placeholder="Image URL">
  <button onclick="addProject()">Submit</button>
</section>

<section>
  <h2>Projects</h2>
  <div id="projects"></div>
</section>

<section>
  <h2>AI Assistant</h2>
  <input id="aiInput">
  <button onclick="askAI()">Ask</button>
  <p id="aiReply"></p>
</section>

<script src="script.js"></script>
</body>
<footer class="footer">
  <div class="social-container">
    
    <a href="https://www.facebook.com/IrtiqaaInternationalSchool/?locale=ar_AR" target="_blank" class="social-btn facebook">
      <img src="https://cdn-icons-png.flaticon.com/512/733/733547.png" class="social-icon">
      Facebook
    </a>

    <a href="https://www.instagram.com/irtiqaa_international_school/?hl=ar" target="_blank" class="social-btn instagram">
      <img src="https://cdn-icons-png.flaticon.com/512/733/733558.png" class="social-icon">
      Instagram
    </a>

  </div>

  <p>© 2026 Irtiqaa International School - All Rights Reserved</p>
</footer>
</html>
let token = "";

async function login() {
  const res = await fetch("/login", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      email: email.value,
      password: password.value
    })
  });

  const data = await res.json();
  token = data.token;
  alert("Logged in!");
}

async function addProject() {
  await fetch("/projects", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      title: title.value,
      description: description.value,
      image: image.value
    })
  });
}

async function askAI() {
  const res = await fetch("/ai", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message: aiInput.value })
  });

  const data = await res.json();
  aiReply.innerText = data.reply;
}
.footer {
  background: #001f3f;
  padding: 30px;
  text-align: center;
  margin-top: 50px;
}

.social-container {
  margin-bottom: 20px;
}

.social-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin: 10px;
  padding: 10px 20px;
  text-decoration: none;
  color: white;
  border-radius: 8px;
  font-weight: bold;
  transition: 0.3s;
}

.social-btn.facebook {
  background: #1877f2;
}

.social-btn.instagram {
  background: #e1306c;
}

.social-btn:hover {
  transform: scale(1.1);
}

.social-icon {
  width: 20px;
}
MONGO_URI=your_mongodb_connection
JWT_SECRET=supersecretkey
OPENAI_API_KEY=your_openai_key
TEACHER_EMAIL=teacher@irtiqaa.edu.eg
TEACHER_PASSWORD=123456
{
  "name": "irtiqaa-school-portal",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "bcrypt": "^5.1.0",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^7.6.1",
    "openai": "^4.0.0"
  }
}
require("dotenv").config();
const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const cors = require("cors");
const { OpenAI } = require("openai");

const app = express();
app.use(express.json());
app.use(cors());
app.use(express.static("public"));

mongoose.connect(process.env.MONGO_URI);

const Project = mongoose.model("Project", {
  title: String,
  description: String,
  image: String,
  votes: { type: Number, default: 0 },
  approved: { type: Boolean, default: false }
});

app.post("/login", async (req, res) => {
  const { email, password } = req.body;

  if (
    email === process.env.TEACHER_EMAIL &&
    password === process.env.TEACHER_PASSWORD
  ) {
    const token = jwt.sign({ role: "teacher" }, process.env.JWT_SECRET);
    res.json({ token });
  } else {
    res.status(401).json({ message: "Invalid credentials" });
  }
});

app.post("/projects", async (req, res) => {
  const project = new Project(req.body);
  await project.save();
  res.json(project);
});

app.get("/projects", async (req, res) => {
  const projects = await Project.find({ approved: true });
  res.json(projects);
});

app.post("/approve/:id", async (req, res) => {
  await Project.findByIdAndUpdate(req.params.id, { approved: true });
  res.json({ message: "Approved" });
});

app.post("/vote/:id", async (req, res) => {
  const project = await Project.findById(req.params.id);
  project.votes++;
  await project.save();
  res.json(project);
});

app.post("/ai", async (req, res) => {
  const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

  const completion = await openai.chat.completions.create({
    model: "gpt-4o-mini",
    messages: [{ role: "user", content: req.body.message }]
  });

  res.json({ reply: completion.choices[0].message.content });
});

app.listen(3000, () => console.log("Server running on port 3000"));
