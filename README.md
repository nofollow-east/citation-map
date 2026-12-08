# Citation map

A free tool from the Nofollow East Lab. Ask AI search the questions your buyers ask, then see which websites it cites.

**Status:** v1

## What it does
- Sends up to 6 questions to Perplexity, ChatGPT (OpenAI), Claude (Anthropic) and Gemini (Google) with web search turned on, using your own keys.
- Maps each question to the sites cited, ranks the most cited sites, and shows where your domain is missing.
- Copies every source as CSV.
- Demo mode shows sample data with no key.

## Privacy
Runs in your browser. Your key stays in the page's memory and is sent only to Perplexity. Nothing is stored.

## Limits
- Perplexity's citations are not the same as what ChatGPT, Gemini or Google AI Overviews cite. Treat this as one lens.
- AI answers vary run to run. Run it a few times.
- Browser calls depend on Perplexity allowing direct browser requests. If blocked, you will see an error.

## Run locally
No build step. Open `index.html` in a browser.

## License
MIT

## Assistants and caveats
- **Perplexity:** searches the web on every answer.
- **ChatGPT (OpenAI):** Responses API with the `web_search` tool. The model decides whether to search, so some answers may cite nothing.
- **Claude (Anthropic):** web search tool. Your organization admin must enable web search in the Console.
- **Gemini (Google):** grounding with Google Search. Links come back as Google redirect links, so sites are identified by the domain Google reports.
- Costs rise with questions x assistants. Model names change often and are editable.
- The request and citation formats follow each provider's current documentation, but have not been tested live. Test with your own keys.
