# Minggu 12 — Automasi CI/CD

## Deskripsi
Implementasi pre-commit hook (Ruff), linting, formatting (Black), unit testing (pytest), dan pipeline CI GitHub Actions dengan coverage gate minimal 80%.

## Cara Menjalankan Lokal
`ash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
ruff check .
black --check .
pytest --cov=. --cov-report=term-missing --cov-fail-under=80
`

## Ringkasan Pipeline CI
Workflow .github/workflows/ci.yml otomatis berjalan pada setiap push dan pull_request ke branch main:
1. Install dependencies (equirements.txt)
2. Lint dengan uff check .
3. Format check dengan lack --check .
4. Unit test & coverage gate minimal **80%** (pytest --cov=. --cov-fail-under=80)

## Author
- **Nama:** Athif Abril Yudicia Elghifari
- **NIM:** E41252310
- **Kelas:** F
