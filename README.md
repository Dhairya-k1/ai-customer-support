# AI Customer Support

An AI-powered customer support system that monitors Gmail, classifies incoming emails, retrieves relevant information from a PostgreSQL knowledge base, and generates automated replies.

Built with **Python, Pydantic AI, Gmail API, and Supabase**, the system combines AI-driven classification with deterministic rules to handle routine queries and escalate sensitive issues to human agents.

## Features

- **Email Automation:** Polls Gmail and manages processing labels.
- **AI Classification:** Identifies customer intent, language, and knowledge-base section.
- **Knowledge-Based Responses:** Generates replies using Pydantic AI and PostgreSQL.
- **Smart Escalation:** Routes refunds, complaints, safety concerns, attachments, and unsupported requests to human agents.
- **Deterministic Rules:** Handles common product issues involving paddle boards, shelving, missing parts, and damaged items.
- **Reliable Processing:** Idempotent message handling, ticket tracking, and retry management.
- **Evaluation:** Golden-email test cases for classification and escalation.
- **Health Monitoring:** FastAPI health endpoint.

## Architecture

```text
       Gmail Inbox
            |
            v
      app/poller.py
            |
            v
     app/pipeline.py
            |
            v
     app/ai/decide.py
       /     |      \
Classifier  Agent   Rules
       \     |      /
            |
       Guard Checks
            |
       /          \
   Auto Reply   Escalation
       |             |
       v             v
   Gmail API     Human Review
            |
            v
    PostgreSQL / Supabase
```

## Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.13+ |
| AI Framework | Pydantic AI |
| Model Provider | Google Gemini |
| Email Integration | Gmail API |
| Database | PostgreSQL / Supabase |
| API | FastAPI |
| Dependency Management | uv |
| Evaluation | Pydantic Evals |

## Project Structure

```text
app/
  ai/                 # Classifier, agent, rules and schemas
  config.py           # Application settings
  db.py               # Database operations
  gmail.py            # Gmail integration
  guards.py           # Email filtering and safety checks
  pipeline.py         # Processing workflow
  poller.py           # Inbox polling
  main.py             # FastAPI application

evals/                # Golden-email evaluation
knowledge_base/       # Product and support documentation
playground/           # Local pipeline experiments
scripts/              # OAuth, Gmail and database utilities
supabase/
  migrations/         # Database migrations
```

## Getting Started

### Requirements

- Python 3.13+
- [uv](https://docs.astral.sh/uv/)
- Google Cloud OAuth credentials
- Gmail API access
- PostgreSQL or Supabase
- Google AI API key

### 1. Clone and Install

```bash
git clone <repository-url>
cd ai-customer-support
uv sync --dev
```

### 2. Configure Environment

Create a `.env` file using `.env.example`:

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REFRESH_TOKEN=
DATABASE_URL=
GOOGLE_API_KEY=

CLASSIFIER_MODEL=google:gemini-3.5-flash-lite
AGENT_MODEL=google:gemini-3.8-flash

POLL_INTERVAL_SECONDS=30
DASHBOARD_USERNAME=admin
DASHBOARD_PASSWORD=
PYDANTIC_AI_NO_BANNER=1
```

### 3. Set Up Gmail OAuth

1. Create a Google Cloud OAuth client.
2. Enable the Gmail API.
3. Download credentials as `credentials.json`.
4. Generate a refresh token:

```bash
python scripts/get_refresh_token.py
```

Add the generated credentials to `.env`.

### 4. Set Up Database

Start local Supabase:

```bash
supabase start
supabase db reset
```

Configure `DATABASE_URL` and seed the knowledge base:

```bash
python scripts/seed_knowledge_base.py
```

### 5. Run the Application

Start the Gmail polling worker:

```bash
python -m app.poller
```

Start the health API:

```bash
uv run fastapi dev app/main.py
```

Health endpoint: `http://127.0.0.1:8000/health`

## Testing

Run the golden-email evaluation suite:

```bash
python -m evals.run_evals
```

Run a local pipeline experiment:

```bash
python playground/try_pipeline.py
```

Evaluations cover classification, escalation decisions, and product-specific issue handling.

## Database

The application uses four PostgreSQL tables:

| Table | Purpose |
|---|---|
| `tickets` | Support tickets and thread status |
| `messages` | Inbound and outbound email history |
| `events` | Processing attempts and results |
| `knowledge_base` | Support documentation and answers |

## Safety and Escalation

The system combines AI decisions with deterministic Python checks to prevent unsafe or unsupported responses.

Requests involving refunds, order-specific actions, safety concerns, angry customers, attachments, insufficient knowledge, or unsupported topics are escalated to human agents.

**The application assists support staff; it does not autonomously issue refunds or arrange shipments.**

---

**Note:** Never commit `.env`, `credentials.json`, or Gmail refresh tokens to version control.