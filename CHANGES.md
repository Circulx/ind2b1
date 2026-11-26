# MongoDB-only storage — what was fixed

## Why data was not reaching your database
1. **`npm run dev` silently used a database on your computer.** When `scripts/dev.mjs` could not read
   `MONGODB_URI` from `.env.local` (its own simple parser fails on a file saved with a byte-order mark, a line
   starting with `export`, etc.), it started a private MongoDB in `./.mongo-data` and pointed the app at it.
   Everything was saved there, not in your database.
   → Removed. `.env` files are now read with Next.js's own loader, and the app and every script stop with a
   clear message when `MONGODB_URI` is missing.
2. **Wrong database name.** `MONGODB_DB` defaulted to `ind2b` and overrode the database named in your URI,
   so data went to a database called `ind2b` while you were looking at e.g. `…mongodb.net/shopdb`.
   → The name is now `MONGODB_DB`, else the one in the URI, else `ind2b`. The server prints the host and
   database it uses at start-up.
3. **Clearing a field did not save.** Mongoose drops `undefined` from updates, so removing a product's HSN
   (or its B2B tiers) left the old value in MongoDB. Same for an old plugin-rejection note.
   → Cleared fields are now removed with `$unset`.
4. **Templates and the plugin catalogue were only in code.** → New `templates` and `apps` collections,
   seeded from `src/lib/catalog.ts` on first use (existing plugin review decisions are carried over).
   Merchant dashboard, start wizard, template gallery, admin and super admin consoles all read them from MongoDB.
5. **Images on disk.** Files saved in `./.uploads` by older versions are now copied into MongoDB (GridFS)
   the first time they are requested. Nothing is written to disk.

## Files
New: `scripts/load-env.mjs`, `scripts/migrate-local-data.mjs`, `src/lib/services/catalog.ts`
Changed: `scripts/dev.mjs`, `scripts/reset-db.mjs`, `scripts/create-superadmin.mjs`, `src/lib/env.ts`,
`src/lib/db/connect.ts`, `src/lib/db/models/index.ts`, `src/lib/services/index.ts`, `src/lib/services/platform.ts`,
`src/lib/media/storage.ts`, `src/actions/{dashboard,superadmin-portal,superadmin,admin}.ts`,
`src/app/{admin,superadmin}/…/templates/page.tsx`, `src/app/dashboard/(shell)/online-store/page.tsx`,
`src/app/superadmin/(portal)/stores/[id]/page.tsx`, `AUTH.md`, `DATABASE.md`
Everything else is unchanged.

## After copying the files
1. `.env.local` must contain your connection string, e.g.
   `MONGODB_URI=mongodb+srv://USER:PASSWORD@cluster0.xxxxx.mongodb.net/ind2b?retryWrites=true&w=majority`
   (optional: `SEED_DEMO_DATA=false` if you don't want demo stores in an empty database).
2. Add this line to `"scripts"` in `package.json`:
   `"db:migrate-local": "node scripts/migrate-local-data.mjs"`
3. If you have `./.mongo-data` or `./.uploads` from before, run `npm run db:migrate-local -- --dry-run`,
   then `npm run db:migrate-local` (stop `npm run dev` first).
4. `npm run dev` and check the first lines: `▸ MongoDB: … database "…"` and
   `[ind2b] Connected to MongoDB …, database "…"`.
