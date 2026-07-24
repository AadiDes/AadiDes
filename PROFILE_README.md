# Aadi Deshmukh

**CS undergrad at BITS Pilani, Hyderabad — building backends, training graph models, and shipping the interfaces on top.**

I like problems where the hard part isn't writing the code, it's figuring out *why* the obvious approach falls over. Detecting communities in a graph when clique counting explodes combinatorially. Paging through a table that's being written to while you read it. Fetching a thousand feeds without opening a thousand sockets.

Most of what's below started as one of those questions.

---

## What I've built

### 🦫 [RSS Feed Aggregator](https://github.com/AadiDes/YOUR-RSS-REPO-NAME) · Go, PostgreSQL, chi, sqlc
A REST API and a concurrent background scraper sharing one database. Users register for an API key, follow RSS feeds, and pull an aggregated stream of posts while a ticker-driven worker fans out over goroutines to fetch every feed on a schedule.

*The interesting part:* scheduling. Feeds are selected least-recently-fetched-first and marked before the work starts, so a batch never fetches the same feed twice — and a unique constraint on post URLs makes re-scraping idempotent. Went with `sqlc` over an ORM specifically to keep every query visible.

### 🧠 Graph Neural Networks for Community Detection · Python, PyTorch, NetworkX
Undergraduate research under faculty supervision at BITS Hyderabad. Combining graph theory with deep learning to find structure in biological interaction networks — using clique sampling to sidestep the combinatorial blow-up that makes exhaustive k-clique counting intractable, and learning unsupervised node embeddings to cluster from there.

*The interesting part:* most of the work was data, not modelling. Raw interaction data arrives as a "hairball" — dense, noisy, and unclusterable. Building the preprocessing pipeline that made the graph legible was the difference between results and noise.

### 📊 [Sensor-Dash-IOT](https://github.com/AadiDes/Sensor-Dash-IOT) · React, Python, MongoDB
Full-stack IoT dashboard that collects, processes, and visualizes live sensor data from multiple devices. Deployed on Render and Netlify. Built as lead developer on a 4-person team, coordinating hardware-level sensor simulation with the full-stack implementation.

*The interesting part:* the client was monitoring sensors by hand. Replacing periodic manual checks with continuous automated tracking changed what was detectable at all.

### 🗄️ [SQL-Database-NOVA](https://github.com/AadiDes/SQL-Database-NOVA) · Oracle SQL, PL/SQL
A multi-branch pharmacy chain database — normalized schema, stored procedures, triggers, and reporting queries, modelling doctors, patients, pharmacies, drugs, and prescriptions with real referential integrity.

*The interesting part:* enforcing temporal rules in the database rather than the application. A trigger that keeps only the most recent prescription per doctor–patient pair is a constraint the app layer can't forget to apply.

### ⚙️ [Factory-Display-App](https://github.com/AadiDes/Factory-Display-App) · React, TypeScript, Vite, Tailwind
A responsive factory monitoring and administration dashboard, built for readability on the floor rather than on a laptop.

---

## Tools I reach for

**Languages** `Go` · `Python` · `TypeScript` · `JavaScript` · `Java` · `SQL` · `C++`

**ML & Data** `PyTorch` · `NetworkX` · `scikit-learn` · `pandas`

**Backend** `FastAPI` · `Flask` · `chi` · `PostgreSQL` · `MongoDB` · `Oracle PL/SQL`

**Frontend** `React` · `Tailwind CSS` · `Vite`

**Infra** `Docker` · `Git` · `Render` · `Netlify`

---

## What I'm working on now

Going deeper on backend concurrency and distributed systems — bounded worker pools, row-level locking for multi-instance workers, and the testing discipline that makes concurrent code trustworthy. Alongside that, continuing the graph learning research and grinding data structures and algorithms.

**Open to SWE and ML internship conversations.** Best way to reach me:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-LINKEDIN-HANDLE)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL@example.com)
