# Shahid-e-Khair-Backend

> **A Sadaq-e-Jariayh Project — Dedicated to Muhammad Shahid**

## About

Shahid-e-Khair is an ongoing charity (Sadaq-e-Jariayh) project dedicated to the memory of **Muhammad Shahid**. It serves as a living tribute by providing access to Islamic content — Quranic verses, hadiths, and duas — so that every time someone benefits from this knowledge, the reward flows to him. May Allah grant him the highest ranks in Jannah. 🤲

---

## Tribute — Eid Scene Illustration

*A peaceful Studio Ghibli–style anime illustration of an emotional Eid day scene at a graveyard during sunset.*

Two men — a father and his son — stand side by side from the back, facing a simple grave bearing the name **"Muhammad Shahid"**. The environment is calm: soft golden sunlight, lush greenery, small white flowers, and birds gliding through the sky.

The son (younger, wearing glasses and a dark-colored shalwar kameez) stands slightly to the right, gently placing his hand on his father's left shoulder. The father (wearing a light-colored shalwar kameez, no glasses) stands quietly beside him — both looking toward the grave in silence and remembrance.

Above in the sky, a soft, semi-transparent figure of their elder brother appears within the clouds — clean-shaven, wearing a backpack, looking peaceful and at rest. In the far background, a subtle dreamy skyline hinting at Italy (soft dome architecture like Rome) blends into the clouds, symbolizing the distance he traveled and the memories he left behind.

The overall mood is **emotional, spiritual, and peaceful** — not dark. Soft lighting, warm tones, Ghibli-style detailing, cinematic composition.

---

## API Overview

Base URL: `/api/entries`

| Method | Endpoint              | Description                          |
|--------|-----------------------|--------------------------------------|
| GET    | `/`                   | Get all entries                      |
| GET    | `/latest`             | Get the 10 most recent entries       |
| GET    | `/search?q=query`     | Full-text search across entries      |
| GET    | `/type/:type`         | Filter by type (`hadith`/`verse`/`dua`) |
| GET    | `/:id`                | Get a single entry by ID             |
| GET    | `/tag/:tag`           | Filter entries by tag                |
| POST   | `/`                   | Create a new entry                   |
| PUT    | `/:id`                | Update an existing entry             |
| DELETE | `/:id`                | Delete an entry                      |

## Getting Started

```bash
# Install dependencies
npm install

# Start in development mode (with hot-reload)
npm run dev

# Start in production mode
npm start
```

Copy `.env.example` to `.env` and configure your MySQL connection:

```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=daily_deen
PORT=3002
```

Run the schema from `db_backups/schema.sql` to create the database table.

---

*"When a person dies, all their deeds end except three: a continuing charity, beneficial knowledge, or a child who prays for them."* — Prophet Muhammad ﷺ (Sahih Muslim)
