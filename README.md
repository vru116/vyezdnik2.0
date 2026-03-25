# Vyezdnik — MVP (ДЗ2)

**Въездник** — цифровой гид по правилам въезда в разные страны. MVP-версия позволяет выбрать страну и задать вопрос в чат-формате: backend маршрутизирует запрос между агентами и формирует ответ, используя RAG-поиск по базе знаний.

## Структура проекта

```bash
vyezdnik2.0/
├── backend/        # FastAPI, агенты, RAG, скрипты подготовки данных
├── frontend/       # интерфейс на Next.js
├── README.md
└── design.md
```

## Ключевые фичи MVP

- чатовый интерфейс (frontend)
- API для чата и health-check (backend)
- мультиагентная маршрутизация запросов
- подготовка базы знаний и загрузка в векторное хранилище (скрипты)

## Локальный запуск (MVP)

Нужно установить:

- Python 3.11+
- Node.js 20+
- запущенные Redis и Qdrant (любым удобным способом)

### Backend

```bash
cd backend
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

По умолчанию:

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:8000`

## API (основное)

- `GET /health`
- `POST /chat`
- `GET /metrics`
