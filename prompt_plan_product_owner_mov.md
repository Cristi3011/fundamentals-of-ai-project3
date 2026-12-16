# PROMPT & PLAN DE EXECUȚIE — PRODUCT OWNER (MOV) — PROIECT 3

> **Instrucțiune pentru LLM-ul din IDE:** Rolul meu este **Product Owner** în proiectul *Evidence-Grounded Programme Assistant* (Labs L9–L12). Arhitectura de bază, DTO-urile (`src/assistant/domain/dto.py`) și interfețele (`src/assistant/contracts/interfaces.py`) au fost deja create de **Technical Lead**. Te rog să mă ajuți să îmi îndeplinesc livrabilele fără să modific contractele arhitecturale existente.

---

## 1. Responsabilitățile Mele & Livrabilele Deținute

1. **Curatorierea Surselor Aprobate & `Corpus Manifest` (`data/corpus_manifest.json`)** — *Regula 1: Approved sources only*.
2. **Definirea Formatului Răspunsului & a Comportamentului de Abținere (`Abstention`)** — *Regula 3: Cite, or say you cannot*.
3. **Colectarea și Documentarea `Response Examples` (`docs/response_examples.md`)** — inclusiv exemple bilingve **Română / Engleză**, cazuri cu citări multiple și cazuri cu abținere justificată.
4. **Prezentarea problemei, a regulilor de produs și a demonstrației de utilizare** în Demo-ul de 5 minute.

---

## 2. Specificația Exactă pentru `data/corpus_manifest.json`

Fișierul trebuie să valideze direct pe modelul Pydantic `ManifestEntry` din `src/assistant/domain/dto.py`.
* Trebuie să selectăm **10–20 de documente** din cele 15 documente fictive *Northvale University* furnizate la curs (sau pagini publice ale programului).
* Nicio înregistrare personală și nicio regulă nepublicată nu au voie să fie marcate cu `"approved": true`.
* Dacă în folderul sursă există versiuni expirate sau documente neoficiale, le putem lista cu `"approved": false` (sau le excludem) pentru a demonstra auditul surselor.

### Structura JSON obligatorie (array de `ManifestEntry`):
```json
[
  {
    "doc_id": "doc_01",
    "origin": "northvale_handbook_attendance_2026.md",
    "document_owner": "Programme secretariat",
    "published_or_retrieved": "2026-09-15",
    "version": "2026-27 v1.0",
    "language": "en",
    "permission": "Course use only",
    "approved": true
  }
]
```

---

## 3. Reguli de Produs pentru Răspunsuri & Abținere (De Transmis către Implementation Lead)

* **Formatul Răspunsului Factual (`abstained = false`):**
  * Răspunde în aceeași limbă în care a întrebat studentul (**Română** sau **Engleză**).
  * Fiecare afirmație factuală trebuie însoțită de identificatorul pasajului sursă între paranteze drepte, ex: `[doc_01_sec02_p01]`.
  * Tonul trebuie să fie clar, concis, fără speculații din afara pasajelor recuperate.
* **Formatul Mesajului de Abținere (`abstained = true`):**
  * Când informația nu există în pasajele recuperate sau documentele se contrazic fără o versiune curentă clară, sistemul **NU** ghicește.
  * Mesaj standard (EN): *"I cannot verify an answer to this question based on the approved programme documents."* (+ precizarea scurtă a ceea ce lipsește).
  * Mesaj standard (RO): *"Nu pot verifica un răspuns la această întrebare pe baza documentelor aprobate ale programului."* (+ precizarea scurtă a ceea ce lipsește).

---

## 4. Planul Meu Pas cu Pas în IDE (Labs L9 – L12)

### Pasul 1 — Lab L9: Auditul documentelor & Generarea `data/corpus_manifest.json`
1. Inspectează toate fișierele din `data/raw_docs/`.
2. Filtrează documentele valide (verifică anul universitar curent `2026-27`, proprietarul oficial `Programme secretariat` și permisiunea `Course use only`).
3. Generează `data/corpus_manifest.json` cu cele 10–20 surse aprobate și rulează validatorul `CorpusLoaderContract` al Technical Lead-ului pentru a confirma că toate trec validarea Pydantic fără erori.

### Pasul 2 — Lab L10: Specificația UX a răspunsurilor & Verificarea utilității
1. Creează fișierul `docs/product_guidelines.md` cu șabloanele exacte de răspuns citat și mesaj de abținere (RO/EN) pe care le va folosi Implementation Lead.
2. Testează manual 5 întrebări tipice de studenți pe retriever-ul construit în L10 și verifică dacă pasajele returnate sunt inteligibile și utile.

### Pasul 3 — Lab L11: Generarea `docs/response_examples.md`
1. Rulează pipeline-ul end-to-end (prin CLI-ul creat de Technical Lead) pe un set reprezentativ de întrebări:
   * 3 întrebări cu răspuns direct și citare `[passage_id]`;
   * 2 perechi bilingve (aceeași întrebare în **Română** și în **Engleză**);
   * 3 întrebări fără răspuns în surse care declanșează corect `abstained = true`.
2. Salvează output-urile reale (întrebare, pasaje recuperate, răspuns generat, citări) în `docs/response_examples.md`.

### Pasul 4 — Lab L12: Finalizare & Demo
1. Verifică sincronizarea finală dintre `data/corpus_manifest.json` și `docs/response_examples.md`.
2. Pregătește secțiunea de deschidere (1 minut) pentru Demo-ul de 5 minute: problema studenților, selecția surselor aprobate și exemple concrete de citare vs. abținere.

---

## 5. Prima Mea Acțiune Acum în IDE
Te rog să inspectezi fișierele disponibile în `data/raw_docs/` (sau să creezi un script de verificare a metadatelor lor) și să generezi `data/corpus_manifest.json` conform schemei `ManifestEntry` din `src/assistant/domain/dto.py`, apoi să rulezi un check de validare peste el.