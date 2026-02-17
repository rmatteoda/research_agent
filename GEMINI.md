# Using the Interactive Research Scout Agent

This file provides instructions for using the interactive Research Scout agent with the Gemini CLI.

## Overview

This agent is designed to be interactive. It will guide you by asking for the necessary information to generate a research scout report. The agent's behavior is defined in `./agents/research-scout.md`, and the structure of its final report is based on `PROMPT.md`.

## Usage

Simply start the agent using the `gemini-cli`. It will then prompt you to enter the required details.

### Step 1: Start the Agent

Run the following command in your terminal:

```bash
gemini -a ./agents/research-scout.md
```

### Step 2: Provide Information

The agent will greet you and ask for the following:
*   **Context Type** (Event, Topic, Area, Market, Company)
*   **Context Name** (e.g., HLTH 2025; Generative AI in Healthcare)
*   **Area of Focus** (optional)
*   **Primary URLs** (optional, e.g., event site, exhibitor list, industry hub)
*   **Research Material Folder** (optional)

Simply type your answers in the terminal when prompted.

### Step 3: Receive and Find Your Report

Once you provide the details, the agent will confirm them and generate the full research scout report. The report will be displayed in the terminal and also saved automatically to a new file.

*   **Location:** The report will be saved in a `/reports` folder.
*   **Filename:** The file will be named using the format `{date}-{context-name}-report.md` (e.g., `2025-09-25-generative-ai-in-healthcare-report.md`).

## Customization

*   **To change the agent's behavior or questions:** Modify the `./agents/research-scout.md` file.
*   **To change the structure of the final report:** Modify the `PROMPT.md` file.
