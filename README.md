# 📘 Backend Handbook

> **A growing notebook of backend topics, written down whenever something is worth sharing.**

<p>
  <a href="https://github.com/Abdelrahman-7z7/backend-handbook/wiki">
    <img alt="Read the handbook" src="https://img.shields.io/badge/📖_Read_the_Handbook-Open_the_Wiki-2ea44f?style=for-the-badge">
  </a>
</p>

---

## 👋 What is this?

Things I run into while working as a backend engineer, written up as short pages in the wiki. There's no fixed format and no schedule. When a topic is interesting enough, it goes in.

**👉 Everything lives in the [Wiki](https://github.com/Abdelrahman-7z7/backend-handbook/wiki).**

---

## 📚 What's inside

| Page | Topic |
| ---- | ----- |
| [Design Patterns](https://github.com/Abdelrahman-7z7/backend-handbook/wiki/Design-Patterns) | 10 patterns every backend ends up using: Repository, Factory, Singleton, Strategy, Observer, Builder, Adapter, Decorator, CQRS and Circuit Breaker |
| [Caching](https://github.com/Abdelrahman-7z7/backend-handbook/wiki/Caching) | 16 caching concepts: hit rate, cache-aside, TTL, eviction, key design, write patterns, stampede, avalanche, penetration, CDN, distributed caching, hot keys and failover |

More pages are added over time.

---

## 👀 A quick taste

### ⚡ Caching: why a cache can save your database

A database that handles 5K requests/s can still serve far more traffic when most reads never reach it. At a 90% hit rate, 10K reads a second turn into just 1K on the database.

```mermaid
flowchart LR
    R(["10K reads/s"]) --> C{"Cache"}
    C -->|"90% hit: 9K/s"| H["Served from the cache"]
    C -->|"10% miss: 1K/s"| DB[("Database<br/>can handle 5K/s")]
```

And the traps the page covers: a cache **stampede**, an **avalanche** of expiring keys, **hot keys**, and more.

### 🔌 Design Patterns: how a Circuit Breaker protects you

How a **Circuit Breaker** protects your app when a service you depend on goes down.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : repeated failures
    Open --> HalfOpen : after a wait time
    HalfOpen --> Closed : test requests succeed
    HalfOpen --> Open : test requests fail

    Closed : Requests flow normally
    Open : Requests blocked, fallback response
    HalfOpen : A few test requests allowed
```

---

## 💬 Feedback

Found a mistake or want a topic covered? [Open an issue](https://github.com/Abdelrahman-7z7/backend-handbook/issues).

If you find it useful, a ⭐ on this repo is always appreciated.
