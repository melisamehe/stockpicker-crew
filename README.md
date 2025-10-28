# Stock Picker Crew

Automate your search for investment gems using multi-agent AI with CrewAI.

This project builds a collaborative team of AI agents that analyze stocks, gather insights, and generate reports automatically — all powered by CrewAI
.
<img width="1536" height="1024" alt="Çok Ajanlı AI Sistemi Taslağı" src="https://github.com/user-attachments/assets/568fcb3a-9f98-48c3-8425-fef91489790b" />

## 🚀 Features

- 🤖 Multi-agent collaboration for financial research

- 📊 Automated stock analysis and data gathering

- 🧩 Customizable agent logic and tasks

- 📁 Generates a research report (report.md) with summarized insights

## ⚙️ Installation

Requirements:

- Python >=3.10 <3.13

- UV
 (dependency management)

 ```bash
pip install uv
 ```

Then, navigate to your project folder and install dependencies:
```bash
crewai install
```

Don’t forget:
Create a .env file and add your OpenAI key:
```bash
OPENAI_API_KEY=your_api_key_here
```
## 🧩 Customization

You can easily modify agents and their tasks:

- src/stock_picker/config/agents.yaml → define agents and their roles

- src/stock_picker/config/tasks.yaml → define the tasks they perform

- src/stock_picker/crew.py → customize logic and tools

- src/stock_picker/main.py → add your own inputs

## ▶️ Running the Project

From the root folder:
```bash
crewai run
```

This starts the Stock Picker Crew, and the agents collaborate to produce a report on investment research.

## 📘 Example Output

By default, the system generates a report.md file containing a collaborative research summary (e.g., LLMs or stock analysis).
