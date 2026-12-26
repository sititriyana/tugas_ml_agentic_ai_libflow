# LibFlow AI — Perpustakaan Universitas Harkat Negeri

Aplikasi **Agentic AI** untuk pengelolaan **Buku** dan **Ruang Rapat** menggunakan **Groq API (OpenAI-compatible)**, **LangGraph**, **MCP**, **Pydantic v2**, **FastAPI**, **SQLite**, dan **ReportLab PDF**.

## Fitur Utama

- **Chat AI**: Membantu pengguna mencari dan meminjam buku serta melakukan pemesanan ruang rapat.
- **Multi-turn Conversation**: Mengingat konteks percakapan sebelumnya.
- **Katalog**: Menampilkan daftar buku, ruang rapat, dan jadwal pemakaian.
- **Human-in-the-Loop (HITL)**: Memerlukan persetujuan pustakawan untuk tindakan tertentu yang berisiko.
- **PDF**: Menghasilkan bukti transaksi peminjaman buku dan pemesanan ruang.
- **Fault Injection dan Idempotency**: Mendukung pengujian ketahanan layanan dan mencegah transaksi ganda.

## Prasyarat

- Python 3.11 atau lebih baru.
- `uv` sebagai pengelola environment dan dependency.
- API key dari Groq.

### Instalasi uv (Windows)

Jalankan melalui PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Tutup dan buka kembali PowerShell setelah instalasi selesai.

## Cara Menjalankan di Windows

Masuk ke folder project:

```powershell
cd libflow-ai
```

Buat file `.env` berdasarkan template:

```powershell
copy .env.example .env
```

Buka file `.env`, kemudian sesuaikan konfigurasi Groq:

```env
SUMOPOD_BASE_URL=https://api.groq.com/openai/v1
SUMOPOD_API_KEY=<isi-api-key-groq>
DEEPSEEK_MODEL=openai/gpt-oss-120b
APP_HOST=127.0.0.1
APP_PORT=8000
```

**Catatan:** Gunakan API key Groq milik sendiri. Jangan mengunggah file `.env` atau membagikan API key ke publik.

Buat virtual environment dan instal dependency:

```powershell
uv venv
uv pip install -e ".[dev]"
```

Jalankan aplikasi:

```powershell
uv run python -m app.main
```

Buka aplikasi melalui browser:

http://127.0.0.1:8000

## Pengujian

Jalankan unit test menggunakan:

```powershell
uv run python -m pytest
```

Pengujian mencakup fungsi aplikasi, validasi aturan bisnis, Human-in-the-Loop, fault injection, dan idempotency.

## Tampilan Aplikasi

Aplikasi memiliki beberapa bagian utama:

- **Chat**: Interaksi pengguna dengan Agentic AI.
- **Katalog**: Informasi buku dan ruang rapat.
- **Kontrol**: Pemantauan proses dan persetujuan pustakawan.

## Struktur Project

```text
libflow-ai/
├── app/
├── data/
├── docs/
├── output/
├── tests/
├── .env.example
├── .gitignore
├── pyproject.toml
├── README.md
└── uv.lock
```

## Menjalankan MCP Server (Opsional)

```powershell
uv run python -m app.mcp_server.server
```

## Reset Data Demo

Gunakan tombol **Reset** pada aplikasi untuk mengembalikan data demo ke kondisi awal.

## Keamanan

- File `.env` tidak boleh diunggah ke GitHub.
- Jangan menuliskan API key asli di README.
- Gunakan `.env.example` sebagai template konfigurasi tanpa kredensial asli.

## Materi Ajar

- `docs/TECH_STACK.md` — Penjelasan teknologi yang digunakan.
- `docs/RUNDOWN_2SKS.md` — Panduan sesi praktikum dan skenario demo.