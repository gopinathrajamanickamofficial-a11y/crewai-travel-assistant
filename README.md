
# AI Travel Assistant using CrewAI

## 1. Project Overview

An AI-powered Travel Assistant developed using CrewAI and OpenAI's GPT-4o-mini model. The application accepts a city name from the user and recommends three must-visit tourist attractions with a brief description of each place.

This project demonstrates the fundamental concepts of Agentic AI using CrewAI, including Agent creation, Task definition, LLM integration and Crew execution.

## 2. Key Features

- AI-powered travel recommendations.
- Dynamic city input from the user.
- Role-based AI agent with defined goals and backstory.
- Integration with OpenAI GPT-4o-mini.
- Automated task execution using CrewAI.
- Structured recommendations in bullet-point format.
- Secure API key management using environment variables.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python 3.12 |
| Agentic AI Framework | CrewAI |
| Large Language Model | GPT-4o-mini |
| Environment Management | python-dotenv |
| Package Management | uv / pip |
| User Interface | Command Line Interface |
| Version Control | Git and GitHub |

## 4. Architecture and Workflow

```mermaid
flowchart TD
    A[User enters city name] --> B[CrewAI Crew]
    B --> C[Travel Recommendation Task]
    C --> D[Travel Assistant Agent]
    D <--> E[OpenAI GPT-4o-mini]
    D --> F[Crew Output]
    F --> G[Display 3 Must-Visit Places]
```

## 5. CrewAI Components

| Component | Implementation |
|---|---|
| LLM | GPT-4o-mini for reasoning and response generation |
| Agent | Expert Travel Agent |
| Role | Travel recommendation specialist |
| Goal | Identify three must-visit places in a city |
| Backstory | Travel agent with over 15 years of experience |
| Task | Generate three tourist attraction recommendations |
| Crew | Coordinate agent and task execution |
| Kickoff | Initiate the workflow |
| Output | Three places with brief descriptions |

## 6. Project Structure

```text
crewai-travel-assistant/
├── travel_assistant.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 7. Installation and Setup

### Step 1: Clone the repository

```bash
git clone <repository-url>
cd crewai-travel-assistant
```

### Step 2: Create a virtual environment

```bash
python3.12 -m venv .venv
```

### Step 3: Activate the virtual environment

Mac/Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

### Step 4: Install dependencies

Using uv (recommended):

```bash
pip install uv
uv pip install -r requirements.txt
```

Alternatively, using pip:

```bash
pip install -r requirements.txt
```

### Step 5: Configure environment variables

Create a `.env` file in the project root directory.

```ini
OPENAI_API_KEY=your_openai_api_key
```

Do not commit the `.env` file to GitHub.

## 8. How to Execute

Run the following command:

```bash
python travel_assistant.py
```

Enter the name of the city you would like to explore.

## 9. Sample Input and Output

### Input

```text
Enter the city you would like to explore: San Francisco
```

### Sample Output

- **Golden Gate Bridge:** An iconic suspension bridge offering spectacular views of San Francisco Bay.

- **Alcatraz Island:** A historic former federal prison and popular tourist attraction.

- **Fisherman's Wharf:** A vibrant waterfront destination known for seafood, shopping and entertainment.

## 10. Implementation Flow

1. Load environment variables from the `.env` file.
2. Collect the destination city from the user.
3. Initialize the OpenAI GPT-4o-mini model.
4. Create the Travel Assistant Agent.
5. Define the travel recommendation task.
6. Create a Crew with the agent and task.
7. Initiate execution using the kickoff() method.
8. Extract and display the final response.

## 11. Learning Objectives

- Understand the fundamentals of Agentic AI.
- Learn CrewAI Agent, Task and Crew components.
- Configure role, goal and backstory for an AI agent.
- Integrate an LLM with CrewAI.
- Pass dynamic user inputs to tasks.
- Understand agent execution and response generation.
- Manage API keys securely.

## 12. Current Limitations

- Recommendations are based on the LLM's existing knowledge.
- Real-time internet search is not implemented.
- Attraction opening hours and ticket prices are not verified.
- The application currently uses a single AI agent.

## 13. Future Enhancements

- Integrate real-time web search using SerperDevTool.
- Implement multiple specialized AI agents.
- Generate personalized travel itineraries.
- Include restaurant and hotel recommendations.
- Integrate weather and Google Maps APIs.
- Generate travel budget estimates.
- Develop a Streamlit-based user interface.
- Export travel itineraries as PDF documents.

## 14. Author

Gopinath Rajamanickam

AI Learning Project | CrewAI | Agentic AI | Generative AI
