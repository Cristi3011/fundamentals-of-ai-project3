# PROMPT & PLAN DE EXECUȚIE — IMPLEMENTATION LEAD (PORTOCALIU) — PROIECT 3

> **Instrucțiune pentru LLM-ul din IDE:** Rolul meu este **Implementation Lead** în proiectul *Evidence-Grounded Programme Assistant* (Labs L9–L12). **Technical Lead** a definit deja toate DTO-urile în `src/assistant/domain/dto.py`, interfețele abstracte în `src/assistant/contracts/interfaces.py` și pipeline-ul orchestrator în `src/assistant/core/pipeline.py`. Trebuie să implementez clasele concrete în `src/assistant/modules/` respectând strict aceste contracte, fără a modifica semnăturile metodelor sau DTO-urile.

---

## 1. Modulele Mele de Implementat (Strict Conform Contractelor)

Trebuie să implementez 3 componente cheie în `src/assistant/modules/`:
1. **`IndexBuilder` (`src/assistant/modules/index_builder.py`)** — implementează `IndexBuilderContract`.
2. **`LexicalRetriever` & `EmbeddingRetriever` (`src/assistant/modules/retrievers.py`)** — implementează `RetrieverContract`.
3. **`MinimalPassageGenerator` & `CitedAnswerGenerator` (`src/assistant/modules/generator.py`)** — implementează `AnswerGeneratorContract`.

---

## 2. Cerințe Tehnice Obligatorii pe Fiecare Modul

### A. `IndexBuilder` (`src/assistant/modules/index_builder.py`)
* **Reguli de chunking (din brief-ul proiectului):**
  1. **Păstrează titlul secțiunii cu pasajul:** Fiecare `Passage` trebuie să aibă câmpul `section` populat corect și inclus în contextul textului.
  2. **Nu rupe niciodată o regulă de condițiile ei:** Nu face split arbitrar la nivel de număr fix de caractere în mijlocul unei liste de excepții, condiții sau tabele. Împarte semantic pe secțiuni/paragrafe logice complete.
  3. **Un `passage_id` unic per chunk:** Format determinist, ex. `f"{doc.manifest.doc_id}_sec{sec_idx:02d}_p{p_idx:02d}"`.
  4. **Proveniența călătorește cu textul:** Copiază obligatoriu `doc_id`, `doc_title`, `published_or_retrieved`, `version` din `RawDocument.manifest` în fiecare obiect `Passage`.
* Implementează serializarea și deserializarea în `data/processed/passages_index.jsonl`.

### B. `Retrievers` (`src/assistant/modules/retrievers.py`)
1. **`LexicalRetriever` (Baseline — BM25 sau TF-IDF):**
   * Folosește `rank_bm25` (`BM25Okapi`) sau `sklearn.feature_extraction.text.TfidfVectorizer`.
   * Indexează textul pasajului împreună cu titlul secțiunii și titlul documentului.
   * Returnează `list[RetrievedPassage]` sortate descrescător după `score`, cu `rank` de la `1` la `top_k` și `retriever_name="lexical_bm25"` (sau `"lexical_tfidf"`).
2. **`EmbeddingRetriever` (Comparație — Căutare Semantică):**
   * Folosește un model multilingv (pentru suport **RO + EN**, ex. `paraphrase-multilingual-MiniLM-L12-v2` sau `intfloat/multilingual-e5-small` prin `sentence-transformers`) pentru a rezolva parafrazări (*"dorm"* vs *"halls of residence"*) și întrebări în română pe documente în engleză.
   * Returnează `list[RetrievedPassage]` conform exact aceluiași contract `RetrieverContract`.

### C. `AnswerGenerator` (`src/assistant/modules/generator.py`)
1. **`MinimalPassageGenerator` (Minimum System — Pasaj + Citare):**
   * Returnează cel mai relevant pasaj din `retrieved` împreună cu `passage_id`-ul și metadatele sale, fără halucinații, sau declanșează `abstained=True` dacă lista e goală / scorul e sub prag.
2. **`CitedAnswerGenerator` (Optional / Full Grounded Generator):**
   * Primește contextul sanitizat prin `sanitize_retrieved_context(retrieved)` din `guards.py` (unde documentele sunt delimitate ca date, nu instrucțiuni).
   * Generează un răspuns concis în limba întrebării (RO/EN), citând `[passage_id]` la fiecare afirmație factuală.
   * Dacă pasajele nu conțin răspunsul (sau conțin doar versiuni expirate / contradictorii), setează `abstained=True`, `citations=[]` și completează `abstention_reason`.
   * **REGULĂ CRITICĂ:** La tuning-ul prompt-urilor sau pragurilor de relevanță, folosește **EXCLUSIV** `data/eval/dev_questions.json`. **NU** deschide și nu folosi `data/eval/holdout_questions.json`!

---

## 3. Planul Meu Pas cu Pas în IDE (Labs L9 – L12)

### Pasul 1 — Lab L9: Implementarea `IndexBuilder`
1. Implementează `IndexBuilder` în `src/assistant/modules/index_builder.py` (chunking pe secțiuni/reguli complete, păstrând metadatele).
2. Rulează indexarea pe documentele aprobate din `data/corpus_manifest.json` și salvează `data/processed/passages_index.jsonl`.
3. Verifică cu `pytest tests/test_contracts.py` că toate pasajele respectă DTO-ul `Passage`.

### Pasul 2 — Lab L10: Implementarea `LexicalRetriever` și `EmbeddingRetriever`
1. Implementează `LexicalRetriever` (BM25/TF-IDF) în `src/assistant/modules/retrievers.py`.
2. Implementează `EmbeddingRetriever` (model multilingv RO/EN) în același fișier.
3. Verifică prin CLI-ul proiectului că ambele returnează `list[RetrievedPassage]` valide pentru întrebări în română și engleză.

### Pasul 3 — Lab L11: Implementarea `AnswerGenerator` & Tuning pe Dev
1. Implementează `MinimalPassageGenerator` și `CitedAnswerGenerator` în `src/assistant/modules/generator.py`.
2. Asigură-te că `AssistantResponse` trece întotdeauna de validatorul Pydantic (nicio afirmație fără `Citation` validă, `abstained=True` când lipsesc dovezile).
3. Ajustează chunking-ul sau prompt-ul de generare folosind **doar** `dev_questions.json` și feedback-ul din `Evaluation Sheet`.

### Pasul 4 — Lab L12: Curățenie cod & Pregătire Demo
1. Elimină codul mort, verifică reproducibilitatea indexării și pregătește explicația tehnică (1 minut) pentru Demo-ul de 5 minute (cum am păstrat regulile intacte la chunking și diferența dintre BM25 și Embeddings pe parafrazări).

---

## 4. Prima Mea Acțiune Acum în IDE
Te rog să citești `src/assistant/domain/dto.py` și `src/assistant/contracts/interfaces.py`, apoi să implementezi clasa completă `IndexBuilder` în `src/assistant/modules/index_builder.py` astfel încât să segmenteze documentele fără a rupe regulile de condițiile lor și să atașeze toate metadatele de proveniență.