# AI Research Agent (n8n Workflow)

An automated AI-powered research assistant built with **n8n**, **Tavily Search API**, **Groq**, and a **JavaScript Code** node. It accepts a research topic via chat, retrieves live web results, summarizes and structures them with an LLM, and outputs a styled HTML research report.

## Architecture & Workflow

`Chat Trigger` → `Edit Fields` → `HTTP Request (Tavily Search API)` → `AI Agent (Groq Chat Model)` → `Code in JavaScript (Markdown → HTML)`

### Nodes Used
1. **When chat message received** – Accepts the user's research topic.
2. **Edit Fields** – Maps/normalizes the incoming chat query.
3. **HTTP Request** – Sends a `POST` request to `https://api.tavily.com/search` to fetch live web sources.
4. **AI Agent + Groq Chat Model** – Analyzes retrieved search results and writes a structured research report.
5. **Code in JavaScript** – Converts the Markdown report into semantic HTML (`<h1>`, `<h2>`, `<h3>`, `<ul>`, `<ol>`, `<p>`, `<strong>`, `<em>`) wrapped in a styled `<!DOCTYPE html>` document.

## Setup & Usage

1. **Import the Workflow**
   - Open n8n and go to **Workflows → Import from File**.
   - Select `ai-research-agent.json` (exported from `AI research agent`).
2. **Configure Credentials / Keys**
   - Add your **Groq** API credential to the **Groq Chat Model** node.
   - Replace `YOUR_TAVILY_API_KEY` in the **HTTP Request** node body (or store it in credentials/environment variables).
3. **Run & Export**
   - Open the **Chat** panel and enter a topic (e.g., `What is Neural networks?` or `Explain about LLM`).
   - Inspect the `html` output from **Code in JavaScript** and save it as `report.html` to view in a browser.
   Clear instructions and formatting constraints keep sections consistent, reduce off-topic filler, and make downstream HTML conversion predictable.
5. **What production improvements can be added?**
   - Move API keys to n8n credentials or environment variables.
   - Add error-handling branches and retries for rate limits or empty queries.
   - Include source citations/URLs in the final HTML report and add caching for repeated topics.
