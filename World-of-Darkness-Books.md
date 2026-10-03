# World of Darkness Books

The Storyteller can look things up in your rule books through RAG (ChromaDB). The books themselves are copyrighted, so they are never in the repo. Bring your own PDFs.

## Where they go

Put the PDFs anywhere under `books/`. The scripts search it recursively, so any folder layout works, for example:

```
books/World_of_Darkness/
├── Classic World of Darkness/
├── New World of Darkness/
├── oWoD/
├── nWoD/
└── V5/
```

Everything under `books/` except the scripts is gitignored. If you keep one big tarball of your library, the convention is `data/World_of_Darkness.tar` (also gitignored). Unpack it with:

```bash
tar xf data/World_of_Darkness.tar -C books --no-same-owner
```

## Pipeline

The three steps are separate on purpose. Importing everything into one campaign makes answers worse, so import per campaign.

### 1. Sync (optional)

`books/sync.sh` downloads a mirror from `BOOK_SOURCE_URL` in `.env`. It makes its own virtualenv, resumes, retries, and asks before deleting duplicates. Skip it if you already have the PDFs.

### 2. Parse

```bash
cd books
python parse_books.py --workers 8          # text + chunks into books/parsed/
python parse_books.py --embeddings         # also precompute embeddings (GPU helps)
```

Other options: `--books-dir`, `--output-dir`, `--chunk-size`, `--overlap`, `--force`, `--embedding-model`, `--embedding-batch-size`. Already parsed PDFs are skipped unless you pass `--force`. Keep `--workers` well below your core count.

### 3. Import into ChromaDB per campaign

```bash
python import_to_rag.py --list-sets
python import_to_rag.py --import-set core_only --campaign-id 0       # shared core rules
python import_to_rag.py --import-set vampire_basic --campaign-id 1   # one campaign
python import_to_rag.py --list-imported --campaign-id 1
```

Book sets: `core_only`, `vampire_basic`, `vampire_full`, `werewolf_full`, `mage_basic`, `crossover`. The importer talks to ChromaDB on `localhost:8000`, so the stack must be running.

## Duplicates

Libraries often have Hi-Res and Low-Res copies of the same book. Import only one of each, or you get the same passage twice in every answer.
