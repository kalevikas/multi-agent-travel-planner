# ✈️ AI Travel Booking System with Long-Term Memory

A state-of-the-art multi-agent travel planner built using **LangGraph**, **Groq (LLaMA 3.3 70B)**, **PostgreSQL** for persistent checkpointing, and a premium **Streamlit** dark-themed frontend.

The system utilizes four specialized AI agents working together in a compiled graph to deliver curated flight recommendations, hotels, and custom travel itineraries, retaining complete long-term memory across sessions.

---

## 📸 Dashboard Preview

![AI Travel Booking System Dashboard](screenshot.png)

---

## 🚀 Key Features

- **Multi-Agent Orchestration**: Powered by **LangGraph**, routing requests sequentially across specialized agents:
  1. **Flight Agent**: Fetches real-time flight data via the AviationStack API.
  2. **Hotel Agent**: Discovers local hotel accommodations using Tavily Search.
  3. **Itinerary Agent**: Synthesizes flight and hotel search results into a detailed schedule.
  4. **Final Agent**: Standardizes the final travel recommendation.
- **Long-Term Session Memory**: Integrated with **PostgreSQL (`PostgresSaver`)** to persist checkpoint states. Different sessions can be resumed or analyzed using custom User IDs (thread IDs).
- **Premium Dark UX**: A fully responsive Streamlit dashboard with custom CSS, visual hero banners, destination quick-chips, live agent pipeline logs, and downloadable travel plans.
- **Auto-Export**: Automatically saves generated travel plans in Markdown format under `travel_plans/`.

---

## 🛠️ Architecture

```mermaid
graph TD
    START([Start Query]) --> FA[Flight Agent]
    FA --> HA[Hotel Agent]
    HA --> IA[Itinerary Agent]
    IA --> FI[Final Agent]
    FI --> END([End / Deliver Plan])
    
    subgraph Persistence Layer [PostgreSQL Checkpointer]
        DB[(langgraph_memory)] <--> PostgresSaver
    end
    
    PostgresSaver <--> FA
    PostgresSaver <--> HA
    PostgresSaver <--> IA
    PostgresSaver <--> FI
```

---

## 📋 Prerequisites

Ensure you have the following installed:
- **Python**: `>=3.10` (tested on `3.13`)
- **PostgreSQL**: Running locally or hosted.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/multi-agent-travel-planner.git
cd multi-agent-travel-planner
```

### 2. Install Dependencies
Install all package dependencies via pip:
```bash
pip install langgraph langgraph-checkpoint-postgres langchain langchain-groq langchain-community langchain-tavily psycopg[binary] psycopg_pool python-dotenv tavily-python requests streamlit
```

### 3. Setup PostgreSQL Database
Log in to your PostgreSQL server and create a database for checkpoint persistence:
```sql
CREATE DATABASE langgraph_memory;
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory:
```env
GROQ_API_KEY = "your_groq_api_key"
TAVILY_API_KEY = "your_tavily_api_key"
AVIATIONSTACK_API_KEY = "your_aviationstack_api_key"
DATABASE_URL = "postgresql://postgres:password@localhost:5432/langgraph_memory"
```

---

## 🎮 Running the Application

### Option A: Interactive Command Line
Start the console interface:
```bash
python main.py
```

### Option B: Streamlit Web Dashboard (Recommended)
Launch the premium web UI:
```bash
streamlit run frontend.py
```

---

## 📂 Project Structure

```text
├── tools/
│   ├── flight_tool.py    # AviationStack API wrapper
│   └── tavily_tool.py    # Tavily Web Search wrapper
├── travel_plans/         # Auto-saved Markdown travel plans
├── .env                  # Environment secrets (ignored by git)
├── .gitignore            # Git exclusion rules
├── frontend.py           # Streamlit Web App UI
├── main.py               # LangGraph multi-agent flow & CLI entry point
├── README.md             # Project documentation
└── screenshot.png        # Web app dashboard preview
```
