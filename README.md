# TechPulse — Automated Tech News LinkedIn Poster
   
   An n8n workflow that scrapes trending AI/software engineering news, 
   generates human-sounding LinkedIn content using AI, creates a matching 
   visual, and auto-publishes daily.
   
   ## Architecture
   Daily Schedule Trigger
↓
Fetch Trending Tech News (Google News RSS)
↓
Convert RSS to JSON
↓
Split News Items
↓
Pick Top News (Limit)
↓
Map News Fields
↓
Clean Title & Description (Code node)
↓
Generate Post Content (AI Agent — Gemini)
↓
Parse AI JSON Output (Code node)
↓
Generate Post Image (Pollinations.ai)
↓
Post to LinkedIn (native LinkedIn node)

The workflow runs once daily, fetches the latest trending AI/software 
engineering news, picks the top story, and uses an AI agent to write a 
genuine, opinion-driven post (hook + content + hashtags) rather than a 
robotic news summary. It then generates a matching editorial-style image 
and publishes everything to LinkedIn automatically.
   
   ## Tools Used
   - n8n (workflow automation)
   - Google Gemini (content generation)
   - Pollinations.ai (image generation)
   - LinkedIn API
   
   ## Setup

1. Import `TechPulse.json` into your n8n instance (Workflows → Import from File)
2. Add credentials:
   - **Google Gemini API** — for AI content generation
   - **LinkedIn OAuth2** — for auto-posting (Post As: Person)
3. Update the news search query in the "Fetch Trending Tech News" node 
   to match your interests (default: AI, machine learning, software 
   development)
4. Set your LinkedIn "Person Name or ID" in the LinkedIn node
5. Activate the workflow — it will run daily on the configured schedule

**Note:** Image generation uses Pollinations.ai (free, no API key required).
   
