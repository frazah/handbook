# Strutture dati e Big-O

> Come stimare il costo di una soluzione, quale struttura dati scegliere e le tecniche essenziali per usarla negli esercizi (liste, heap, alberi, trie, grafi).  
> Serve in ogni esercizio di coding e in ogni colloquio tecnico.  
> Collegate: [Algoritmi e pattern](Algoritmi%20e%20pattern.md) (backtracking e DP compresi) · [Python](../Languages/Python.md#per-gli-esercizi-di-coding) · [JavaScript](../Web/JavaScript.md#per-gli-esercizi-di-coding)

## Modello mentale

- **Big-O** descrive come cresce il costo (tempo o memoria) al crescere dell'input `n`, ignorando costanti e termini minori: `3n² + 10n` → `O(n²)`.
- **Spazio:** conta la memoria *aggiuntiva* (strutture ausiliarie, stack della ricorsione), non l'input.
- **Ammortizzato:** un'operazione a volte costosa ma rara, spalmata su molte economiche. `append` su array dinamico è `O(1)` ammortizzato anche se ogni tanto rialloca e copia tutto.
- Si ragiona di solito sul **caso peggiore**; per le hash map si cita il caso medio (`O(1)`), sapendo che il peggiore è `O(n)`.
- Dimezzare il problema a ogni passo → `O(log n)`. 
- [Merge Sort](Algoritmi%20e%20pattern.md#merge-sort) divide i dati a metà e li riunisce in `O(n log n)`. Altri ordinamenti possono richiedere `O(n²)`.
- **Conta il lavoro totale.** Se per ogni elemento ne controlli altri `n`, il costo è `O(n²)`. Se due puntatori avanzano al massimo `n` volte ciascuno, anche due cicli annidati possono costare `O(n)`. Vedi la [finestra scorrevole](Algoritmi%20e%20pattern.md#sliding-window).
- Per cercare un valore, un set o un dict impiega `O(1)` in media e la ricerca binaria su un array ordinato `O(log n)`. Un min-heap dà accesso in `O(1)` al minimo, mentre cercare un altro valore può costare `O(n)`.

## Sintassi al volo

### Per gli esercizi di coding

Checklist per scegliere la struttura:

| Se ti serve… | Usa |
|---|---|
| "L'ho già visto?" / conteggi | `set` / `dict` / `Counter` |
| Ordine di arrivo, visita per livelli | [Coda FIFO](#stack-code-e-deque) per la [BFS](#bfs-e-dfs-sullo-stesso-grafo) |
| Annullare l'ultima azione, parentesi, visita in profondità | [Pila LIFO](#stack-code-e-deque) per la [DFS](#bfs-e-dfs-sullo-stesso-grafo) |
| Ripetutamente il min/max, top-k | [Heap](#heap-coda-di-priorità) |
| Mediana di valori che arrivano in streaming | due heap |
| Inserire/togliere in mezzo dato il nodo, LRU | linked list (doppia) + hash map |
| Ricerca in dati ordinati | ricerca binaria (`bisect`) |
| Prefissi di stringhe | trie |
| Gruppi che si fondono | union-find |
| Relazioni tra entità | lista di adiacenza |

### Dai vincoli alla complessità attesa

Con circa 10⁸ operazioni semplici al secondo, i vincoli dell'esercizio suggeriscono la soluzione attesa:

| `n` fino a | Complessità accettabile | Tipicamente |
|---|---|---|
| 10⁷+ | `O(n)`, `O(log n)` | una passata, two pointers, matematica |
| 10⁵ – 10⁶ | `O(n log n)` | sort, heap, ricerca binaria |
| 5 000 | `O(n²)` | doppio ciclo, DP 2D |
| 10–20 | `O(2ⁿ)`, `O(n!)` | backtracking, sottoinsiemi |
| 500 | `O(n³)` | DP su intervalli |

### Costo delle operazioni

Accesso 1, Ricerca n, inserimento n, rimozione n

| Struttura | Accesso | Ricerca | Inserimento | Rimozione | Note |
|---|---|---|---|---|---|
| [Array dinamico](#array-statici-e-dinamici) | `O(1)` | `O(n)` | `O(1)` in coda, `O(n)` in testa | `O(1)` in coda, `O(n)` altrove | costi in coda ammortizzati |
| Hash map / set | — | `O(1)` medio | `O(1)` medio | `O(1)` medio | chiavi hashable |
| Linked list | `O(n)` | `O(n)` | `O(1)` dato il nodo | `O(1)` dato il nodo | |
| Stack / Deque | `O(1)` estremi | `O(n)` | `O(1)` | `O(1)` | |
| Heap binario | `O(1)` min | `O(n)` | `O(log n)` | `O(log n)` pop min | |
| BST bilanciato | — | `O(log n)` | `O(log n)` | `O(log n)` | ordinato |
| Trie | — | `O(L)` | `O(L)` | `O(L)` | `L` = lunghezza parola |
| Union-Find | — | `O(α(n))` ≈ `O(1)` | `O(α(n))` | — | con path compression |

### Equivalenti nei linguaggi

| Struttura | Python | JavaScript / TypeScript |
|---|---|---|
| Array dinamico | `list` | `Array` |
| Hash map / set | `dict`, `set`, `Counter` | `Map`, `Set` (meglio di `{}` per chiavi dinamiche) |
| Pila (stack) | `list` | `Array` con `push` e `pop` |
| Coda (queue) | `collections.deque` | array con indice di testa |
| Heap | `heapq` | nessuno: va scritto ([esempio](../Web/JavaScript.md#per-gli-esercizi-di-coding)) |
| Ordinato | `bisect` su lista ordinata | nessuno nativo |

## Array

Un array tiene le celle una accanto all'altra. Dato l'indice, puoi calcolare subito dove leggere (`O(1)`). Per inserire un elemento in testa, invece, devi spostare gli altri di un posto (`O(n)`).

### Array statici e dinamici

Un **array statico** ha un numero fisso di celle. Un **array dinamico** può crescere quando aggiungi elementi. Distingui la **dimensione** (quanti elementi contiene, `len(xs)`) dalla **capacità** (quante celle ha già riservato).

In [CPython](https://docs.python.org/3/faq/design.html#how-are-lists-implemented-in-cpython) una `list` è un array dinamico di riferimenti agli oggetti. Quando lo spazio finisce, la lista riserva qualche cella in più. Se deve cambiare zona di memoria, sposta i riferimenti e gli oggetti restano dove sono.

Simuliamo un array che **raddoppia** la capacità ogni volta che provi ad aggiungere un elemento a un blocco pieno. CPython usa una [strategia di crescita diversa](https://github.com/python/cpython/blob/3.14/Objects/listobject.c#L87-L138).

```python
slots = [None] * 2  # Usiamo la lista come blocco di celle a capacità fissa.
size = 0            # Le celle libere non contano come elementi.
copies = 0

for value in [10, 20, 30, 40, 50]:
    if size == len(slots):  # Il 30 e il 50 richiedono un blocco più grande.
        larger = [None] * (2 * size)
        for i in range(size):
            larger[i] = slots[i]  # Copiamo i riferimenti già presenti.
            copies += 1
        slots = larger
    slots[size] = value  # Prima cella libera.
    size += 1

assert slots == [10, 20, 30, 40, 50, None, None, None]
assert (size, len(slots), copies) == (5, 8, 6)  # 2 + 4 copie
```

**Perché `append` costa `O(1)` ammortizzato?** Il quinto inserimento richiede quattro copie, il sesto nessuna. Con il raddoppio, in `n` inserimenti le copie sono `2 + 4 + 8 + … < 2n`. Sommando le `n` scritture il lavoro totale è `O(n)`, anche se una singola riallocazione può costare `O(n)`.

## Stringhe

In Python e JavaScript **le stringhe sono immutabili**: `s += c` in un ciclo crea ogni volta una nuova stringa, quindi `O(n²)` nel caso peggiore.  Meglio accumulare in una lista e usare `"".join(parts)`.
Lo slicing `a[i:j]` **copia** `j - i` elementi: dentro un ciclo diventa un costo nascosto.

## Linked list

Nodi sparsi in memoria, collegati da puntatori (anche all'indietro, nella lista doppia).  
Inserire o togliere un nodo che hai già in mano costa `O(1)`, arrivarci costa `O(n)`, e la località di cache è scarsa.  
Negli esercizi ogni operazione è uno spostamento di puntatori: disegna i nodi e **salva `next` prima di sovrascriverlo**. Tre tecniche coprono quasi tutto:

- **Inversione:** tre riferimenti (precedente, corrente, successivo). `O(n)` tempo, `O(1)` spazio.
- **Lento e veloce:** uno avanza di 1, l'altro di 2. Quando il veloce arriva in fondo il lento è a metà; se c'è un ciclo si incontrano (Floyd).
- **Nodo dummy:** un nodo finto prima della testa elimina il caso speciale "la testa cambia"; il risultato è `dummy.next`.

```python
from dataclasses import dataclass

@dataclass
class ListNode:
    val: int
    next: "ListNode | None" = None

def reverse(head: ListNode | None) -> ListNode | None:
    prev = None
    while head:
        nxt = head.next   # salva il resto prima di staccarlo
        head.next = prev  # gira il puntatore
        prev, head = head, nxt
    return prev

def middle(head: ListNode) -> ListNode:
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    return slow

orders = ListNode(101, ListNode(102, ListNode(103)))
assert middle(orders).val == 102
rev = reverse(orders)
assert (rev.val, rev.next.val, rev.next.next.val) == (103, 102, 101)
```

```python
# continua dall'esempio precedente
def merge_sorted(a: ListNode | None, b: ListNode | None) -> ListNode | None:
    dummy = tail = ListNode(0)  # la testa del risultato non è un caso speciale
    while a and b:
        if a.val <= b.val:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a or b  # attacca ciò che resta
    return dummy.next

merged = merge_sorted(ListNode(9, ListNode(12)), ListNode(10))
assert (merged.val, merged.next.val, merged.next.next.val) == (9, 10, 12)
```

| Problema | Idea chiave |
|---|---|
| Linked List Cycle | lento e veloce: se `slow is fast` c'è un ciclo |
| Remove Nth Node From End | dummy + il veloce parte `n` passi avanti; quando arriva in fondo, il lento precede il nodo da togliere |
| Reorder List | metà (lento/veloce) → inverti la seconda metà → intreccia |
| Merge k Sorted Lists | heap di `(val, indice_lista, nodo)`: l'indice evita di confrontare due nodi |
| Copy List with Random Pointer | dict nodo originale → copia, poi collega `next` e `random` |
| LRU Cache | dict chiave → nodo + lista **doppia** in ordine d'uso; in Python `OrderedDict` |

## Hash map e set

Calcolano un hash della chiave per trovare il "bucket" in `O(1)` medio.  
Le collisioni degradano il caso peggiore a `O(n)`.  
Una chiave deve avere un hash stabile. Vedi [quali valori accetta un dizionario Python](../Languages/Python.md#dizionario-dict-hash-map-chiave--valore).

```python
# Prodotti ordinati insieme: per ogni ordine, trova la prima coppia che somma al budget.
def pair_within_budget(prices: list[int], budget_cents: int) -> tuple[int, int] | None:
    seen: dict[int, int] = {}  # prezzo -> indice; trasforma la ricerca O(n) in O(1)
    for i, price in enumerate(prices):
        if budget_cents - price in seen:
            return seen[budget_cents - price], i
        seen[price] = i
    return None

assert pair_within_budget([1299, 500, 2500, 700], 1999) == (0, 3)  # O(n) invece di O(n²)
```

## Stack, code e deque

Dopo aver inserito `A`, `B` e `C` in quest'ordine, una **pila** (*stack*, LIFO) estrae `C`, una **coda** (*queue*, FIFO) estrae `A`. Una **deque** permette entrambe le scelte perché puoi estrarre da tutti e due i lati.

Per vedere le operazioni e il confronto con un heap, prova [gli stessi tre valori in Python](../Languages/Python.md#pila-coda-deque-e-heap). Per capire come cambia una visita, confronta [BFS e DFS sullo stesso grafo](#bfs-e-dfs-sullo-stesso-grafo).

## Heap (coda di priorità)

Una **coda di priorità** (*priority queue*) estrae l'elemento più urgente secondo una regola scelta da te. Un **heap binario** è un modo efficiente per implementarla. È un albero riempito per livelli, da sinistra a destra, rappresentato con una lista.

- In un **min-heap** ogni genitore è minore o uguale ai figli. In cima trovi il minimo. In un **max-heap** vale la relazione opposta e in cima trovi il massimo.
- `[1, 4, 2]` è un min-heap valido. Il genitore `1` precede entrambi i figli, che tra loro possono stare in qualunque ordine. Per cercare un valore arbitrario potresti dover leggere tutta la lista.
- Quando inserisci un elemento, lo aggiungi in fondo e lo fai risalire finché la regola è di nuovo rispettata. Quando estrai la cima, porti in cima l'ultimo elemento e lo fai scendere. Attraversi al massimo `O(log n)` livelli.

In Python `heapq.heapify(h)` trasforma una lista in min-heap in `O(n)`. Per un max-heap numerico puoi negare i valori, come in *Last Stone Weight*. Da Python 3.14 sono disponibili anche [`heapify_max`, `heappush_max` e `heappop_max`](https://docs.python.org/3/library/heapq.html#heapq.heapify_max).

```python
import heapq

# Coda di priorità degli ordini: (priorità, id). Le tuple si confrontano elemento per elemento.
queue: list[tuple[int, int]] = []
heapq.heappush(queue, (2, 101))
heapq.heappush(queue, (1, 102))  # priorità più alta = numero più basso
heapq.heappush(queue, (2, 103))
assert heapq.heappop(queue) == (1, 102)
assert queue[0] == (2, 101)       # la cima si legge in O(1) senza estrarla
assert heapq.nlargest(2, [300, 1200, 800]) == [1200, 800]  # top-k: O(n log k)
```

**Due heap: mediana di uno stream.** Un max-heap tiene la metà inferiore, un min-heap quella superiore, bilanciate (al più un elemento di differenza): la mediana sta in cima. Inserimento `O(log n)`, lettura `O(1)`.

```python
import heapq

class RunningMedian:
    def __init__(self) -> None:
        self.low: list[int] = []   # max-heap (valori negati): metà inferiore
        self.high: list[int] = []  # min-heap: metà superiore

    def add(self, cents: int) -> None:
        heapq.heappush(self.low, -cents)
        heapq.heappush(self.high, -heapq.heappop(self.low))  # il max di low passa a high
        if len(self.high) > len(self.low):                    # low tiene l'elemento in più
            heapq.heappush(self.low, -heapq.heappop(self.high))

    def median(self) -> float:
        if len(self.low) > len(self.high):
            return -self.low[0]
        return (-self.low[0] + self.high[0]) / 2

stream = RunningMedian()
for cents in [1200, 300, 4500, 800]:
    stream.add(cents)
assert stream.median() == 1000  # (800 + 1200) / 2
```

| Problema | Idea chiave |
|---|---|
| Kth Largest Element in a Stream | min-heap di dimensione `k`: la cima è il k-esimo più grande |
| K Closest Points to Origin | heap su `x² + y²` (la radice non cambia l'ordine) |
| Last Stone Weight | max-heap con valori negati; estrai due, reinserisci la differenza |
| Kth Largest Element in an Array | heap di dimensione `k`, oppure quickselect: `O(n)` medio, `O(n²)` peggiore |

## Alberi e BST

In un **albero binario** ogni nodo ha al massimo due figli, sinistro e destro. Un **albero binario di ricerca** (*BST*) aggiunge un vincolo. Con chiavi distinte, per ogni nodo tutti i valori a sinistra sono minori e tutti quelli a destra sono maggiori. Cercare, inserire o eliminare una chiave costa `O(h)`, dove `h` è l'altezza. Se l'albero è bilanciato `h` è `O(log n)`, se è una catena arriva a `n`.

### Visite di un albero binario

Una **visita** stabilisce in che ordine elaborare i nodi. Su questo albero, prova a prevedere quando scriverai il valore `2` rispetto ai figli `4` e `5`.

```text
        1
       / \
      2   3
     / \
    4   5
```

| Visita | Quando elabori il nodo | Risultato | Quando usarla |
|---|---|---|---|
| Preorder (DFS) | Prima dei figli | `1, 2, 4, 5, 3` | Passare ai figli un dato del padre, come il percorso dalla radice |
| Inorder (DFS) | Dopo il ramo sinistro e prima del destro | `4, 2, 5, 1, 3` | Leggere le chiavi di un BST in ordine crescente |
| Postorder (DFS) | Dopo entrambi i figli | `4, 5, 2, 3, 1` | Calcolare altezza o diametro dai risultati dei figli |
| Level order (BFS) | Un livello alla volta, da sinistra a destra | `[1], [2, 3], [4, 5]` | Trovare la foglia più vicina alla radice |

L'inorder qui comincia con `4, 2`. È un indizio che l'albero disegnato non è un BST, perché `4` si trova a sinistra di `2` ed è maggiore.

```python
from dataclasses import dataclass

@dataclass
class TreeNode:
    val: int
    left: "TreeNode | None" = None
    right: "TreeNode | None" = None

tree = TreeNode(1, TreeNode(2, TreeNode(4), TreeNode(5)), TreeNode(3))
```

**DFS.** Le tre visite usano le stesse due chiamate ricorsive. Cambia il punto in cui registri il valore. Qui le raccogliamo insieme per confrontarle. Per ottenere l'inorder basta tenere l'`append` tra le due chiamate e rimuovere gli altri due.

```python
# continua dall'esempio precedente
def dfs_orders(root: TreeNode | None) -> tuple[list[int], list[int], list[int]]:
    preorder, inorder, postorder = [], [], []

    def visit(node: TreeNode | None) -> None:
        if node is None:
            return  # Un figlio assente non aggiunge valori.
        preorder.append(node.val)   # Arrivo sul nodo.
        visit(node.left)
        inorder.append(node.val)    # Ho finito tutto il ramo sinistro.
        visit(node.right)
        postorder.append(node.val)  # Ora conosco entrambi i rami.

    visit(root)
    return preorder, inorder, postorder

pre, mid, post = dfs_orders(tree)
assert pre == [1, 2, 4, 5, 3]
assert mid == [4, 2, 5, 1, 3]
assert post == [4, 5, 2, 3, 1]
assert dfs_orders(None) == ([], [], [])
```

**BFS.** Quando inizi il secondo livello la coda contiene `2` e `3`. Leggi la lunghezza una volta sola per lasciare `4` e `5` al giro successivo.

```python
# continua dall'esempio precedente
from collections import deque

def levels(root: TreeNode | None) -> list[list[int]]:
    out, queue = [], deque([root] if root else [])
    while queue:
        level = []
        for _ in range(len(queue)):  # Solo i nodi già in coda a inizio livello.
            node = queue.popleft()
            level.append(node.val)
            for child in (node.left, node.right):
                if child is not None:
                    queue.append(child)  # Lo elaboreremo al prossimo livello.
        out.append(level)
    return out

assert levels(tree) == [[1], [2, 3], [4, 5]]
assert levels(None) == []
```

Tutte e quattro le visite richiedono `O(n)` tempo. Escludendo i risultati, la DFS ricorsiva usa `O(h)` per le chiamate aperte e la BFS `O(w)` per la coda, dove `w` è il numero massimo di nodi su un livello. Nei [grafi con cicli](#bfs-e-dfs-sullo-stesso-grafo) devi anche ricordare quali nodi hai già scoperto.

### Diametro e validazione di un BST

**Diametro in postorder.** Per un ramo vuoto l'altezza è `0`. In ogni nodo il percorso più lungo che passa per quel nodo può unire i due rami. Al padre puoi restituire solo l'altezza del ramo più lungo, contando anche il nodo corrente.

```python
# continua dall'esempio precedente
def diameter(root: TreeNode | None) -> int:
    best = 0
    def height(node: TreeNode | None) -> int:
        nonlocal best
        if node is None:
            return 0                    # caso base
        left, right = height(node.left), height(node.right)
        best = max(best, left + right)  # cammino che "gira" in node
        return 1 + max(left, right)     # al padre serve solo il ramo più lungo
    height(root)
    return best

assert diameter(tree) == 3  # 4 → 2 → 1 → 3
```

**Validare un BST:** ogni nodo eredita i limiti da *tutti* gli antenati, non solo dal padre, quindi passi l'intervallo ammesso verso il basso.

```python
# continua dall'esempio precedente
def is_valid_bst(node: TreeNode | None, low: float = float("-inf"), high: float = float("inf")) -> bool:
    if node is None:
        return True
    if not low < node.val < high:
        return False
    return is_valid_bst(node.left, low, node.val) and is_valid_bst(node.right, node.val, high)

assert not is_valid_bst(TreeNode(5, TreeNode(3, None, TreeNode(6)), TreeNode(8)))  # 6 > 5 a sinistra
```

| Problema | Idea chiave |
|---|---|
| Invert Binary Tree | scambia `left` e `right`, poi ricorri sui figli |
| Balanced Binary Tree | l'altezza restituisce `-1` se un sottoalbero è sbilanciato: una passata, `O(n)` |
| Binary Tree Maximum Path Sum | come il diametro: restituisci `val + max(0, ramo migliore)`, aggiorna con `val + sx + dx` |
| Right Side View | BFS per livelli: l'ultimo nodo di ogni livello |
| Kth Smallest Element in a BST | visita inorder, fermati al k-esimo |
| Lowest Common Ancestor of a BST | entrambi minori → sinistra, entrambi maggiori → destra, altrimenti sei sull'antenato |
| Construct Tree from Preorder and Inorder | il primo del preorder è la radice; la sua posizione nell'inorder divide i sottoalberi |

## Trie

Albero di prefissi: ogni nodo è un carattere. È la struttura naturale per **autocompletamento** e ricerca per prefisso.

```python
def build_trie(words: list[str]) -> dict:
    root: dict = {}
    for word in words:
        node = root
        for ch in word:
            node = node.setdefault(ch, {})
        node["$"] = word  # marca la fine di una parola
    return root

def starts_with(trie: dict, prefix: str) -> list[str]:
    node = trie
    for ch in prefix:
        if ch not in node:
            return []
        node = node[ch]
    stack, found = [node], []
    while stack:  # raccoglie tutte le parole sotto il prefisso
        current = stack.pop()
        found += [v for k, v in current.items() if k == "$"]
        stack += [v for k, v in current.items() if k != "$"]
    return sorted(found)

trie = build_trie(["mug", "mouse", "monitor", "book"])
assert starts_with(trie, "mo") == ["monitor", "mouse"]
```

Negli esercizi: con il jolly `.` (Design Add and Search Words) provi tutti i figli con il resto del pattern; in **Word Search II** costruisci il trie delle parole e fai una DFS sulla griglia che avanza nel trie insieme alla cella, fermandoti appena il prefisso non esiste.

## Grafi

Un grafo descrive oggetti (**nodi**) e collegamenti (**archi**). Un arco può avere una direzione e un peso, per esempio il costo di trasporto. Indichiamo con `V` il numero di nodi e con `E` il numero di archi.

| | Lista di adiacenza | Matrice di adiacenza |
|---|---|---|
| Memoria | `O(V + E)` | `O(V²)` |
| "u e v sono collegati?" | `O(grado)` | `O(1)` |
| Quando | grafi sparsi (quasi sempre) | grafi densi e piccoli |

```python
from collections import defaultdict

# Rotte di spedizione tra magazzini (grafo non diretto).
routes = [("MIL", "BOL"), ("BOL", "ROM"), ("MIL", "TOR")]
graph: defaultdict[str, list[str]] = defaultdict(list)
for a, b in routes:
    graph[a].append(b)
    graph[b].append(a)
assert graph["BOL"] == ["MIL", "ROM"]
```

Un **albero** è un grafo non orientato, connesso e senza cicli. Quando scegli una radice puoi percorrerlo dal padre ai figli. In un grafo puoi tornare al punto di partenza o raggiungere lo stesso nodo da più strade. Tieni traccia dei nodi già scoperti per evitare di visitarli più volte.

### BFS e DFS sullo stesso grafo

Una visita parte da un nodo e segue i collegamenti per esplorare i nodi raggiungibili. **BFS** e **DFS** scelgono in ordine diverso il prossimo nodo da esplorare.

| | BFS (*Breadth-First Search*) | DFS (*Depth-First Search*) |
|---|---|---|
| In italiano | Visita in **ampiezza** | Visita in **profondità** |
| Come procede | Prima tutti i vicini, poi i vicini dei vicini | Segue un ramo finché può, poi torna all'ultimo bivio aperto |
| Dove ricorda il lavoro in sospeso | Coda FIFO | Pila LIFO esplicita o pila delle chiamate ricorsive |
| Quando sceglierla | Livelli di un albero, numero minimo di passi, nodo più vicino | Esplorare scelte, tornare sui propri passi, calcolare risultati dai figli al padre |

Immagina cinque magazzini con collegamenti a senso unico. Ogni freccia vale un viaggio. Partendo da `A` consideriamo `B` prima di `C`.

```text
A ──→ B ──→ D
│           │
↓           ↓
C ────────→ E
```

| Visita | Ordine in cui elaboro i nodi | Primo percorso trovato da A a E |
|---|---|---|
| BFS | `A, B, C, D, E` | `A → C → E` (2 viaggi) |
| DFS | `A, B, D, E, C` | `A → B → D → E` (3 viaggi) |

**BFS. Quanti viaggi servono per arrivare a E?** Dopo `A`, la coda contiene `[B, C]`. Elaborando `B` aggiungo `D` in fondo. Ora la coda è `[C, D]`, quindi tocca a `C`. Da lì scopro `E` in **due passi**. Quando elaboro `D`, `E` ha già la sua distanza minima.

```python
from collections import deque

routes = {"A": ["B", "C"], "B": ["D"], "C": ["E"], "D": ["E"], "E": []}

def bfs(graph, start):
    queue = deque([start])
    distance = {start: 0}  # le chiavi indicano anche i nodi già scoperti
    order = []
    while queue:
        node = queue.popleft()  # prima chi aspetta da più tempo
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in distance:
                distance[neighbor] = distance[node] + 1  # segna prima di accodare
                queue.append(neighbor)
    return order, distance

order, distance = bfs(routes, "A")
assert order == ["A", "B", "C", "D", "E"]
assert distance == {"A": 0, "B": 1, "C": 1, "D": 2, "E": 2}
```

**DFS. Dove arrivo seguendo B?** La pila delle chiamate cresce fino a `[A, B, D, E]`. Ho raggiunto `E` in **tre passi**. Qui il ramo finisce. Le chiamate a `E`, `D` e `B` terminano e il ciclo di `A` riprende da `C`.

```python
routes = {"A": ["B", "C"], "B": ["D"], "C": ["E"], "D": ["E"], "E": []}

def dfs(graph, start):
    seen = set()
    order = []

    def visit(node):
        seen.add(node)  # anche se un arco torna indietro, il nodo è già segnato
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in seen:
                visit(neighbor)  # finisci questo ramo prima del vicino successivo

    visit(start)
    return order

assert dfs(routes, "A") == ["A", "B", "D", "E", "C"]
```

**Ordine di visita e percorso sono diversi.** Dopo `E` la DFS visita `C` tornando ad `A`. Nel grafo manca un arco `E → C`. Cambiando l'ordine dei vicini può cambiare la visita, ma le distanze della BFS restano uguali.

- **Raggiungibilità e isole.** Vanno bene entrambe. Per contare i gruppi in un grafo non orientato, riparti da ogni nodo ancora da visitare. Ogni nuova partenza conta una componente.
- **Costo minimo.** La BFS minimizza il numero di archi. Se ogni viaggio costa un euro, minimizza anche la spesa. Con costi diversi e non negativi usa [Dijkstra](#cammini-minimi-e-mst).
- **Su un grafo** con liste di adiacenza entrambe le visite costano `O(V + E)` tempo e `O(V)` spazio nel caso peggiore.
- **Su un albero** percorso solo verso i figli puoi omettere `seen`. Escluso il risultato, lo spazio della BFS dipende dalla larghezza massima e quello della DFS ricorsiva dall'altezza.

### BFS e DFS su griglia

Una griglia è un grafo implicito. Ogni cella è un nodo e puoi calcolarne i vicini spostandoti di una posizione in alto, in basso, a destra o a sinistra. Con quattro direzioni, entrambe le visite richiedono `O(righe · colonne)` tempo.

**DFS iterativa.** Per contare le isole, da ogni cella di terra ancora da visitare esplori tutta la terra collegata. Qui una pila esplicita evita il limite di ricorsione di Python. Nel [notebook NeetCode](../NeetCode.ipynb) trovi lo stesso problema, *Number of Islands*, risolto con una coda.

```python
def count_islands(grid: list[str]) -> int:
    rows, cols = len(grid), len(grid[0])
    seen: set[tuple[int, int]] = set()
    islands = 0
    for r0 in range(rows):
        for c0 in range(cols):
            if grid[r0][c0] != "1" or (r0, c0) in seen:
                continue
            islands += 1
            stack = [(r0, c0)]
            seen.add((r0, c0))
            while stack:
                r, c = stack.pop()
                for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
                    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1" and (nr, nc) not in seen:
                        seen.add((nr, nc))
                        stack.append((nr, nc))
    return islands

assert count_islands(["110", "010", "001"]) == 2
```

**BFS** per il cammino minimo in numero di archi. Con più sorgenti (multi-sorgente) le metti **tutte** in coda all'inizio: ogni livello è un passo di tempo. Marca le celle quando entrano in coda, non quando escono, altrimenti vengono accodate più volte.

```python
from collections import deque

def minutes_to_rot(grid: list[list[int]]) -> int:
    """Rotting Oranges: 2 = marcia, 1 = fresca, 0 = vuoto. -1 se qualcuna resta fresca."""
    rows, cols = len(grid), len(grid[0])
    queue = deque((r, c) for r in range(rows) for c in range(cols) if grid[r][c] == 2)
    fresh = sum(row.count(1) for row in grid)
    minutes = 0
    while queue and fresh:
        for _ in range(len(queue)):  # un livello = un minuto
            r, c = queue.popleft()
            for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2  # marca subito
                    fresh -= 1
                    queue.append((nr, nc))
        minutes += 1
    return -1 if fresh else minutes

assert minutes_to_rot([[2, 1, 1], [1, 1, 0], [0, 1, 1]]) == 4
```

| Problema | Idea chiave |
|---|---|
| Clone Graph | dict originale → copia; crea la copia **prima** di visitare i vicini, così i cicli si chiudono |
| Pacific Atlantic Water Flow | al contrario: visita da ogni oceano "in salita", poi interseca i due insiemi |
| Surrounded Regions | marca le `O` collegate al bordo; tutte le altre diventano `X` |
| Word Ladder | BFS sulle parole; vicini tramite pattern con jolly (`h*t`) in un dict |
| Graph Valid Tree / Redundant Connection | [union-find](#union-find-disjoint-set): un arco tra nodi già nello stesso gruppo chiude un ciclo |

### Ordinamento topologico

Ordina i nodi di un grafo diretto rispettando le dipendenze (algoritmo di Kahn): parti dai nodi senza prerequisiti e "sblocca" i successivi. Se non visiti tutti i nodi, c'è un ciclo. Serve per prerequisiti, ordine di build, Course Schedule I e II, Alien Dictionary.

```python
from collections import deque

def build_order(deps: dict[str, list[str]]) -> list[str] | None:
    """deps[x] = elenco di ciò che deve venire prima di x."""
    indegree = {node: len(before) for node, before in deps.items()}
    unlocks: dict[str, list[str]] = {node: [] for node in deps}
    for node, before in deps.items():
        for b in before:
            unlocks[b].append(node)
    queue = deque(n for n, d in indegree.items() if d == 0)
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for nxt in unlocks[node]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.append(nxt)
    return order if len(order) == len(deps) else None  # None = ciclo

assert build_order({"db": [], "api": ["db"], "web": ["api"]}) == ["db", "api", "web"]
```

### Cammini minimi e MST

**Dijkstra:** cammino minimo con pesi **non negativi**; un heap estrae sempre il nodo più vicino non ancora fissato. `O((V + E) log V)`.

```python
import heapq

def cheapest_shipping(graph: dict[str, list[tuple[str, int]]], src: str) -> dict[str, int]:
    dist = {src: 0}
    heap = [(0, src)]
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist.get(node, float("inf")):
            continue  # voce obsoleta: abbiamo già trovato di meglio
        for nxt, cost in graph.get(node, []):
            if d + cost < dist.get(nxt, float("inf")):
                dist[nxt] = d + cost
                heapq.heappush(heap, (d + cost, nxt))
    return dist

g = {"MIL": [("BOL", 5), ("TOR", 2)], "TOR": [("BOL", 1)], "BOL": [("ROM", 4)]}
assert cheapest_shipping(g, "MIL") == {"MIL": 0, "BOL": 3, "TOR": 2, "ROM": 7}
```

| Caso | Algoritmo |
|---|---|
| pesi negativi, o "al massimo `k` scali" | **Bellman-Ford**: `k + 1` giri su tutti gli archi, leggendo i costi del giro precedente. `O(k · E)` |
| collegare tutti i nodi al costo minimo (MST) | **Prim**: come Dijkstra, ma la priorità è il costo dell'arco, non la distanza. **Kruskal**: archi ordinati + union-find |
| Network Delay Time | Dijkstra; risposta = la distanza massima (−1 se un nodo non è raggiunto) |
| Swim in Rising Water | Dijkstra in cui il costo di un cammino è il **massimo** sul percorso |

## Union-Find (Disjoint Set)

Mantiene gruppi disgiunti e risponde a "sono nello stesso gruppo?" in tempo quasi costante.   
Si usa per componenti connesse, cicli in grafi non diretti e algoritmo di Kruskal.

```python
class UnionFind:
    def __init__(self, n: int) -> None:
        self.parent = list(range(n))

    def find(self, x: int) -> int:
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]  # path compression
            x = self.parent[x]
        return x

    def union(self, a: int, b: int) -> bool:
        ra, rb = self.find(a), self.find(b)
        self.parent[ra] = rb
        return ra != rb  # False: erano già collegati (ciclo)

uf = UnionFind(4)
uf.union(0, 1); uf.union(2, 3)
assert uf.find(0) == uf.find(1) and uf.find(1) != uf.find(2)
```

## Domande da colloquio

**Base**
- **Cosa significa O(n log n)?** Il costo cresce poco più che linearmente; è il costo tipico di un ordinamento per confronto ottimale (merge sort, heap sort).
- **Array vs linked list?** L'array ha accesso `O(1)` e una buona località di cache; la lista ha inserimenti `O(1)` dato il nodo, ma accesso `O(n)`. In pratica l'array vince quasi sempre.
- **Perché un dict ha lookup O(1)?** L'hash della chiave indica direttamente il bucket. È un caso medio: con molte collisioni degrada a `O(n)`.

**Intermedio**
- **Se aumentassi la capacità di una sola cella ogni volta, quanto costerebbero `n` inserimenti?** Se a ogni crescita copi tutti gli elementi, le copie diventano `1 + 2 + … + (n - 1)`, quindi `O(n²)` in totale. Ecco perché conviene [riservare più celle](#array-statici-e-dinamici).
- **Quando un heap invece di ordinare?** Quando servono solo i top-k (`O(n log k)` contro `O(n log n)`) o quando gli elementi arrivano in streaming.
- **Come implementi una cache LRU con `get` e `put` in `O(1)`?** Hash map dalla chiave al nodo di una lista doppiamente collegata ordinata per uso: a ogni accesso sposti il nodo in testa, quando sei pieno togli la coda. La lista doppia serve perché staccare un nodo richiede il precedente.
- **Se inverto i vicini di A, cambia la distanza da E?** Nel [grafo dei magazzini](#bfs-e-dfs-sullo-stesso-grafo) la DFS ora trova prima `A → C → E`. La BFS continua a misurare due passi, anche se cambia l'ordine di visita.
- **Se un albero ha un solo ramo destro, quali visite danno lo stesso ordine?** Preorder, inorder e BFS leggono i nodi dalla radice alla foglia. Il postorder li legge al contrario.
- **Perché validare un BST confrontando solo con il padre è sbagliato?** Un nodo deve rispettare i limiti di tutti gli antenati: un 6 sotto il 3 nel sottoalbero sinistro di un 5 è maggiore del padre ma viola il BST.
- **Lista di adiacenza o matrice?** Lista per grafi sparsi (memoria `O(V+E)`); matrice se il grafo è denso o servono controlli `O(1)` sugli archi.
- **Due chiavi hanno lo stesso hash. Perdo un valore?** Il dizionario controlla anche l'uguaglianza. Due chiavi diverse possono convivere anche se il loro hash coincide. Molte collisioni possono però rallentare la ricerca.

**Avanzato**
- **Perché un BST può degradare?** Inserendo dati già ordinati diventa una catena di altezza `n`. Gli alberi auto-bilancianti (AVL, red-black) garantiscono un'altezza `O(log n)`.
- **Perché la mediana con due heap e non una lista ordinata?** Inserire in una lista ordinata costa `O(n)` per lo spostamento; con due heap l'inserimento è `O(log n)` e la mediana resta in cima.
- **Perché Dijkstra fallisce con pesi negativi?** Fissa un nodo quando lo estrae, assumendo che nessun cammino futuro lo migliori: con archi negativi è falso. Serve Bellman-Ford.
- **Cosa rende Union-Find quasi O(1)?** Path compression e union by rank/size insieme danno `O(α(n))`, dove α è l'inversa di Ackermann (≤ 4 in pratica).
- **Una DFS ricorsiva su 1 000 nodi tiene aperte 1 000 chiamate?** Solo se l'albero è una catena. Conta l'altezza del ramo attivo. Un albero binario bilanciato con 1 000 nodi può avere appena 10 livelli.

## Approfondisci

- [Python — TimeComplexity (wiki)](https://wiki.python.org/moin/TimeComplexity)
- [Big-O Cheat Sheet](https://www.bigocheatsheet.com/)
- [Python `heapq`](https://docs.python.org/3/library/heapq.html) · [`collections`](https://docs.python.org/3/library/collections.html)
- [VisuAlgo](https://visualgo.net/en) — animazioni di liste, heap, BST, BFS, DFS, Dijkstra, MST
- [NeetCode Roadmap](https://neetcode.io/roadmap) — Linked List, Trees, Tries, Heap, Graphs, Advanced Graphs
