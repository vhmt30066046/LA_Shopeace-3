# LA SHOPEACE

## 1. Web Structure Summary

All project files are directly in the `LA_Shopeace/` folder. Former subfolder names prefix related files (for example, `dsa_array.py`, `logic_core_engine.py`, and `interface_customer_index.html`) to avoid filename collisions.

- `server.py`, `init_db.py`, and `errors.py`: server, database setup, and shared error type
- `data_*.py`: database, cache, catalog loading, and product records
- `dsa_*.py`: hand-written data structures and algorithms
- `logic_*.py`: shopping engine and business logic
- `interface_*.py`, `interface_*.html`, `interface_*.js`, and `interface_*.css`: API gateway and web assets
- `test_dsa.py` and `check_rules.py`: tests and rule checker
- `README.md`, `requirements.txt`, and `render.yaml`: documentation and deployment configuration

Request flow: page → API Gateway → Core Engine → module → Cache → Database.

## 2. Main Features

**Customer** (`/`): register then log in; search; filter by price range, rating, category, shop type and shop name; sort by rating or price; "You may like this" and "Best sellers"; cart and wishlist with totals and Undo; checkout with stock check and simulated payment; order tracking and cancel.

**Admin** (`/admin`, `admin` / `12345678`): add, edit, delist products; change price and stock; process the order queue; ship, deliver, cancel; verify transactions and ordered items.

**DSA modules** (each file starts with an explanation):

| Structure / algorithm | Used for | Cost |
|---|---|---|
| Array | all collections | push O(1) average |
| Hash Map | sessions, carts, cache, indexes | O(1) average |
| Stack | Undo | O(1) |
| Queue | order fulfilment | O(1) |
| Merge Sort | price and rating indexes | O(n log n) |
| Binary Search | price range | O(log n) |
| Max Heap | best sellers, ranking | O(log n) per push/pop |
| Graph | "You may like this" | bounded neighbour walk |

**Rules and assumptions**
- The no-built-in rule covers the Python backend, where all business logic lives. The JavaScript only displays results and uses normal browser APIs (including a few text methods).
- Allowed primitives: `ord`, `chr`, `isinstance`, `open`; `csv`, `sqlite3`/`psycopg2`, `http.server`, `os`, `sys`, `time`, `threading`; `hashlib` and `secrets` for password and token security.
- The dataset has no stock column: each product starts with a demo stock of 5–100.
- The dataset has no sales column: popularity = `rating_count*3 + comment_count + liked_count + 50*units sold here`.
- Shop type (first match wins): official shop → `official`; overseas place name → `overseas`; Taiwan place name → `local`; otherwise `other`.
- Prices are in the dataset currency (TWD). Items are charged at `price_min`; shipping is the highest fee per shop.
- Undo history is kept in memory and resets on restart or checkout.
- Run one server process. Before any public deployment, change the admin password and put the app behind HTTPS.

## 3. Local Setup

Needs Python 3.9+. Run every command inside `la_shopeace/`. On Windows use `python`; on macOS/Linux use `python3`.

**1. Get the data.** Download from Kaggle: <https://www.kaggle.com/datasets/rebrowser/shopee-dataset> (free for research and non-commercial use with attribution to Rebrowser). Put your `shopee_cleaned.csv` in `la_shopeace/`. If you only have the raw Kaggle CSV files, unzip them into a folder and pass that folder to `--csv`.

**2. Create the SQLite database and load the CSV**

```bash
python init_db.py --csv shopee_cleaned.csv --db shopeace.db --reset
```

`--reset` deletes all existing tables (users and orders too). Raw prices (×100000) are detected automatically; force it with `--price-divisor 1` or `--price-divisor 100000`.

**3. Start the server**

```bash
python server.py
```

Open <http://127.0.0.1:8000> (shop: click **Register** first) or <http://127.0.0.1:8000/admin>. These addresses work only on the computer running the server, and only while it is running.

**4. Tests and rule check (optional)**

```bash
python -m unittest discover -s .
python check_rules.py
```

## 4. Permanent Public URL (Render + Neon)

Localhost links are not public URLs. To keep a shareable HTTPS address after closing your computer, deploy the app to a hosting service. This repository includes `render.yaml` for Render; the service's assigned `https://<service-name>.onrender.com` address remains the same across restarts while the service exists. On Render's free plan the service may sleep when idle, so the first visit can take a little while to load.

1. Put this project in a GitHub repository.
2. Create a PostgreSQL project at <https://neon.tech> and copy its connection string.
3. If you have the Kaggle CSV, load it into Neon from your computer before deploying. In PowerShell, set the connection string (replace the placeholder), then run:

   ```powershell
   $env:DATABASE_URL="postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require"
   python -m pip install -r requirements.txt
   python init_db.py --csv shopee_cleaned.csv
   ```

   If you do not have the CSV, the app adds its demo products at startup.
4. In the Render dashboard, choose **New → Blueprint**, connect the GitHub repository, and deploy. Render reads `render.yaml` and asks you to provide `DATABASE_URL` and `ADMIN_PASSWORD`. Set `DATABASE_URL` to the Neon connection string and choose a unique, strong admin password; do not use the local demo password `12345678`.
5. Once deployment is live, open the HTTPS URL shown by Render. The shop is at that URL; the admin page is the same URL with `/admin` appended. Use username `admin` and the `ADMIN_PASSWORD` value you set in Render.

The app's database and admin password are kept in Neon and Render environment variables, not in this repository. Do not share or commit the database connection string. A custom domain can also be attached in Render's dashboard.

## 5. PostgreSQL on Neon for Other Hosts

Set `DATABASE_URL` to the Neon connection string and install the PostgreSQL driver:

```powershell
$env:DATABASE_URL="postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require"
python -m pip install -r requirements.txt
```

For a hosting service, bind to `0.0.0.0` and use the port provided by the host. Set `ADMIN_PASSWORD` to a unique secret before exposing the app publicly. Loading full descriptions uses a noticeable part of a free Neon plan's storage; check your quota.