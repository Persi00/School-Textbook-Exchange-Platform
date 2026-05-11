# Giełda Podręczników — School Textbook Exchange Platform

A full-stack web platform managing the annual second-hand textbook exchange at [V Liceum Ogólnokształcące in Kraków](https://www.v-lo.krakow.pl/a/gielda-podrecznikow), one of Poland's top high schools. Graduating students sell textbooks to incoming year groups through a multi-stage, school-organized marketplace.

> The system handled hundreds of real users over multiple annual editions and is officially referenced on the school's website.  
> Live domain (currently offline due to server replacement): `gielda.v-lo.krakow.pl`

---

## Why this was built

The exchange previously ran on a single-threaded PHP application. During the online sale window — when all buyers connect simultaneously — the server could not keep up with the volume of concurrent requests and **crashed repeatedly**, losing transactions and frustrating users. This system was a ground-up rewrite designed to handle that peak load reliably.

---

## How the exchange works

The platform supports a structured, multi-day process:

| Phase | What happens |
|---|---|
| **1. Declaration** | Sellers declare which books they want to sell via the platform |
| **2. Drop-off** | Sellers physically bring declared books to the school |
| **3. Online sale** | All buyers access the platform simultaneously at a set time — highest traffic event |
| **4. Pickup & payment** | Buyers come in on their assigned day, pick up books and pay in cash |
| **5. Open sale** | Any remaining books are sold on-site, first come first served |
| **6. Returns** | Unsold books and proceeds returned to sellers |

The online sale window is the critical load event — all registered users hit the platform at the same moment, making concurrency the core engineering challenge.

---

## Screenshots

### Main page

![Main page](assets/main_page.png)

The landing page displays announcements from organizers (schedule, instructions, reminders) managed through the CMS. Content is fully editable by administrators without touching code.

---

### Selling books

![Selling interface](assets/selling.png)

Sellers enter the ISBN of each book (found below the barcode). As digits are typed, matching titles are suggested from the database in real time. Sellers confirm their cart and the system generates a printable two-copy declaration, which they bring along with the books on drop-off day.

---

### Buying books

![Buying interface](assets/buying.png)

During the online sale window, buyers browse available books with live stock counts ("Pozostało: X"). Books are added to a cart; each copy is reserved for 15 minutes, after which it is automatically released if unpurchased. A confirmation printout is generated at checkout and required for physical pickup.

---

### User profile

![User profile](assets/profile.png)

Each user's profile tracks all confirmations (book declaration, drop-off, purchase, pickup, money return) as well as their brought and purchased books with current statuses.

---

### Admin panel — Book management

![Admin panel](assets/book_evidence.png)

The admin panel provides tabbed management of: tasks, actions, confirmations, books, users, and system settings. Book records include ISBN, title, edition year, category, price, and stock counts. All data is editable without touching the database directly.

---

## Architecture & Engineering decisions

### From PHP to Node.js — solving the concurrency problem

The original PHP implementation was synchronous and single-threaded. Under the burst load of the online sale, it could not process incoming requests fast enough and crashed. The rewrite addressed this at three levels:

**1. Node.js runtime**  
Node.js uses a non-blocking, event-driven I/O model, allowing a single process to handle many concurrent connections without spawning a thread per request — well-suited to the I/O-bound workload of a database-backed web app.

**2. Multiprocessing with PM2 + round-robin load balancing**  
The application runs as a cluster of worker processes managed by [PM2](https://pm2.keymetrics.io/), one per CPU core. PM2's built-in round-robin dispatcher distributes incoming connections evenly across workers, so no single process becomes a bottleneck.

**3. Centralized session storage in Redis**  
In a multi-worker setup, HTTP sessions cannot be stored in each process's local memory — a user's next request might land on a different worker and find no session. All session data is stored in Redis, which is shared across all workers, guaranteeing session continuity regardless of which process handles a given request.

```
Internet
    │
    ▼
  Nginx          ← reverse proxy, firewall, rate limiting
    │
    ▼
  PM2 Cluster    ← round-robin load balancer
 ┌──┬──┬──┐
 W1 W2 W3 ...   ← Node.js worker processes
    │
    ├──→ MySQL   ← primary data store
    └──→ Redis   ← session store (shared across workers)
```

### Security

**SQL Injection prevention** — All database queries use parameterized statements. User input is never interpolated directly into SQL strings.

**XSS & request filtering** — Nginx is configured as a hardening layer in front of Node.js, filtering malicious request patterns before they reach application code.

### Templating with EJS

The frontend uses [EJS](https://ejs.co/) (Embedded JavaScript Templates), enabling a small set of reusable layout templates into which server-rendered data is injected. This keeps the HTML DRY while avoiding the overhead of a frontend framework for a document-heavy interface.

### Custom CMS

Rather than integrating WordPress or a third-party CMS, a custom admin panel was built to provide exactly the controls organizers need:

- Edit the main page announcement (rich text, formatted notices to students)
- Manage the book database (add, edit, categorize, set prices)
- Manage user accounts and roles
- View and issue confirmations
- Control system-wide settings (sale start time, cart reservation duration, active year group)

This avoids the security surface area and performance overhead of a general-purpose CMS while giving non-technical organizers full control over the platform.

---

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Web framework | Express.js |
| Templating | EJS |
| Database | MySQL |
| Session store | Redis |
| Process manager | PM2 (cluster mode, round-robin) |
| Reverse proxy | Nginx |
| OS | Linux, Ubuntu |

---

## Notes

- The codebase is private; this repository documents architecture and design decisions.
- The platform ran in production across multiple annual editions at V LO Kraków.
- The school's reference to the platform: [v-lo.krakow.pl/a/gielda-podrecznikow](https://www.v-lo.krakow.pl/a/gielda-podrecznikow)
