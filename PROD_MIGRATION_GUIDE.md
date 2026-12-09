# Production Server Migration Guide: Frappe Metabase

Since **`sakshi736/frappe_metabase` is a public repository**, no GitHub SSH deploy keys or access tokens are required. You can update your production server in seconds using HTTPS.

---

## Quick One-Liner Script for Production

You can SSH into your production server and run:

```bash
cd ~/frappe-bench/apps/frappe_metabase && \
git remote set-url origin https://github.com/sakshi736/frappe_metabase.git && \
git fetch origin && \
cd ~/frappe-bench && \
bench update --pull --apps frappe_metabase && \
bench build --app frappe_metabase && \
bench restart
```

---

## Detailed Step-by-Step Instructions

### Step 1: SSH into your Production Server & Change Directory
```bash
cd ~/frappe-bench/apps/frappe_metabase
```

### Step 2: Update the Git Remote URL
```bash
git remote set-url origin https://github.com/sakshi736/frappe_metabase.git
```

Verify that origin is updated:
```bash
git remote -v
```
*(Should output `https://github.com/sakshi736/frappe_metabase.git`)*

---

### Step 3: Fetch & Verify Git Connection
```bash
git fetch origin
git status
```

---

### Step 4: Pull Latest Code, Build Assets & Restart Bench
Navigate back to your bench root directory:
```bash
cd ~/frappe-bench

# Pull latest commits
bench update --pull --apps frappe_metabase

# Recompile frontend assets
bench build --app frappe_metabase

# Restart supervisor/bench services
bench restart
```

---

## Verification

1. Open your production site URL.
2. In the Frappe Awesomebar, search for **Metabase Settings** to verify the configuration.
3. Open any **Metabase Dashboard** or the **Metabase Gallery** page (`/app/metabase-gallery`) to verify live dashboard embedding.
