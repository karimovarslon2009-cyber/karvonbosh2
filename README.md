# Karvonbosh2

Yuk tashish va haydovchilar uchun platforma: Next.js frontend, Python (FastAPI) backend va Supabase.

## Tuzilishi

- `app/`, `components/`, `hooks/`, `lib/` — Next.js ilovasi
- `backend/` — Python API (`server.py`)
- `supabase/migrations/` — SQL migratsiyalar
- `ISHGA_TUSHIRISH_QOLLANMASI.md` — to'liq qo'llanma

## Ishga tushirish

```bash
npm install
# .env.local faylini yarating:
# NEXT_PUBLIC_SUPABASE_URL=...
# NEXT_PUBLIC_SUPABASE_ANON_KEY=...
# NEXT_PUBLIC_MAPBOX_ACCESS_TOKEN=...
npm run dev
```

Backend:

```bash
pip install -r backend/requirements.txt
uvicorn server:app --reload --app-dir backend
```

Maxfiy kalitlar va `.env` fayllari repoga qo'shilmagan.
