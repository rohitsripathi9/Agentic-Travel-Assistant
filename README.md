# illuGo

A multi-agent AI travel planner that converts a natural-language trip request into a structured travel plan including flight suggestions, hotel recommendations, and a day-by-day itinerary.

## Tech Stack

- Python 3.10+
- FastAPI + Uvicorn
- LangGraph (multi-agent orchestration)
- LangChain + LangChain-Groq
- Groq LLMs
- PostgreSQL (conversation state persistence via LangGraph checkpoint)
- Tavily API (hotel/web search)
- AviationStack API (flight data)
- Jinja2 + HTML/CSS/JS (frontend)

## Architecture

The backend defines a LangGraph state graph with four sequential agents:

1. **Flight Agent** - queries AviationStack for flight options
2. **Hotel Agent** - uses Tavily search to find accommodation
3. **Itinerary Agent** - generates a structured day-by-day plan
4. **Response Agent** - formats the final user-facing output

Agent state is persisted across turns using `langgraph-checkpoint-postgres`.

## Project Structure

```
.
├── app.py              # FastAPI entry point
├── backend.py          # LangGraph workflow definition
├── requirements.txt    # Python dependencies
├── Dockerfile          # Container setup
├── static/             # Frontend static assets
├── templates/          # Jinja2 HTML templates
└── tools/              # Flight and web search tool wrappers
```

## Setup

### Prerequisites

- Python 3.10+
- PostgreSQL instance
- API keys: Groq, Tavily, AviationStack

### Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/travel_db
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
DEFAULT_ORIGIN_IATA=DAC
```

### Install

```bash
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Run

```bash
python app.py
```

Open `http://127.0.0.1:8000/` in your browser.

## API

| Method | Endpoint       | Description            |
|--------|----------------|------------------------|
| GET    | /health        | Health check           |
| POST   | /api/travel    | Submit a travel request |

Example:

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message": "Plan a 3-day trip to Tokyo with a budget of $1200"}'
```

## Docker

```bash
docker build -t illugo .
docker run -p 8000:8000 --env-file .env illugo
```

## License

MIT
