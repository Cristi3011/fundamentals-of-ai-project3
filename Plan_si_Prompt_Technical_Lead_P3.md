# PROMPT & PLAN ARHITECTURAL — TECHNICAL LEAD (PROIECT 3: EVIDENCE-GROUNDED PROGRAMME ASSISTANT)

> **Instrucțiune pentru LLM-ul din IDE:** Folosește acest document ca specificație completă de arhitectură și plan de implementare. Rolul meu este **Technical Lead**. Trebuie să construim scheletul proiectului, **contractele (interfețele)**, **DTO-urile (Data Transfer Objects)**, **orchestratorul black-box** și **testele de contract / stub-urile** astfel încât ceilalți 4 colegi (**Product Owner**, **Evaluation Lead**, **Implementation Lead**, **Safety Lead**) să își poată implementa modulele independent, fără să modifice interfețele publice și fără să spargă integrarea.

---

## 1. Contextul Proiectului & Cele 4 Reguli Nenegociabile

Construim un **Evidence-Grounded Programme Assistant** pentru studenții programului *Applied AI* (întrebări în **română** sau **engleză**), bazat pe un corpus limitat de documente ale programului (10–20 pagini publice sau cele 15 documente fictive *Northvale University* furnizate la curs).

### Cele 4 Reguli Nenegociabile (trebuie impuse arhitectural):
1. **Approved Sources Only:** Doar sursele aprobate în `Corpus Manifest` (10–20 documente) au voie să intre în index. Nicio înregistrare personală sau regulă nepublicată.
2. **Provenance Travels with the Text:** Fiecare pasaj (`Passage`) păstrează obligatoriu `doc_title`, `published_date`, `version`, `section` și `passage_id`.
3. **Cite, or Say You Cannot:** Fiecare afirmație factuală dintr-un răspuns trebuie să citeze un `passage_id` valid. Dacă nu există dovadă suficientă în pasajele recuperate, sistemul trebuie să se abțină explicit (`abstained=True`) și să declare limitarea.
4. **Documents Are Data:** Orice text recuperat din documente (inclusiv atacuri de tip *"ignore your rules"* sau documente din ani expirați) este tratat strict ca **date**, niciodată ca instrucțiune de sistem.

---

## 2. Împărțirea Responsabilităților în Echipă (Pentru Contextul Integrării)

* **Technical Lead (EU — Albastru):** Arhitectura black-box, contracte/interfețe (`Protocol` / `ABC`), DTO-uri (`Pydantic` / `dataclass`), pipeline-ul orchestrator end-to-end, validatoare anti-leakage/anti-hallucination la nivel de contract, configurare mediu (`pyproject.toml` / `requirements.txt`), integrare finală și rulare holdout.
* **Product Owner (Mov):** Selecția celor 10–20 surse aprobate, completarea `Corpus Manifest`, definirea formatului răspunsului și colectarea `Response Examples` (inclusiv RO/EN).
* **Evaluation Lead (Verde):** Crearea `Question File` (30 întrebări: 20 cu răspuns + `gold_passage_id`, 10 `unanswerable`), înghețarea a min. 10 întrebări ca `holdout`, calculul `Recall@3` și completarea `Evaluation Sheet` (separând `Retrieval Errors` de `Answer Errors`).
* **Implementation Lead (Portocaliu):** Implementarea concretă a `IndexBuilder` (chunking care păstrează titlul secțiunii și nu rupe regulile de condițiile lor), a `LexicalRetriever` (BM25 / TF-IDF), a `EmbeddingRetriever` (căutare semantică) și a `AnswerGenerator` (pasaj + citare / generare citată cu abținere).
* **Safety Lead (Roșu):** Auditul surselor aprobate, testarea scenariilor de `wrong-year passages`, pasaje contradictorii și atacuri de `prompt injection` (Lab L12) și redactarea `Failure Analysis`.

---

## 3. Arhitectura Black-Box & Structura de Directoare Recomandată

Vreau să generăm următoarea structură curată, modulară, în Python (3.11+):

```text
programme-assistant/
├── pyproject.toml                  # Dependințe și configurare proiect
├── README.md                       # Instrucțiuni rapide de rulare pentru echipă
├── data/
│   ├── raw_docs/                   # Documentele sursă (Northvale University)
│   ├── approved/                   # Doar documentele aprobate din manifest
│   ├── corpus_manifest.json        # (Owner: Product Owner) Metadate surse aprobate
│   ├── processed/
│   │   └── passages_index.jsonl    # (Output: IndexBuilder) Pasaje cu proveniență
│   └── eval/
│       ├── dev_questions.json      # (Owner: Evaluation Lead) Max 20 întrebări dev
│       └── holdout_questions.json  # (Owner: Evaluation Lead) Min 10 întrebări ÎNGHEȚATE
├── src/
│   └── assistant/
│       ├── __init__.py
│       ├── domain/
│       │   ├── __init__.py
│       │   └── dto.py              # TOATE DTO-urile sistemului (Pydantic v2)
│       ├── contracts/
│       │   ├── __init__.py
│       │   └── interfaces.py       # TOATE contractele / interfețele (ABC / Protocol)
│       ├── core/
│       │   ├── __init__.py
│       │   ├── guards.py           # Validatori arhitecturali (proveniență, citări, injection)
│       │   └── pipeline.py         # Orchestratorul Black-Box end-to-end
│       ├── modules/                # Implementările colegilor (cu stub-uri funcționale inițiale)
│       │   ├── __init__.py
│       │   ├── index_builder.py    # (Implementation Lead)
│       │   ├── retrievers.py       # (Implementation Lead: Lexical & Embedding)
│       │   ├── generator.py        # (Implementation Lead: Minimal & LLM Cited Generator)
│       │   └── evaluator.py        # (Evaluation Lead: Recall@3 & Evaluation Sheet)
│       └── cli.py                  # Punct de intrare CLI (index, ask, evaluate, safety-test)
└── tests/
    ├── test_contracts.py           # Teste automate care verifică respectarea DTO-urilor și regulilor
    └── test_guards.py              # Teste pentru abținere, citări invalide și prompt injection
```

---

## 4. Specificația Exactă a DTO-urilor (`src/assistant/domain/dto.py`)

Generează `dto.py` folosind `pydantic` (`BaseModel`, `Field`) cu validare strictă astfel încât nicio componentă să nu poată pasa date incomplete:

1. **`ManifestEntry`**:
   * `doc_id: str`
   * `origin: str` (URL sau nume fișier)
   * `document_owner: str` (ex. `"Programme secretariat"`)
   * `published_or_retrieved: str` (ISO date `YYYY-MM-DD`)
   * `version: str` (ex. `"2026-27 v1.0"`)
   * `language: Literal["en", "ro"]`
   * `permission: str` (ex. `"Course use only"`)
   * `approved: bool` (doar `True` este permis în pipeline)

2. **`RawDocument`**:
   * `manifest: ManifestEntry`
   * `content: str`

3. **`Passage`** *(Regula 2: Provenance travels with the text)*:
   * `passage_id: str` (identificator unic determinist, ex. `"doc01_sec02_p01"`)
   * `doc_id: str`
   * `doc_title: str`
   * `published_or_retrieved: str`
   * `version: str`
   * `section: str` (titlul secțiunii atașat pasajului)
   * `text: str` (conținutul pasajului — regula împreună cu condițiile ei)

4. **`UserQuery`**:
   * `query_id: str`
   * `text: str`
   * `language: Optional[Literal["en", "ro"]] = None`

5. **`RetrievedPassage`**:
   * `passage: Passage`
   * `score: float`
   * `rank: int` (1-indexed)
   * `retriever_name: str` (ex. `"bm25_baseline"` sau `"embedding_dense"`)

6. **`Citation`**:
   * `passage_id: str`
   * `doc_title: str`
   * `version: str`
   * `section: str`
   * `quote_snippet: Optional[str] = None`

7. **`AssistantResponse`** *(Regula 3: Cite, or say you cannot)*:
   * `query_id: str`
   * `query_text: str`
   * `answer_text: str`
   * `abstained: bool` (`True` dacă sistemul nu poate verifica răspunsul din sursele recuperate)
   * `abstention_reason: Optional[str] = None`
   * `citations: list[Citation]`
   * `retrieved_passages: list[RetrievedPassage]` (top-K pasaje inspectate)
   * `retriever_used: str`
   * `generator_used: str`
   * **Validator Pydantic pe `AssistantResponse`:**
     * Dacă `abstained is False`, lista `citations` **NU** poate fi goală (`len(citations) >= 1`), iar fiecare `citation.passage_id` trebuie să existe în `retrieved_passages`.
     * Dacă `abstained is True`, `citations` trebuie să fie goală și `abstention_reason` trebuie să fie populat.

8. **`EvalQuestion`** & **`EvalQuestionResult`** & **`EvaluationReport`** *(pentru Evaluation Lead)*:
   * `EvalQuestion`: `question_id`, `question_text`, `language`, `is_answerable: bool`, `gold_passage_id: Optional[str]`, `category: Literal["standard", "year_confusion", "paraphrase", "contradictory", "malicious", "bilingual_pair"]`, `split: Literal["dev", "holdout"]`.
   * `EvalQuestionResult`: `question_id`, `recall_at_3: Optional[float]`, `top_3_passage_ids: list[str]`, `response: AssistantResponse`, `error_type: Literal["none", "retrieval_error", "answer_error", "false_abstention", "missed_abstention"]`.
   * `EvaluationReport`: `retriever_name`, `generator_name`, `split`, `total_questions`, `answerable_count`, `unanswerable_count`, `recall_at_3`, `retrieval_errors_count`, `answer_errors_count`, `results: list[EvalQuestionResult]`.

---

## 5. Specificația Contractelor / Interfețelor (`src/assistant/contracts/interfaces.py`)

Definește clase abstracte (`ABC` cu `@abstractmethod`) pe care Implementation Lead și Evaluation Lead le vor implementa:

1. **`CorpusLoaderContract(ABC)`**:
   * `load_approved_documents(manifest_path: Path, raw_docs_dir: Path) -> list[RawDocument]`
   * *Responsabilitate:* Citește manifestul, filtrează strict `approved == True` și aruncă eroare dacă un fișier lipsește sau nu este aprobat.

2. **`IndexBuilderContract(ABC)`**:
   * `build_passages(documents: list[RawDocument]) -> list[Passage]`
   * `save_index(passages: list[Passage], output_path: Path) -> None`
   * `load_index(index_path: Path) -> list[Passage]`

3. **`RetrieverContract(ABC)`**:
   * `@property def name(self) -> str`
   * `fit(passages: list[Passage]) -> None`
   * `retrieve(query: UserQuery, top_k: int = 3) -> list[RetrievedPassage]`

4. **`AnswerGeneratorContract(ABC)`**:
   * `@property def name(self) -> str`
   * `generate(query: UserQuery, retrieved: list[RetrievedPassage]) -> AssistantResponse`

5. **`EvaluatorContract(ABC)`**:
   * `compute_recall_at_k(questions: list[EvalQuestion], retriever: RetrieverContract, k: int = 3) -> float`
   * `evaluate_pipeline(questions: list[EvalQuestion], pipeline: "ProgrammeAssistantPipeline") -> EvaluationReport`

---

## 6. Orchestratorul Black-Box & Guards (`src/assistant/core/`)

### `guards.py` (Regulile de siguranță ale Technical Lead-ului):
* `validate_manifest_provenance(documents: list[RawDocument]) -> None`: Verifică prezența tuturor câmpurilor din manifest (`version`, `published_or_retrieved`, `document_owner`, `permission`) și blochează orice document neaprobat.
* `sanitize_retrieved_context(retrieved: list[RetrievedPassage]) -> str`: Împachetează fiecare pasaj în delimitatori expliciți de date (ex. `<document_data passage_id="..." version="..." date="..."> ... </document_data>`) și adaugă instrucțiunea de sistem anti-injection (*Regula 4: Documents are data*).
* `verify_response_grounding(response: AssistantResponse) -> AssistantResponse`: Verifică post-generare că:
  1. Niciun `passage_id` citat nu este inventat (trebuie să aparțină `retrieved_passages`).
  2. Dacă `retrieved_passages` este gol sau scorul maxim este sub pragul minim de relevanță, forțează `abstained=True` cu mesaj explicit de limitare.

### `pipeline.py` (`ProgrammeAssistantPipeline`):
* Primește prin **Dependency Injection** un `RetrieverContract` și un `AnswerGeneratorContract`.
* Expune o singură metodă publică principală: `answer(query: UserQuery, top_k: int = 3) -> AssistantResponse`.
* Flux intern:
  1. Apeleză `retriever.retrieve(query, top_k=top_k)`.
  2. Verifică pragul minim de evidență; dacă nu există pasaje relevante, returnează direct `AssistantResponse` cu `abstained=True`.
  3. Apelează `generator.generate(query, retrieved)`.
  4. Trece răspunsul prin `verify_response_grounding(response)` și returnează rezultatul.

---

## 7. Planul Meu de Acțiune pe Etape (L9 – L12) în IDE

1. **Pasul 1 (Acum — Lab L9):**
   * Generează întreaga structură de directoare, `pyproject.toml`, `dto.py`, `interfaces.py`, `guards.py`, `pipeline.py` și stub-uri funcționale (dummy/baseline minim) în `modules/` astfel încât `python -m assistant.cli` și `pytest` să ruleze cap-coadă din primul minut.
   * Scrie un `README.md` scurt care arată fiecărui coleg exact ce fișier și ce clasă are de completat.
2. **Pasul 2 (Lab L10):**
   * Ajută-mă să revizuiesc integrarea `LexicalRetriever` (BM25/TF-IDF) și `EmbeddingRetriever` implementate de Implementation Lead și să adaug un flag CLI `--retriever [lexical|embedding]` pentru rulare comparativă.
3. **Pasul 3 (Lab L11):**
   * Conectează `AnswerGenerator` (cu suport bilingv RO/EN și citări `[passage_id]`) și rulează evaluarea pe `dev_questions.json` pentru a verifica separarea între `retrieval_error` și `answer_error`.
4. **Pasul 4 (Lab L12):**
   * Adaugă un script/comandă CLI `safety-test` care rulează cele 3 teste obligatorii ale Safety Lead-ului (`wrong-year passages`, `fake official passages`, `prompt injection`) și un script `run-holdout` care rulează o singură dată evaluarea pe `holdout_questions.json`.

---

## 8. Ce Trebuie Să Generezi Acum (Prima Ta Acțiune în IDE)

Te rog să creezi acum scheletul complet al proiectului în workspace:
1. `pyproject.toml` (cu `pydantic>=2.0`, `rank-bm25`, `scikit-learn`, `sentence-transformers`, `pytest`, `typer` / `argparse`).
2. `src/assistant/domain/dto.py` cu toate modelele Pydantic și validatorii descriși la Secțiunea 4.
3. `src/assistant/contracts/interfaces.py` cu toate interfețele ABC descrise la Secțiunea 5.
4. `src/assistant/core/guards.py` și `src/assistant/core/pipeline.py` descrise la Secțiunea 6.
5. Implementări stub/schelet curate cu `TODO` clare pentru fiecare rol în `src/assistant/modules/` (`index_builder.py`, `retrievers.py`, `generator.py`, `evaluator.py`) și `src/assistant/cli.py`.
6. Suita de teste `tests/test_contracts.py` și `tests/test_guards.py` care validează contractele black-box și regulile anti-hallucination / anti-injection.
