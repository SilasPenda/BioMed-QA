````markdown
# BioMed QA

Ask a biomedical question in plain language. BiomedQA reads the live Neo4j schema, asks GPT-4o to write a Cypher query, runs that query on a PrimeKG graph, and returns an answer grounded in the rows Neo4j sent back.

PrimeKG is a precision-medicine knowledge graph of diseases, drugs, exposures, and genes or proteins. The lab notebook [`PrimeKG_Neo4j.ipynb`](PrimeKG_Neo4j.ipynb) is where the chain was tried. [`app.py`](app.py) is the same chain behind a Streamlit box. [`templates.py`](templates.py) holds the Cypher prompt and the worked examples.

A connected database in the notebook returned **129,375 nodes**, the published size of [PrimeKG](https://github.com/mims-harvard/PrimeKG). This repo does not load the graph. Neo4j is expected to already contain it.

<!--
Drop a screenshot at docs/images/streamlit-app.png, then uncomment:

![BiomedQA question box and answer](docs/images/streamlit-app.png)
-->

## What you can ask

Questions the prompt is built for:

- Environmental exposures linked to a disease
- Diseases that co-occur, and proteins shared with them
- Drugs indicated for a disease
- Paths that join an exposure, a disease, and a gene or protein

Two runs already in the notebook:

| Question | Cypher the model wrote | Row Neo4j returned |
| --- | --- | --- |
| What are the most used treatments for infertility in women? | `MATCH (dr:drug)-[:indication]->(d:disease) WHERE d.node_name CONTAINS 'infertility' RETURN dr.node_name, d.node_name` | Clomifene → female infertility |
| I did a test and I have hepatitis, what drugs should I take? | `MATCH (d:disease)<-[:indication]-(dr:drug) WHERE d.node_name CONTAINS 'hepatitis' RETURN dr.node_name, d.node_name` | Ritonavir, Lamivudine, Telaprevir, Simeprevir, Grazoprevir, Tenofovir, each tied to a hepatitis disease name |

The second answer is a lookup of `indication` edges. It is not a prescription.

## How a question moves through BiomedQA

```mermaid
flowchart LR
    Q[Question in Streamlit] --> P[Cypher prompt]
    S[Live Neo4j schema] --> P
    E[Five worked examples] --> P
    P --> LLM1[GPT-4o writes Cypher]
    LLM1 --> N[Neo4j runs the query]
    N --> Rows[Rows]
    Rows --> LLM2[GPT-4o writes the answer]
    Q --> LLM2
    LLM2 --> A[Answer on the page]
```

1. **Connect.** On startup, `app.py` reads `url`, `username`, `password`, and `database` from `.env` and opens a LangChain `Neo4jGraph`. `ChatOpenAI` uses `gpt-4o` and `OPENAI_API_KEY`.
2. **Take the question.** Streamlit shows one text input, title `BiomedQA`. Each submit reruns the script. The title string in `app.py` is still the old page title; change it to `BiomedQA` so the app matches this README.
3. **Build the Cypher prompt.** `templates.generate_template` returns a prompt whose slots are `{schema}` and `{question}`. The instructions tell the model to use only relationship types and properties from the schema, to traverse several relationships when the question needs it, and to use `CONTAINS` on `node_name` when a name is given. Five PrimeKG examples sit in the prompt: exposure–disease, disease–disease plus disease–protein, and exposure–protein–disease.
4. **Write Cypher.** `GraphCypherQAChain` fills the schema and the question, then calls GPT-4o. The prompt tells the model to return a Cypher statement only.
5. **Query the graph.** The chain runs the generated Cypher. `allow_dangerous_requests=True` is set, so the database executes what the model wrote. `verbose=True` prints the Cypher and the rows in the terminal.
6. **Answer from the rows.** A second model call reads the question and those rows and writes the sentence Streamlit displays.

`generate_template` receives the schema and the question and still returns a template with `{schema}` and `{question}` in it. The chain fills those slots. The values passed into the function are not interpolated first.

## Repository

```text
BiomedQA/
├── app.py                 # Streamlit UI and the question → answer call
├── templates.py           # Cypher prompt and five PrimeKG examples
├── PrimeKG_Neo4j.ipynb    # Same chain, run cell by cell, with saved outputs
├── requirements.txt       # python-dotenv, langchain, langchain_openai
├── .gitignore             # ignores .env, venv, notebooks checkpoints
└── README.md
```

| File | Role |
| --- | --- |
| `PrimeKG_Neo4j.ipynb` | Proves the connection (`MATCH (n) RETURN COUNT(n)` → 129,375) and saves two full chain traces. |
| `templates.py` | Prompt the Cypher model sees. Edit the examples here when you want different query shapes. |
| `app.py` | Imports that prompt, builds `GraphCypherQAChain`, and prints the answer. The graph client and the model are created at import. |
| `requirements.txt` | Direct packages named today. Streamlit is imported by `app.py` and is not listed yet. |

## Tools

| Piece | Where it is used |
| --- | --- |
| Neo4j | Stores PrimeKG. Queried with Cypher over the Bolt URL in `.env`. |
| LangChain `Neo4jGraph` | Connection, `get_schema`, and query execution. Import path in this repo: `langchain.graphs`. |
| LangChain `GraphCypherQAChain` | Two-step chain: Cypher generation, then an answer from the result rows. |
| `PromptTemplate` | Binds `{schema}` and `{question}` into the custom Cypher prompt. |
| OpenAI GPT-4o via `langchain_openai.ChatOpenAI` | Writes the Cypher and writes the final sentence. |
| `python-dotenv` | Loads `.env` at startup. |
| Streamlit | One-page UI: title, question box, answer. |
| Jupyter | `PrimeKG_Neo4j.ipynb`, the original run of the chain. |

## Graph the prompt knows how to walk

The chain reads whatever labels are actually in Neo4j. The examples in `templates.py` name these:

| Label | Example use |
| --- | --- |
| `disease` | Match `node_name` with `CONTAINS`. |
| `exposure` | Environmental and occupational risk factors. |
| `gene__protein` | Protein sitting between a disease and an exposure. |
| `drug` | Treatments via an `indication` relationship. |

Relationships named in the prompt: `exposure_disease`, `disease_disease`, `disease_protein`, `exposure_protein`, `indication`.

PrimeKG also contains anatomy, pathways, phenotypes, and other edges. Those are available when they appear in the live schema. The five examples pull the model toward the disease, exposure, protein, and drug patterns above.

## Run it

Neo4j is running, and PrimeKG is already loaded in the database you name below.

```bash
git clone https://github.com/SilasPenda/BiomedQA.git
cd BiomedQA

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
pip install streamlit             # imported by app.py, not pinned in requirements.txt yet

streamlit run app.py
```

Create a `.env` in the repo root. `.gitignore` already excludes it.

```bash
url=bolt://localhost:7687
username=neo4j
password=your-password
database=neo4j
OPENAI_API_KEY=your-openai-key
```

`app.py` reads the first four names with `os.getenv`. `load_dotenv()` puts `OPENAI_API_KEY` into the environment, and `ChatOpenAI` reads it from there.

To rerun the lab notebook instead of the app, open `PrimeKG_Neo4j.ipynb` with the same `.env` and run the cells from the top. The connection check is `graph.query("MATCH (n) RETURN COUNT(n)")`.

## Limits worth knowing before you trust an answer

- **The answer can only name what the Cypher returned.** If the model writes a query that misses the right edge, the sentence is confident and incomplete. The notebook trace is the place to check: generated Cypher, then rows, then the sentence.
- **The prompt forbids relationships that are not in the schema, and the examples still dominate.** A question shaped like the examples is more reliable than a question about a PrimeKG edge the examples never show.
- **Generated Cypher is executed.** `allow_dangerous_requests=True` sends the model’s statement to Neo4j as-is. Use a read-only database user if the instance must not be written to.
- **Empty questions still call the model.** `main()` calls `process()` on every Streamlit run, including the first paint, when the box is empty.
- **`requirements.txt` is short.** It pins no versions. `streamlit` is not in the file. The notebook imports `langchain.graphs.Neo4jGraph`, the older package path.
- **Node names are matched with `CONTAINS`.** `diabetes` also matches longer disease names that contain that string. Partial words will over-match.
- **A clinical-sounding question is still a graph lookup.** Drug rows are `indication` edges from PrimeKG, not a recommendation for a person.
````
