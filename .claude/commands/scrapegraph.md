# ScrapeGraph Skill

Use ScrapeGraphAI to extract structured data from any URL using a natural language prompt.

## Usage

```
/scrapegraph <url> [prompt]
```

**Examples:**
```
/scrapegraph https://jobs.example.com/posting/123 "Extract job title, required skills, responsibilities, and qualifications"
/scrapegraph https://example.com "What does this company do? Extract name, description, and contact info"
/scrapegraph https://example.com/products "List all products with their names, prices, and descriptions"
```

If no prompt is provided, extract a general summary of the page content.

## What to do

1. **Parse arguments** from `$ARGUMENTS`: first token is the URL, remainder is the prompt. If no prompt given, use `"Extract and summarize the main content of this page"`.

2. **Check/install dependencies** by running:
   ```bash
   pip show scrapegraphai 2>/dev/null || pip install scrapegraphai 2>&1 | tail -5
   ```

3. **Detect the available LLM provider** by checking environment variables in this order:
   - `OPENAI_API_KEY` → use `openai/gpt-4o-mini`
   - `ANTHROPIC_API_KEY` → use `openai/gpt-4o-mini` with the key (note: ScrapeGraphAI uses LangChain; for Anthropic, install `langchain-anthropic` and use model `anthropic/claude-haiku-4-5-20251001`)
   - `GROQ_API_KEY` → use `groq/gemma2-9b-it`
   - `GEMINI_API_KEY` → use `google_genai/gemini-2.0-flash`
   - Neither → tell the user they need one of: `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GROQ_API_KEY`, or `GEMINI_API_KEY` set, then stop.

   ```bash
   echo "${OPENAI_API_KEY:+openai} ${ANTHROPIC_API_KEY:+anthropic} ${GROQ_API_KEY:+groq} ${GEMINI_API_KEY:+gemini}"
   ```

4. **Write and run a scraper script** to a temp file, then execute it:

   For OpenAI:
   ```python
   import json, os
   from scrapegraphai.graphs import SmartScraperGraph

   config = {
       "llm": {
           "model": "openai/gpt-4o-mini",
           "api_key": os.environ["OPENAI_API_KEY"],
       },
       "verbose": False,
       "headless": True,
   }

   scraper = SmartScraperGraph(
       prompt="""<USER_PROMPT>""",
       source="<USER_URL>",
       config=config,
   )

   result = scraper.run()
   print(json.dumps(result, indent=2, default=str))
   ```

   For Anthropic (requires `pip install langchain-anthropic`):
   ```python
   import json, os
   from scrapegraphai.graphs import SmartScraperGraph

   config = {
       "llm": {
           "model": "anthropic/claude-haiku-4-5-20251001",
           "api_key": os.environ["ANTHROPIC_API_KEY"],
       },
       "verbose": False,
       "headless": True,
   }

   scraper = SmartScraperGraph(
       prompt="""<USER_PROMPT>""",
       source="<USER_URL>",
       config=config,
   )

   result = scraper.run()
   print(json.dumps(result, indent=2, default=str))
   ```

   For Groq:
   ```python
   import json, os
   from scrapegraphai.graphs import SmartScraperGraph

   config = {
       "llm": {
           "model": "groq/gemma2-9b-it",
           "api_key": os.environ["GROQ_API_KEY"],
       },
       "verbose": False,
       "headless": True,
   }

   scraper = SmartScraperGraph(
       prompt="""<USER_PROMPT>""",
       source="<USER_URL>",
       config=config,
   )

   result = scraper.run()
   print(json.dumps(result, indent=2, default=str))
   ```

   For Gemini:
   ```python
   import json, os
   from scrapegraphai.graphs import SmartScraperGraph

   config = {
       "llm": {
           "model": "google_genai/gemini-2.0-flash",
           "api_key": os.environ["GEMINI_API_KEY"],
       },
       "verbose": False,
       "headless": True,
   }

   scraper = SmartScraperGraph(
       prompt="""<USER_PROMPT>""",
       source="<USER_URL>",
       config=config,
   )

   result = scraper.run()
   print(json.dumps(result, indent=2, default=str))
   ```

   Write the appropriate script to the scratchpad dir and run:
   ```bash
   python /tmp/scrapegraph_run.py
   ```

5. **Handle errors:**
   - If playwright is missing: run `playwright install chromium --with-deps` then retry
   - If `langchain-anthropic` is missing for Anthropic provider: `pip install langchain-anthropic` then retry
   - If the model is rate-limited or auth fails: report the exact error and suggest checking the API key
   - If the URL is unreachable: report it clearly

6. **Present results** in a clean, readable format. Parse the JSON output and display it as a markdown table or structured list depending on the data shape. Always show the raw JSON in a collapsible code block after the formatted view.

## Notes

- ScrapeGraphAI uses Playwright to render JavaScript-heavy pages — it handles SPAs automatically
- Results are always returned as Python dicts / JSON
- For multi-page scraping, the user can invoke multiple times or ask you to use `SmartScraperMultiGraph` with a list of URLs
- Keep the temp script in `/tmp/scrapegraph_run.py` so it can be inspected if needed
