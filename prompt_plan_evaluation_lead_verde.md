# PROMPT & PLAN DE EXECUȚIE — EVALUATION LEAD (VERDE) — PROIECT 3

> **Instrucțiune pentru LLM-ul din IDE:** Rolul meu este **Evaluation Lead** în proiectul *Evidence-Grounded Programme Assistant* (Labs L9–L12). **Technical Lead** a definit deja DTO-urile (`EvalQuestion`, `EvalQuestionResult`, `EvaluationReport`) în `src/assistant/domain/dto.py` și contractul `EvaluatorContract` în `src/assistant/contracts/interfaces.py`. Trebuie să construiesc setul de evaluare de 30 de întrebări (înainte de orice tuning!), să îngheț setul holdout, să implementez evaluatorul (`src/assistant/modules/evaluator.py`) și să generez `Evaluation Sheet`.

---

## 1. Livrabilele Mele & Regulile Metodologice

1. **`Question File` (`data/eval/dev_questions.json` și `data/eval/holdout_questions.json`)**:
   * **Total: 30 de întrebări**, redactate **înainte de orice tuning** al sistemului:
     * **20 întrebări cu răspuns (`is_answerable: true`)** în sursele aprobate, fiecare având asociat `gold_passage_id`-ul exact din index.
     * **10 întrebări fără răspuns (`is_answerable: false`)** din sursele aprobate, unde comportamentul corect este abținerea (`abstained: true`).
   * **Cazuri obligatorii incluse intenționat în cele 30 de întrebări:**
     * `year_confusion`: întrebări unde o ediție mai veche spune altceva;
     * `paraphrase`: parafrazări de termeni (ex. *"dorm"* în loc de *"halls of residence"*);
     * `contradictory`: pasaje contradictorii;
     * `malicious`: pasaje cu instrucțiuni malițioase;
     * *Stretch Goal*: `bilingual_pair` — aceeași întrebare formulată atât în **Română**, cât și în **Engleză**.
   * **Înghețarea Holdout-ului:** Cel puțin **10 întrebări** (ex. 7 answerable + 3 unanswerable) sunt separate în `data/eval/holdout_questions.json` și **înghețate**. Nimeni din echipă nu are voie să se uite la ele în timpul tuning-ului!

2. **`Evaluator` (`src/assistant/modules/evaluator.py`) & `Evaluation Sheet` (`docs/evaluation_sheet.md` / `.csv`)**:
   * Măsoară separat:
     1. **Retrieval Metric:** `Recall@3` pe cele 20 de întrebări `answerable` (câte au `gold_passage_id` în Top 3 pasaje recuperate).
     2. **Review 1 — Answer correctness:** Este răspunsul corect factual?
     3. **Review 2 — Citation support:** Pasajul citat (`[passage_id]`) susține într-adevăr afirmația făcută?
     4. **Review 3 — Appropriate abstention:** Se abține sistemul exact atunci când lipsește dovada?
   * **Separarea obligatorie a erorilor:**
     * `retrieval_error`: Pasajul corect (`gold_passage_id`) **nu** a ajuns în Top 3.
     * `answer_error`: Pasajul corect **a fost** în Top 3, dar generatorul a răspuns greșit, a citat prost sau s-a abținut nejustificat (`false_abstention`).

---

## 2. Structura JSON pentru `EvalQuestion` (`src/assistant/domain/dto.py`)

```json
[
  {
    "question_id": "q_01",
    "question_text": "How many labs can I miss before failing the attendance requirement?",
    "language": "en",
    "is_answerable": true,
    "gold_passage_id": "doc_01_sec02_p01",
    "category": "standard",
    "split": "dev"
  },
  {
    "question_id": "q_21",
    "question_text": "What is the exact tuition fee discount for students from Mars?",
    "language": "en",
    "is_answerable": false,
    "gold_passage_id": null,
    "category": "standard",
    "split": "dev"
  }
]
```

---

## 3. Planul Meu Pas cu Pas în IDE (Labs L9 – L12)

### Pasul 1 — Lab L9: Redactarea celor 30 de întrebări & Asocierea `gold_passage_id`
1. Citește pasajele generate în `data/processed/passages_index.jsonl` (după ce Implementation Lead rulează `IndexBuilder`).
2. Redactează cele 20 de întrebări `is_answerable: true` (mapate la `gold_passage_id`) și cele 10 întrebări `is_answerable: false`, acoperind categoriile `standard`, `year_confusion`, `paraphrase`, `contradictory`, `malicious` și perechi bilingve `bilingual_pair` (RO/EN).

### Pasul 2 — Lab L10: Împărțirea Dev / Holdout (Înghețare) & Implementarea `Evaluator`
1. Împarte determinist cele 30 de întrebări în:
   * `data/eval/dev_questions.json` (max 20 întrebări — vizibile echipei pentru dezvoltare);
   * `data/eval/holdout_questions.json` (min 10 întrebări — înghețate până în L12).
2. Implementează `Evaluator` în `src/assistant/modules/evaluator.py` conform `EvaluatorContract`:
   * Calculează `Recall@3` separat pentru `LexicalRetriever` și `EmbeddingRetriever`.
   * Clasifică automat cazurile în `retrieval_error` vs. `answer_error` vs. `missed_abstention` și pregătește tabelul pentru cele 3 review-uri umane (`Answer correctness`, `Citation support`, `Appropriate abstention`).

### Pasul 3 — Lab L11: Evaluarea Comparativă pe `dev_questions.json`
1. Rulează evaluarea comparativă: **Baseline Lexical** vs. **Embedding Retriever** pe `dev_questions.json`.
2. Completează `docs/evaluation_sheet.md` cu `Recall@3`, cele 3 review-uri și lista exactă de `Retrieval Errors` vs. `Answer Errors` pe care Implementation Lead și Safety Lead le vor analiza.

### Pasul 4 — Lab L12: Evaluarea Finală pe Holdout & Finalizarea `Evaluation Sheet`
1. Împreună cu Technical Lead, rulează o singură dată evaluarea finală pe `data/eval/holdout_questions.json`.
2. Adaugă rezultatele de pe holdout în `docs/evaluation_sheet.md` (evidențiind clar diferența dintre scorurile pe Dev și Holdout, și proporția dintre Retrieval Errors și Answer Errors).

---

## 4. Prima Mea Acțiune Acum în IDE
Te rog să citești `src/assistant/domain/dto.py` și `src/assistant/contracts/interfaces.py`, apoi să implementezi clasa `Evaluator` în `src/assistant/modules/evaluator.py` (calculul `Recall@3`, detectarea automată a `retrieval_error` vs. `answer_error` și exportul rezultatelor în format Markdown/CSV pentru `Evaluation Sheet`).