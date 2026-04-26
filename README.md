# The Newsroom — Multi-Agent AI Content Studio

Watch 6 specialized AI agents collaborate in real time to research, write, fact-check, and publish a polished article from a single topic.

## Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+
- Anthropic API key → https://console.anthropic.com
- Tavily API key (free tier) → https://tavily.com

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env and add your API keys
uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173**, enter a topic, and click **Run newsroom**.

## Agents

| Agent | Role |
|---|---|
| Researcher | Runs 3 search queries, scores sources by credibility |
| Angle Finder | Proposes 3 narrative angles, picks the strongest |
| Writer | Drafts 600–900 word article section by section |
| Fact Checker | Verifies every claim, annotates with [VERIFIED] / [FLAG] |
| Editor | Cuts for quality, can send back once for revision |
| Publisher | Assembles final Markdown with headline + subheadline |
