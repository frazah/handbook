# Handbook

Manuale personale per programmare, risolvere esercizi e preparare un colloquio. Per cercare una funzione o una parola in tutto il progetto, in VS Code usa `Ctrl+Shift+F` su Windows e Linux o `Cmd+Shift+F` su macOS.

## Da dove partire

| Obiettivo | Percorso | Prova a rispondere prima di leggere la soluzione |
|---|---|---|
| Capire una struttura dati | [Pila, coda e heap in Python](Languages/Python.md#pila-coda-deque-e-heap) → [BFS e DFS](Fundamentals/Strutture%20dati%20e%20Big-O.md#bfs-e-dfs-sullo-stesso-grafo) → [NeetCode](NeetCode.ipynb) | In *Same Tree* e *Maximum Depth* compare `deque`. Quale operazione cambia l'ordine di visita? |
| Scegliere un algoritmo | [Segnale e pattern](Fundamentals/Algoritmi%20e%20pattern.md#sintassi-al-volo-segnale--pattern) → [Big-O](Fundamentals/Strutture%20dati%20e%20Big-O.md#dai-vincoli-alla-complessità-attesa) | Quando due cicli annidati possono costare in tutto `O(n)`? |
| Costruire un'app web | [HTTP](Fundamentals/Web%20e%20HTTP.md#anatomia-di-uno-scambio) → [FastAPI](Web/FastAPI.md#endpoint-e-dipendenze) → [Dashboard React](Recipes/React%20%2B%20FastAPI.md) | Chi calcola il totale di due tazze e dove lo verifichi? |
| Analizzare vendite | [SQL](Fundamentals/SQL.md#schema-di-riferimento) → [pandas](Data%20%26%20AI/Data%20Science.md#pulizia-e-aggregazione-con-pandas) → [Report vendite](Recipes/pandas%20%2B%20SQL.md) | Quali righe vanno escluse prima di sommare gli ordini pagati? |
| Capire un agente | [Ciclo dell'agente](Data%20%26%20AI/AI%20Agents.md#il-ciclo-dellagente) → [Valutazione](Data%20%26%20AI/AI%20Agents.md#valutazione) | Se una risposta è sbagliata, come distingui un dato mancante da un errore del modello? |

## Indice

| Fundamentals | Languages | Web | Data & AI |
|---|---|---|---|
| [Strutture dati e Big-O](Fundamentals/Strutture%20dati%20e%20Big-O.md) | [Python](Languages/Python.md) | [JavaScript](Web/JavaScript.md) | [Data Science](Data%20%26%20AI/Data%20Science.md) |
| [Algoritmi e pattern](Fundamentals/Algoritmi%20e%20pattern.md) | [Elixir](Languages/Elixir.md) | [TypeScript](Web/TypeScript.md) | [AI Agents](Data%20%26%20AI/AI%20Agents.md) |
| [SQL](Fundamentals/SQL.md) |  | [React + TypeScript](Web/React.md) | [Bioinformatica](Data%20%26%20AI/Bioinformatics.md) |
| [Web e HTTP](Fundamentals/Web%20e%20HTTP.md) |  | [Vue 3 + TypeScript](Web/Vue.md) |  |
|  |  | [FastAPI](Web/FastAPI.md) |  |

[**NeetCode · Le mie soluzioni**](NeetCode.ipynb) raccoglie gli esercizi svolti per categoria, con codice Python, esempi e analisi della complessità.

**Recipes** (progetti completi): [Dashboard ordini — React + FastAPI](Recipes/React%20%2B%20FastAPI.md) · [Report vendite — pandas + SQL](Recipes/pandas%20%2B%20SQL.md)

## Come usare le schede

- **Durante un esercizio**, identifica input, risultato atteso e vincoli. Consulta *Sintassi al volo* e prova il caso più piccolo che può smentire la tua idea.
- **Per un colloquio**, copri la risposta a una domanda, spiega il meccanismo e fai un esempio. Cambia un vincolo e valuta se sceglieresti ancora la stessa soluzione.
- **Per un progetto**, segui i file delle *Recipes* nell'ordine indicato. Prova a ricavare il risultato atteso dai dati di esempio prima di lanciare i test.

## Criteri per aggiungere contenuti

1. Apri con il problema e definisci i termini nuovi quando compaiono. Usa una tabella per confrontare opzioni e un esempio commentato per mostrare cosa succede.
2. Mantieni la spiegazione principale in una sola scheda. Altrove collega la sezione o mostra un caso diverso. Preferisci frammenti brevi, con dati, import e una verifica del risultato.
3. Scrivi in italiano, con identificatori inglesi. Distingui sempre una correzione necessaria da una variante facoltativa. Segnala i casi limite accanto al codice.
4. Usa la libreria standard quando basta. Indica versioni, dipendenze e limiti degli esempi quando cambiano il risultato. Per estendere la scheda, preferisci riferimenti alla documentazione ufficiale.

### Struttura di una scheda

Apri con scopo e prerequisiti. In *Modello mentale* spiega come funziona il meccanismo e in *Sintassi al volo* raccogli le operazioni frequenti. Ordina gli esempi per difficoltà e chiudi con le *Domande da colloquio* e i riferimenti in *Approfondisci*.

- Punta a 250–500 righe per scheda. Dedica ogni blocco a un solo concetto, idealmente in 15 righe e al massimo in 25.
- Se serve il blocco precedente, indica *continua* nella prima riga. Per un esempio che richiede servizi o file aggiuntivi, scrivi *illustrativo* e specifica quali.
- Nelle *Recipes* includi la struttura dei file, i passaggi per l'esecuzione e un modo per controllare il risultato.

Gli esempi fanno riferimento a Python 3.10+, JavaScript ES2022, TypeScript con `strict`, React 18+, Vue 3 con `<script setup>`, FastAPI con Pydantic v2, Elixir 1.15+ e SQLite con note su PostgreSQL. Per gli ambienti effettivamente provati, consulta le [verifiche](#verifiche).

## Dominio comune

Gli esempi riprendono gli stessi dati di un **negozio online** per facilitare il confronto tra linguaggi.

| Entità | Campi tipici |
|---|---|
| `customers` | `id`, `email`, `name`, `created_at` |
| `products` | `id`, `sku`, `name`, `price_cents`, `stock` |
| `orders` | `id`, `customer_id`, `status` (`pending` / `paid` / `shipped` / `cancelled`), `total_cents`, `created_at` |
| `order_items` | `order_id`, `product_id`, `quantity`, `unit_price_cents` |

Per ordini e pagamenti usa **interi in centesimi**. Gli esempi usano indirizzi `@example.test` e date ISO 8601. In statistica alcuni importi sono espressi in euro per facilitare il confronto.

Prima di pubblicare un servizio valuta autenticazione, gestione dei segreti, migrazioni, test e monitoraggio.

## Materiali per esercitarsi

| Risorsa | Come usarla insieme a queste schede |
|---|---|
| [MIT 6.006](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/lecture-notes/) | Dopo il grafo dei magazzini, confronta le lezioni 9 e 10 su BFS e DFS e prova i relativi esercizi. |
| [Harvard CS50P](https://cs50.harvard.edu/python/2022/) e [CS50 SQL](https://cs50.harvard.edu/sql/2024/) | Scegli un problema, formula l'output atteso e controlla la soluzione con un test o una query. |
| [Full Stack Open, parte 2](https://fullstackopen.com/en/part2/getting_data_from_server/) | Segui una richiesta dal componente al server, poi prova il filtro della dashboard con una rete lenta. |
| [Berkeley Data 8](https://data8.org/materials-sp26/lec18/) | Confronta due gruppi e spiega quale effetto stai misurando prima di interpretare il test. |
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/en/unit1/agent-steps-and-structure) | Ricostruisci la chiamata allo strumento e il risultato restituito al modello nell'esempio dell'ordine 101. |
| [EMBL-EBI Training](https://www.ebi.ac.uk/training/online/courses/bioinformatics-terrified/) | Parti dal glossario di biologia e individua quale domanda può risolvere ciascun tipo di dato. |

## Verifiche

Le verifiche seguenti riguardano gli esempi locali. I servizi esterni e i frammenti di configurazione richiedono l'ambiente indicato nella rispettiva scheda.

| Parte | Verifica eseguita |
|---|---|
| Python, algoritmi, Web e HTTP, SQL e AI Agents | Esempi locali con Python 3.15.2, inclusi agente simulato e ricerca nei documenti. Le chiamate a modelli esterni sono illustrative. |
| NeetCode | 32 celle di codice eseguite singolarmente e in sequenza. Le note sulla correzione e sulle ottimizzazioni restano separate dagli invii originali. |
| SQL | Query in sequenza con SQLite 3.53.4, compresa la transazione con e senza scorte. |
| Data Science e report vendite | Esempi con NumPy, pandas e scikit-learn su dati sintetici. Test di pulizia e due esecuzioni del report con confronto dei totali. |
| FastAPI e dashboard | Test delle rotte con database isolato. Con Starlette 1.10.0, `TestClient` segnala una deprecazione per `httpx`. |
| JavaScript | Esempi locali eseguiti su V8 con timer simulati. Esclusi DOM, richieste di rete e `structuredClone`. |
| TypeScript, React, Vue ed Elixir | Revisione del testo e degli esempi. Compilazione e verifiche nel browser restano da eseguire nei relativi ambienti. |
| Collegamenti | Verifica dei percorsi relativi e delle sezioni Markdown di destinazione. |
