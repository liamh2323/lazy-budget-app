# Lazy Budget

I hate budgeting, but I hate not having money more. Lazy Budget takes the bank statements you already download, sorts every transaction into a category, and remembers your choices so the next statement sorts itself.

**Live:** [lazy-budget-app.onrender.com](https://lazy-budget-app.onrender.com) (free tier, so the first load can take up to a minute)

## How it works

1. Upload a statement: AIB CSV or Revolut XLSX.
2. Map each new merchant to a category once, e.g. "Tesco" to "Food".
3. Every future upload applies those mappings automatically. Duplicate rows are skipped, so overlapping statements are safe to upload.

## Features

- Dashboard with spending by category, monthly trends and top merchants
- Split one transaction across several categories
- Write off or hide merchants you don't want counted
- Accounts with hashed passwords and JWT sessions in HTTP-only cookies
- Rate-limited login and upload size limits

## Tech stack

| Layer    | Tools                                                    |
| -------- | -------------------------------------------------------- |
| Backend  | Node.js, Express 5                                       |
| Database | PostgreSQL (hosted on Supabase), `pg` with parameterised queries |
| Auth     | bcrypt, jsonwebtoken, cookie-parser, express-rate-limit |
| Parsing  | multer, csv-parse, exceljs                               |
| Frontend | HTML, vanilla JavaScript, Tailwind CSS                   |
| Hosting  | Render                                                   |

## Design notes

- **Deduplication:** each transaction gets an MD5 hash of date, amount, merchant and user. The `hash` column is unique, so re-uploading a statement inserts nothing new (`ON CONFLICT (hash) DO NOTHING`).
- **Merchant mapping:** mappings are stored per user and loaded once per upload into a lookup table, so categorising is a single pass over the file.
- **Splits:** the parts are stored in `transaction_splits` and must sum to the original amount. Totals queries use `NOT EXISTS` to count split transactions by their parts rather than twice.

## Project structure

```
server.js            Express app, middleware, rate limits, /health
db/index.js          Postgres connection pool
middleware/          JWT verification and cookie handling
routes/              auth, categories, mappedMerchants, transactions, upload
public/              Frontend pages and scripts
scripts/             One-off maintenance (duplicate clean-up)
```

## Running locally

Requires Node.js 18+ and a PostgreSQL database.

```bash
git clone https://github.com/liamh2323/lazy-budget-app.git
cd lazy-budget-app
npm install
```

Create a `.env` file:

```
DATABASE_URL=postgres://user:password@host:5432/dbname
JWT_SECRET=any-long-random-string
PORT=3000
```

Then run:

```bash
npm start
```

Open http://localhost:3000.

## Roadmap

- PDF statement parsing
- More banks
