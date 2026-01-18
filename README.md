# Resume Analyzer & Job Fit Scorer Chatbot

**Resume Analyzer & Job Fit Scorer** is an AI-powered chatbot built with Flowise to help recruiters and job seekers. It extracts structured information from resumes, analyzes them against job descriptions, and provides an automated job fit score. This project demonstrates the integration of LLMs in workflow automation using Flowise.



## Features

- Extract structured data from resumes (experience, education, skills, etc.)
- Compare candidate profiles with job descriptions
- Generate a fit score for each candidate
- Provide insights and recommendations for recruiters
- Fully automated workflow using Flowise nodes



## Flowise Project Architecture

The project consists of **four key Flowise nodes**:

1. **Chat Prompt Template**
   - Holds the structured prompts for the chatbot
   - Guides how the LLM generates outputs based on input resumes and job descriptions

2. **LLM Gen (Large Language Model Generator)**
   - Generates text-based outputs based on prompts
   - Handles reasoning and scoring logic for job fit

3. **Chat OpenAI**
   - Connects to OpenAI’s ChatGPT model
   - Powers the conversational capabilities of the chatbot
   - Provides natural language summaries and recommendations

4. **Structured Output Parser**
   - Parses LLM outputs into a structured JSON format
   - Ensures data like scores, candidate skills, and recommendations can be programmatically accessed

---

## How It Works

1. The user provides a **resume** and a **job description**.
2. The **Chat Prompt Template** formats the inputs for the LLM.
3. **LLM Gen** analyzes the candidate against the job criteria.
4. **Chat OpenAI** generates a human-readable assessment.
5. **Structured Output Parser** converts the LLM outputs into structured JSON for easy interpretation and scoring.

---

## Tech Stack

- **Flowise** – For orchestration and node-based workflow
- **OpenAI / ChatGPT** – Large language model for analysis and reasoning
- **Structured Output Parser** – Converts LLM outputs to JSON

---

## Usage

1. Import the project JSON into Flowise.
2. Connect all nodes as per the workflow.
3. Input resume and job description.
4. The chatbot returns:
   - Candidate information summary
   - Job fit score
   - Skills match and gaps
   - Recommendations for next steps

---

## Future Improvements

- Integrate a **PDF or DOCX file loader** for automated resume parsing
- Add **multi-job analysis** for bulk candidate scoring
- Enhance the scoring algorithm with **weighted skills and experience**
- Build a **front-end interface** for recruiters

---

## License

This project is licensed under the MIT License.

---

## Author

**Manisha Priyadarshini** – AI & Workflow Automation Enthusiast