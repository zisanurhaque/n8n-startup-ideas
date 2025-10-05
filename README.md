# 📈 Zisan's AI-Powered Startup Idea Pipeline (n8n)

This workflow automates **Reddit Post Collection → AI Idea Extraction → Data Formatting → Supabase Database** using [n8n](https://n8n.io).  
It's designed to fetch posts from startup, e-commerce, and crypto/Web3 subreddits, identify actionable startup ideas using **Google Gemini AI**, structure the output, and store it in **Supabase** for analysis or dashboards.

---

## 🚀 Features

- 📌 **Automated Reddit scanning** for hot posts in targeted communities.
- 🤖 **AI-powered startup idea extraction** using Google Gemini + LangChain Agent.
- 🧹 **Automated JSON formatting and parsing** to match database schema.
- 🗃️ **Store structured startup ideas in Supabase**, including fields like idea summary, success metrics, pros, cons, and viability.
- ⚡ **Daily automated workflow** with scalable and reliable execution.

---

## 🔄 Workflow Overview

1. **Schedule Trigger (Daily Reddit Scan)**  
   Automatically scans startup, e-commerce, and crypto/Web3 subreddits for new hot posts.

2. **Fetch Posts from Reddit**  
   Retrieves up to 20 posts per subreddit and filters only the hot category.

3. **Extract Essential Fields**  
   Pulls the `title` and `selftext` fields from each post for processing.

4. **Merge & Aggregate Posts**  
   Combines posts from all subreddits into a single array for AI processing.

5. **Google Gemini Chat Model (LLM)**  
   Provides AI capabilities to interpret post content and identify startup ideas.

6. **Extract Startup Ideas (LangChain Agent)**  
   AI analyzes each post and outputs structured JSON containing startup ideas, success metrics, pros, cons, and viability.

7. **LLM Output Parser**  
   Cleans and formats AI output to comply with Supabase schema.

8. **Split & Insert into Supabase**  
   Each idea is inserted as a separate row into the Supabase database for further analysis or dashboard integration.

---

## 📂 Files Included

- `n8n-startup-ideas.json` → The sanitized n8n workflow export (safe for public sharing).
  - All sensitive IDs/tokens are replaced with placeholders.
  - Replace placeholders with your own credentials before running.

---

## 🔐 Security Notes

This example uses **placeholders** instead of real credentials:

- `<REDACTED_GOOGLE_PALM_CREDENTIAL_ID>` → Replace with your Google Gemini credential ID.
- `<REDACTED_REDDIT_CREDENTIAL_ID>` → Replace with your Reddit OAuth2 credential ID.
- `<REDACTED_SUPABASE_CREDENTIAL_ID>` → Replace with your Supabase API Key.

⚠️ Always:

- Keep API keys and credentials **private**.
- Restrict Supabase permissions to your team only.
- Use **n8n’s Credentials Manager** for secure storage.

---

## ⚙️ Setup Instructions

1. Import the `n8n-startup-ideas.json` file into your **n8n instance**.
2. Replace placeholders with your actual values:
   - Google Gemini API Key
   - Reddit OAuth2 credentials
   - Supabase API Key and table ID
3. Enable the workflow and verify scheduled execution.
4. Check Supabase database for structured startup ideas.
5. Adjust subreddit targets or post limits as needed.

---

## 🧪 Example Use Case

- Daily workflow runs and fetches posts from:

  - Subreddits: `r/startup`, `r/ecommerce`, `r/cryptotechnology`
  - Limit: 20 posts each
  - Category: Hot

- Workflow execution:

  - AI generates structured JSON containing startup ideas with fields:
    - `startupIdea`, `success`, `successDetails`, `goodIdea`, `pros`, `cons`
  - Each idea is inserted into Supabase as a separate row.
  - Researchers or businesses can analyze trends and explore viable startups.

---

## 📖 Documentation & Resources

Helpful resources for extending this workflow:

### 📘 Setup Guide

- Configure Google Gemini API credentials in n8n.
- Set up Reddit OAuth2 credentials for API access.
- Create Supabase table with columns matching AI output schema.
- Deploy n8n workflow and enable schedule trigger.

### 🔑 Integration Notes

- Google Gemini (via LangChain) requires **Palm API credentials**.
- Reddit requires an **OAuth2 token** (stored in n8n).
- Supabase requires an **API token**.
- Code nodes ensure AI responses are properly structured for database insertion.

### 🌐 Resource Links

- [n8n Documentation](https://docs.n8n.io/)
- [Google AI Studio (Gemini)](https://aistudio.google.com/)
- [LangChain Documentation](https://js.langchain.com/docs/)
- [Reddit API Reference](https://www.reddit.com/dev/api/)
- [Supabase Documentation](https://supabase.com/docs)

---

## 📸 Case Study and Demo

[Detailed Case Study](https://zisanurhaque.vercel.app/case_studies/n8n-startup-ideas)

---

## 📜 License

This project is for **educational and portfolio purposes**.  
You are free to use, modify, and adapt it for your own projects.

---
