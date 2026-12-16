# Workflow End-to-End — Proiect 3 (*Evidence-Grounded Programme Assistant*)

## Legenda Rolurilor
* **Technical Lead (Albastru)** — Arhitectură, contracte/DTO-uri, integrare, rulare finală.
* **Product Owner (Mov)** — Surse aprobate (`Corpus Manifest`), reguli de răspuns, `Response Examples`.
* **Implementation Lead (Portocaliu)** — Chunking (`IndexBuilder`), `LexicalRetriever`, `EmbeddingRetriever`, `AnswerGenerator`.
* **Evaluation Lead (Verde)** — Setul de 30 întrebări, înghețare `holdout`, `Evaluator`, `Evaluation Sheet`.
* **Safety Lead (Roșu)** — Audit surse/proveniență, teste de atac (`injection`, ani greșiți), `Failure Analysis`.

---

## Pașii de Execuție (De la Creare Repo la Produs Final)

### 1. Inițializarea Arhitecturii — **Technical Lead (Albastru)**
* Creează repository-ul și rulează promptul său în IDE pentru a genera structura de foldere, `dto.py`, `interfaces.py`, `guards.py`, `pipeline.py` și stub-urile funcționale.
* Face `git push` pe `main` $\rightarrow$ ceilalți 4 colegi fac `git pull`.

### 2. Curatoriarea Surselor — **Product Owner (Mov)**
* Selectează cele 10–20 documente aprobate și generează `data/corpus_manifest.json` cu metadatele obligatorii (`origin`, `owner`, `date`, `version`, `language`, `permission`).
* Face `git push`.

### 3. Indexarea Pasajelor — **Implementation Lead (Portocaliu)**
* Implementează `IndexBuilder` (chunking pe secțiuni/reguli complete, păstrând metadatele pe fiecare pasaj) și generează `data/processed/passages_index.jsonl`.
* Face `git push`.

### 4. Auditul Datelor & Crearea Întrebărilor *(în paralel)*
* **Safety Lead (Roșu):** Auditează `corpus_manifest.json` și `passages_index.jsonl` (doar surse aprobate, proveniență intactă).
* **Evaluation Lead (Verde):** Redactează cele 30 de întrebări (`20 answerable` + `10 unanswerable`, cu capcane de an, parafrazări și contradicții) **înainte** de orice modelare și îngheață min. 10 în `data/eval/holdout_questions.json`.

### 5. Implementarea Retrieval-ului & Generării — **Implementation Lead (Portocaliu)**
* Implementează `LexicalRetriever` (BM25/TF-IDF) și `EmbeddingRetriever`.
* Implementează `AnswerGenerator` (răspuns cu citări `[passage_id]` sau abținere explicită), făcând tuning **exclusiv** pe `dev_questions.json`.

### 6. Evaluarea pe Dev & Exemplele de Răspuns *(în paralel)*
* **Evaluation Lead (Verde):** Rulează evaluarea pe `dev_questions.json` și completează `Evaluation Sheet` (`Recall@3` + cele 3 review-uri), separând `Retrieval Errors` de `Answer Errors`.
* **Product Owner (Mov):** Rulează sistemul pe cazuri reprezentative (RO/EN, cu citare și cu abținere) și completează `Response Examples`.

### 7. Atacurile de Securitate & Analiza Erorilor — **Safety Lead (Roșu)**
* Rulează testele adversariale (`wrong-year passages`, surse false, `prompt injection` cu *„ignore your rules”*) și redactează `Failure Analysis`.

### 8. Înghețarea, Rularea Unică pe Holdout & Predarea — **Technical Lead + Toată Echipa**
* **Technical Lead (Albastru):** Îngheață configurația, face code review final și rulează **o singură dată** pipeline-ul pe `holdout_questions.json`.
* **Evaluation Lead (Verde):** Trece rezultatele finale de pe holdout în `Evaluation Sheet`.
* **Toată Echipa:** Asamblează cele 7 livrabile finale și susține Demo-ul de 5 minute.