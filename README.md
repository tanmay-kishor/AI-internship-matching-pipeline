# AI-Driven Recruitment & Internship Matching Pipeline

An automated, backend automation workflow built on **n8n** that ingests student resumes via form submissions, extracts profile data, and utilizes an AI Agent powered by **Google Gemini** to fetch and match candidates against real-time internship postings.

## How It Works
1. **Data Ingestion:** The workflow triggers instantly upon a user form submission carrying a PDF resume.
2. **Text Extraction:** Binary file processing extracts raw text from the uploaded document.
3. **Anti-Bot Firewalls Bypassed:** The pipeline utilizes the **Scrape.do Rotating Proxy API** via an HTTP Request tool to scrape live internship listings from protected portals (like Internshala) with a 100% bypass success rate.
4. **AI Analysis & Filtering:** A Google Gemini-powered AI Agent maps the candidate's core technical skills and engineering track directly to the scraped listings, optimizing the payload by processing text-only views to save on token limits.
5. **Automated Notification:** The top 5 matched roles are formatted into a clean Markdown table and fired directly to the user's inbox via Gmail.

## Tech Stack & Architecture
* **Automation Platform:** n8n
* **LLM Engine:** Google Gemini API
* **Web Scraping Infrastructure:** Scrape.do Proxy API Gateway
* **Core Integrations:** Gmail API, Binary File Parsers
