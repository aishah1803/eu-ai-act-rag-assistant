# EU AI Act RAG Assistant

A small **retrieval-augmented generation (RAG)** prototype that answers questions about the **EU AI Act** using only a curated set of its provisions. It cites the section it relied on, and it says so when the answer is not in its sources instead of guessing.

Built as a practice project for an interview pitch.

## Why this matters

General-purpose chatbots can sound confident while getting the law wrong. For AI governance and compliance work, an answer is only useful if it is **grounded in the actual text**, **traceable to a source**, and **honest about what it doesn't know**. This project explores how RAG can support that.

## How it works

1. **Knowledge base:** 17 excerpts from the EU AI Act, covering Article 5 (prohibited AI practices), selected areas of Annex III (high-risk AI systems) and Article 50 (transparency obligations).
2. **Embed:** each excerpt is turned into a vector with the Gemini embedding model (`gemini-embedding-2`, 3,072 dimensions).
3. **Retrieve:** the user's question is embedded the same way, compared with every excerpt using cosine similarity, and the top 3 matches are selected.
4. **Generate:** `gemini-3.5-flash` answers using **only** those excerpts, must cite a section label for every point, and must reply *"I don't know based on these sections."* if the answer is not there.

The notebook also compares token usage at different "thinking" levels.

## Example: a grounded refusal

**Question:** *What are the fines for breaking the AI Act?*

Penalties are set out in a part of the Act that is not in this knowledge base. Retrieval returned the closest Article 5 excerpts (similarity scores of about 0.68–0.70), and the model correctly replied **"I don't know based on these sections."** instead of inventing an answer. This is the behaviour you want from a compliance tool.

## Limitations and ethical considerations

- **Partial coverage:** only 17 excerpts are included, so many questions cannot be answered.
- **Weak retrieval signal:** the top similarity scores are very close together, and there is no minimum score, so the system always passes *something* to the model even when nothing is relevant.
- **Prompt-based safeguards:** refusing and citing rely on instructions to the model. They are not guaranteed, and the citations are not checked automatically.
- **Source accuracy:** the excerpts were entered manually and may not match the latest official consolidated text. This is a learning project, **not legal advice**. Always check the official text on EUR-Lex.
- **Data sharing:** questions and excerpts are sent to Google's Gemini API, so it should not be used with confidential or personal information.

## Next steps

- Add more of the Act (including the penalties provisions) and split the full text into chunks automatically
- Add a similarity threshold so the system can refuse before calling the model
- Build a small test set of questions with expected answers and citations to measure accuracy
- Show the retrieved sources alongside each answer

## Run it

1. Open `EU_AI_Act_RAG_Assistant.ipynb` in Google Colab.
2. Add a Gemini API key to Colab Secrets with the name `GEMINI_API_KEY`.
3. Run the cells in order.

Requires `google-genai` and `numpy`.

## Tech

Python · Google Gemini API (`google-genai`) · NumPy · Google Colab
# eu-ai-act-rag-assistant
RAG prototype that answers questions about the EU AI Act from cited source sections, and says when it doesn't know (Gemini API, Python)
