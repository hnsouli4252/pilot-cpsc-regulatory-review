# Public comment NLP prototype

Python batch companion to the existing Next.js keyword analysis. It does not replace the existing hazard taxonomy.

Install Python 3.11 dependencies: `pip install -r nlp/requirements.txt`.
Set REGULATIONS_GOV_API_KEY in your environment. Run:

    python nlp/analyze.py --docket CPSC-YYYY-NNNN --limit 200

Replace the example docket with an actual docket ID. For optional Groq labels, set GROQ_API_KEY and add --groq. GROQ_MODEL overrides the default model. No keys belong in source control.

The output JSON contains topic keywords, labels, original comment IDs, counts, unclassified records, missing text and retrieval failures. Exact normalized duplicate texts are fitted once but every retrieved submission is counted. Long texts may be truncated by the embedding model. Attachments and multi-topic passage analysis are not implemented. Counts do not measure public support or safety significance.

Groq is opt-in and receives topic keywords only; keywords can still contain personal information, so review data handling before enabling. Full-comment summaries, evidence extraction and dashboard integration are future work. This prototype has not been executed against a live docket.
