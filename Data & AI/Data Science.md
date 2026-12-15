# Data Science

> Dall'export grezzo a una risposta difendibile: pulizia con pandas, statistica per non farsi ingannare dai dati, machine learning con scikit-learn.
> Prerequisiti: [Python](../Languages/Python.md) · [SQL](../Fundamentals/SQL.md) · Collegate: [Recipe pandas + SQL](../Recipes/pandas%20%2B%20SQL.md) · [AI Agents](AI%20Agents.md)

## Modello mentale

- Un'analisi parte da una **domanda** ("quali città generano più fatturato?"), non dai dati. La domanda decide metrica, granularità e periodo.
- Flusso tipico: **domanda → dati → pulizia → esplorazione (EDA) → modello o analisi → comunicazione**. La pulizia prende la maggior parte del tempo.
- In **pandas** parti dalle operazioni per colonna. Per esempio `df['city'].str.strip()` rimuove gli spazi da ogni città. Il guadagno di velocità dipende dal tipo di dato e dall'operazione.
- Ogni statistica è una **stima** con un'incertezza: un numero senza intervallo di confidenza o senza dimensione del campione vale poco.
- **Correlazione non è causalità:** per affermare un effetto causale serve un esperimento (A/B test) o un disegno che controlli i confondenti.
- In ML conta **generalizzare a dati mai visti**: tutto ciò che il modello impara (anche lo scaling) va calcolato solo sul training set, altrimenti hai **leakage** e metriche gonfiate.

## Sintassi al volo

| Ti serve | pandas |
|---|---|
| Leggere | `pd.read_csv("orders.csv", parse_dates=["created_at"])` · `pd.read_sql(q, conn)` |
| Ispezionare | `df.head()`, `df.info()`, `df.describe()`, `df["city"].value_counts()` |
| Selezionare | `df["amount"]` · `df[["city", "amount"]]` |
| Per etichetta / posizione | `df.loc[righe, colonne]` · `df.iloc[0:5, 0:2]` |
| Filtrare | `df[(df.status == "paid") & (df.amount > 10)]` (parentesi e `&`, non `and`) |
| Nuova colonna | `df.assign(amount_eur=df.amount_cents / 100)` |
| Mancanti | `df.isna().sum()` · `dropna(subset=[...])` · `fillna(0)` |
| Tipi | `pd.to_numeric(s, errors="coerce")` · `astype("category")` |
| Raggruppare | `df.groupby("city").agg(revenue=("amount", "sum"), orders=("id", "count"))` |
| Unire | `orders.merge(customers, on="customer_id", how="left", validate="many_to_one")` |
| Pivot | `df.pivot_table(index="month", columns="city", values="amount", aggfunc="sum")` |
| Date | `df.created_at.dt.to_period("M")` · `df.set_index("created_at").resample("W").sum()` |
| Ordinare | `df.sort_values("amount", ascending=False)` |

## NumPy essenziale

Array omogenei (un solo `dtype`) e operazioni vettorizzate. Il **broadcasting** estende automaticamente le dimensioni compatibili, senza copie esplicite.

```python
# illustrativo: richiede numpy
import numpy as np

# Ricavi (righe: prodotti, colonne: 3 mesi), in euro.
revenue = np.array([[120.0, 135.0, 150.0],
                    [80.0, 70.0, 95.0]])

revenue.sum(axis=0)        # -> [200. 205. 245.]  totale per mese (collassa le righe)
revenue.mean(axis=1)       # -> [135.  81.67]     media per prodotto (collassa le colonne)
revenue * np.array([1.0, 1.1, 1.0])  # broadcasting: (2,3) * (3,) applica il fattore per mese
```

## Pulizia e aggregazione con pandas

```python
# Richiede pandas. Ogni riga è un ordine già validato e gli importi sono in centesimi.
import pandas as pd

orders = pd.DataFrame({
    "order_id": [1001, 1002, 1006, 1007],
    "city": ["Milano", "Milano", "Milano", "Roma"],
    "amount_cents": [2599, 1200, 3050, 1820],
})
groups = orders.groupby("city")["amount_cents"]

# Una riga per città. Quale città genera più ricavi?
report = groups.agg(revenue_cents="sum", orders="size").sort_values("revenue_cents", ascending=False)
assert report.loc["Milano", "revenue_cents"] == 6849

# Una riga per ordine. Quanto pesa ogni ordine sul totale della sua città?
orders["share"] = orders.amount_cents / groups.transform("sum")
assert orders.loc[3, "share"] == 1.0  # Roma ha un solo ordine
```

Con `agg` le quattro righe diventano due. Con `transform` i totali vengono riallineati alle quattro righe originali. Se il totale di un gruppo è zero, la quota è indefinita. Per vedere come arrivare a questi dati da un CSV con duplicati e importi mancanti, segui la [pulizia del report vendite](../Recipes/pandas%20%2B%20SQL.md).

- `merge(..., validate="many_to_one")` lancia un errore se la chiave a destra non è unica: previene righe duplicate silenziose.
- **Valori mancanti:** prima capisci *perché* mancano (errore di export? dato non applicabile?). Imputarli alla cieca (`fillna(0)`) altera medie e modelli.
- `apply` con una funzione Python riga per riga è lento: cerca prima un'operazione vettorizzata (`np.where`, `.str`, `.dt`, `cut`).

## Scegliere il grafico

| Domanda | Grafico |
|---|---|
| Andamento nel tempo | linea |
| Confronto tra categorie | barre (orizzontali se le etichette sono lunghe) |
| Distribuzione di una variabile | istogramma, box plot |
| Relazione tra due variabili numeriche | scatter plot |
| Parte di un totale (poche categorie) | barre impilate (meglio della torta) |

## Statistica

| Concetto | In breve |
|---|---|
| Media vs mediana | la media è sensibile agli outlier; per gli importi degli ordini la mediana è spesso più rappresentativa |
| Deviazione standard | dispersione media attorno alla media |
| Teorema del limite centrale | con osservazioni indipendenti e identicamente distribuite e varianza finita e positiva, la distribuzione della media standardizzata si avvicina alla normale standard al crescere del campione |
| Intervallo di confidenza al 95% | un procedimento che, ripetuto, contiene il valore vero nel 95% dei casi |
| p-value | probabilità di osservare un risultato almeno così estremo **se l'ipotesi nulla fosse vera**. Non è la probabilità che l'ipotesi nulla sia vera |
| Errore di I / II tipo | falso positivo (α) / falso negativo (β); la potenza è 1 − β |
| Correlazione di Pearson | misura una relazione lineare, non la causalità; attenzione ai confondenti |
| Teorema di Bayes | `P(A\|B) = P(B\|A) · P(A) / P(B)`: aggiorna una probabilità iniziale (*prior*) alla luce di un'osservazione |
| Paradosso di Simpson | un andamento presente in ogni gruppo si inverte aggregando i gruppi, se hanno dimensioni diverse: segmenta prima di concludere |

```python
import statistics as st

order_values = [18.5, 22.0, 19.9, 250.0, 21.3, 20.1]  # un ordine B2B anomalo
assert st.median(order_values) < st.mean(order_values)  # 20.7 vs 58.6: la media è trascinata

# Quanto incide l'ordine da 250 euro? Confronta le due medie senza eliminare dati alla cieca.
without_b2b = [x for x in order_values if x != 250.0]
assert round(st.mean(without_b2b), 2) == 20.36
```

### Probabilità condizionata e Bayes

Un sistema antifrode segnala il 95% delle frodi e il 5% degli ordini regolari. **Quando arriva un allarme, quanto è probabile che sia una frode?** Serve anche la frequenza delle frodi tra tutti gli ordini, detta *tasso di base*.

```python
# Antifrode: l'1% degli ordini è fraudolento. Il modello segnala il 95% delle frodi
# (sensibilità) ma anche il 5% degli ordini legittimi (falsi positivi).
p_fraud = 0.01
p_alert_if_fraud = 0.95
p_alert_if_legit = 0.05

p_alert = p_alert_if_fraud * p_fraud + p_alert_if_legit * (1 - p_fraud)  # probabilità totale
p_fraud_if_alert = p_alert_if_fraud * p_fraud / p_alert                   # Bayes

print(f"{p_fraud_if_alert:.0%}")  # -> 16%: su 100 ordini segnalati, solo ~16 sono frodi
```

Per ragionarci a voce, usa i conteggi: su 10 000 ordini ci sono 100 frodi, di cui 95 segnalate, e 9 900 ordini legittimi, di cui 495 segnalati. Gli allarmi veri sono quindi 95 su 590.

### A/B test

Esempio: il nuovo checkout aumenta il tasso di conversione?

1. **Ipotesi e metrica.** Confronta la quota di utenti che completano almeno un ordine entro sette giorni. Conta una volta ogni utente assegnato alla variante, anche se apre più sessioni.
2. **Dimensione del campione** calcolata in anticipo, in base all'effetto minimo che ti interessa rilevare, ad α e alla potenza (80% tipico).
3. **Randomizzazione** per utente, non per sessione, così lo stesso utente vede sempre la stessa variante.
4. Test (z-test su due proporzioni) **solo alla fine**: guardare i risultati ogni giorno e fermarsi al primo p < 0,05 (*peeking*) gonfia i falsi positivi.

```python
from statistics import NormalDist

def two_proportion_z_test(conv_a: int, n_a: int, conv_b: int, n_b: int) -> float:
    """p-value bilaterale per la differenza tra due tassi di conversione."""
    p_a, p_b = conv_a / n_a, conv_b / n_b
    pooled = (conv_a + conv_b) / (n_a + n_b)  # sotto H0 i tassi sono uguali
    se = (pooled * (1 - pooled) * (1 / n_a + 1 / n_b)) ** 0.5
    z = (p_b - p_a) / se
    return 2 * (1 - NormalDist().cdf(abs(z)))

p = two_proportion_z_test(conv_a=480, n_a=10_000, conv_b=560, n_b=10_000)
assert p < 0.05  # 4,8% vs 5,6%: differenza statisticamente significativa (p ≈ 0,01)
```

Il passaggio dal 4,8% al 5,6% equivale a **0,8 punti percentuali**, cioè 80 utenti in più ogni 10 000. Per decidere se adottare il checkout, confronta l'effetto con il costo della modifica. [Berkeley Data 8](https://data8.org/materials-sp26/lec18/) affronta il confronto tra gruppi con esempi di test A/B.

## Machine learning

| Concetto | In breve |
|---|---|
| Supervisionato / non supervisionato | con etichette (classificazione, regressione) / senza (clustering, riduzione dimensionale) |
| Train / validation / test | si addestra, si scelgono gli iperparametri, si misura **una volta** alla fine |
| Cross-validation | k fold a rotazione: stima più stabile con pochi dati. Per dati temporali usa `TimeSeriesSplit` |
| Overfitting | ottimo sul training, scarso su dati nuovi: modello troppo complesso o pochi dati |
| Bias-variance | modelli semplici sbagliano in modo sistematico (bias); modelli complessi sono instabili (varianza) |
| Regolarizzazione | penalizza la complessità: L2 (Ridge) riduce i pesi, L1 (Lasso) ne azzera alcuni |
| Leakage | informazioni non disponibili al momento della previsione finiscono nel training (scaling su tutto il dataset, feature "future", stesso cliente in train e test) |

### Pipeline scikit-learn

La `Pipeline` impara il preprocessing **solo sui dati di training** di ogni fold: è la difesa principale contro il leakage.

```python
# illustrativo: richiede pandas + scikit-learn
# Una riga per cliente. Predici il riacquisto nei 90 giorni successivi.
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

# Dati sintetici per verificare la pipeline. Le metriche qui non misurano un servizio reale.
import pandas as pd
customers = pd.DataFrame({
    "orders_count": [1, 4, 3, 5, 2, 2, 6, 3, 7, 1],
    "avg_order_cents": [810, 920, 660, 1450, 890, 1210, 990, 510, 750, 980],
    "days_since_last": [80, 5, 40, 10, 55, 20, 7, 30, 18, 60],
    "city": ["Milano", "Roma"] * 5,
    "reordered_90d": [0, 1, 1, 0, 0, 1, 1, 0, 1, 0],
})
```

```python
# continua dall'esempio precedente
features = customers[["orders_count", "avg_order_cents", "days_since_last", "city"]]
target = customers["reordered_90d"]

model = Pipeline([
    ("prep", ColumnTransformer([
        ("num", StandardScaler(), ["orders_count", "avg_order_cents", "days_since_last"]),
        ("cat", OneHotEncoder(handle_unknown="ignore"), ["city"]),  # città nuove in produzione: ok
    ])),
    ("clf", LogisticRegression(class_weight="balanced", max_iter=1000)),  # classi sbilanciate
])

scores = cross_val_score(model, features, target, cv=5, scoring="roc_auc")
print(scores.mean(), scores.std())
```

### Quale modello

| Modello | Quando |
|---|---|
| Regressione lineare / logistica | baseline, interpretabilità, pochi dati |
| Albero decisionale | regole leggibili ("se giorni dall'ultimo ordine > 60 e ordini < 2…"); da solo va in overfitting |
| Random forest | buon default su dati tabellari, poco tuning |
| Gradient boosting (XGBoost, LightGBM) | dati tabellari con interazioni tra variabili. Confrontalo con una baseline sugli stessi dati di validazione |
| k-means | segmentazione dei clienti (cluster sferici, va scelto k) |
| PCA | ridurre molte feature correlate a poche componenti che conservano la maggior parte della varianza |
| Reti neurali | testo, immagini, audio, dataset molto grandi |

**Come funziona un albero:** a ogni nodo sceglie la feature e la soglia che rendono i due gruppi più "puri" (minima impurità di Gini o entropia), fino a una profondità massima. Da solo è instabile; gli **ensemble** lo correggono:

- **Random forest (bagging):** molti alberi profondi, ognuno su un campione diverso di righe e feature; la media dei voti **riduce la varianza**.
- **Gradient boosting:** alberi piccoli **in sequenza**, ognuno corregge gli errori residui dei precedenti; **riduce il bias**, ma va regolato (learning rate, numero di alberi, early stopping) per non andare in overfitting.

### Metriche

| Metrica | Domanda a cui risponde |
|---|---|
| Accuracy | quante previsioni corrette? Ingannevole con classi sbilanciate |
| Precision | dei clienti che segnalo come a rischio, quanti lo sono davvero? |
| Recall | dei clienti davvero a rischio, quanti ne trovo? |
| F1 | media armonica di precision e recall |
| ROC AUC | quanto bene il modello ordina i positivi sopra i negativi, a qualsiasi soglia |
| MAE / RMSE | errore medio di una regressione (RMSE penalizza di più gli errori grandi) |

Con il 2% di frodi, un modello che dice sempre "non frode" ha il 98% di accuracy ed è inutile: guarda la matrice di confusione, precision/recall o PR AUC, e scegli la soglia in base al costo degli errori.

## Domande da colloquio

**Base**
- **`loc` vs `iloc`?** `loc` seleziona per etichetta (index e nomi di colonna, estremi inclusi); `iloc` per posizione intera (estremo finale escluso).
- **Media o mediana?** La mediana è robusta agli outlier e si usa per distribuzioni asimmetriche come redditi e importi; la media usa tutta l'informazione ma è sensibile ai valori estremi.
- **Come gestisci i valori mancanti?** Prima ne capisco la causa e la quantità; poi elimino, imputo (mediana, valore di gruppo, modello) o aggiungo un indicatore "mancante", documentando la scelta.
- **Supervisionato vs non supervisionato?** Il supervisionato impara da esempi etichettati (prevedere il churn); il non supervisionato cerca strutture senza etichette (segmentare i clienti con il clustering).
- **Quali distribuzioni conoscere?** Normale (misure continue, medie), binomiale (numero di successi su n prove: conversioni), Poisson (eventi in un intervallo: ordini all'ora), esponenziale (tempo tra eventi).

**Intermedio**
- **Cos'è un p-value?** La probabilità di vedere un risultato almeno così estremo se l'ipotesi nulla fosse vera. Un p piccolo indica che i dati sono poco compatibili con H0, non quanto è grande o importante l'effetto.
- **Cos'è l'overfitting e come lo eviti?** Il modello memorizza il rumore del training. Si contrasta con più dati, modelli più semplici, regolarizzazione, cross-validation ed early stopping.
- **Precision o recall?** Dipende dal costo degli errori: in una diagnosi conta il recall (non perdere i positivi), in un filtro antispam la precision (non bloccare email buone).
- **Posso usare il totale degli ordini dell'anno per prevedere a giugno chi ricomprerà entro settembre?** No, il totale include informazioni future. Calcola le variabili usando solo i dati disponibili alla data della previsione.
- **Perché dividere ogni ordine per `groups.sum()` può dare valori mancanti?** Il totale aggregato è indicizzato per città e gli ordini per riga. `transform('sum')` riporta ogni totale sull'indice degli ordini.

- **Random forest vs gradient boosting?** La random forest media molti alberi indipendenti (riduce la varianza, robusta con poco tuning); il boosting costruisce alberi in sequenza che correggono gli errori residui (riduce il bias, di solito più accurato ma più sensibile agli iperparametri).
- **Basta l'accuratezza per valutare l'antifrode?** Se un ordine su cento è fraudolento, un sistema che accetta tutto ha accuratezza del 99% e intercetta zero frodi. Misura anche quanti allarmi sono fondati e quante frodi sfuggono.

**Avanzato**
- **Bias-variance trade-off?** L'errore atteso si scompone in bias² + varianza + rumore. Aumentare la complessità riduce il bias e aumenta la varianza; si cerca il minimo con la validazione.
- **Una persona apre cinque sessioni e compra due volte. Quanto conta nel test sul checkout?** Una volta nel denominatore e una nel numeratore. L'unità dell'esperimento è l'utente.
- **L1 vs L2?** La penalità L1 può azzerare alcuni coefficienti. La L2 penalizza soprattutto i coefficienti grandi e tende a ridurli senza azzerarli. Confronta le variabili su scale simili.
- **Come validi un modello su dati temporali?** Con split temporali (addestri sul passato, testi sul futuro), mai mescolando le date; feature calcolate solo con informazioni disponibili al momento della previsione.
- **Cos'è la power analysis?** Il calcolo della dimensione del campione necessaria per rilevare un effetto minimo con un dato α e una data potenza. Senza, un test "non significativo" può semplicemente avere troppi pochi dati.

## Approfondisci

- [pandas — User Guide](https://pandas.pydata.org/docs/user_guide/index.html) · [NumPy — Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- [scikit-learn — Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html) · [Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Trustworthy Online Controlled Experiments](https://experimentguide.com/) — riferimento sugli A/B test
