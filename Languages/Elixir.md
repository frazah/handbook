# Elixir

> Linguaggio funzionale sulla **BEAM**, la VM di Erlang: concorrenza a milioni di processi leggeri, tolleranza ai guasti, sistemi sempre attivi (chat, realtime, IoT, backend con Phoenix).
> Collegate: [Algoritmi e pattern](../Fundamentals/Algoritmi%20e%20pattern.md) · [Web e HTTP](../Fundamentals/Web%20e%20HTTP.md)

## Modello mentale

- **Immutabilità:** i dati non cambiano mai. "Modificare" una mappa restituisce una nuova mappa (condividendo internamente la struttura invariata).
- Con `=` Elixir confronta la forma del valore a destra con il **pattern** a sinistra e lega i nomi alle parti corrispondenti. Puoi riutilizzare un nome per un nuovo valore. Con `^` richiedi che il valore coincida con quello già associato al nome.
- I **processi BEAM** sono unità di lavoro leggere e isolate. Comunicano con messaggi e hanno ciascuno una propria raccolta della memoria. Tabelle ETS permettono anche di condividere dati tra processi.
- Lo **scheduler** assegna a ciascun processo un turno di esecuzione. Quando il processo esaurisce il proprio budget di operazioni (*riduzioni*), lascia spazio ad altri processi.
- **"Let it crash":** invece di difendersi da ogni errore, un processo può morire; un **supervisor** lo riavvia in uno stato pulito.
- **OTP** è la libreria standard di astrazioni affidabili: GenServer, Supervisor, Application.
- Gli errori attesi sono **valori** (`{:ok, x}` / `{:error, reason}`); le eccezioni restano per i casi davvero eccezionali.

## Sintassi al volo

| Ti serve | Sintassi |
|---|---|
| Atomo | `:paid`, `:ok` (costanti col nome come valore) |
| Tupla / lista | `{:ok, order}` · `[1, 2, 3]` (lista concatenata: `[head \| tail]`) |
| Mappa | `%{"sku" => "MUG-2"}` · `%{sku: "MUG-2"}` e accesso con `order.sku` |
| Aggiornare una mappa | `%{order \| status: :paid}` (la chiave deve esistere) |
| Keyword list | `[limit: 20, sort: :desc]` (opzioni delle funzioni) |
| Stringa vs charlist | `"ciao"` (binario UTF-8) · `~c"ciao"` (lista di codepoint) |
| Interpolazione | `"Totale: #{total}"` |
| Funzione anonima | `fn x -> x * 2 end` · `&(&1 * 2)` · chiamata con `f.(3)` |
| Cattura di una funzione | `&String.upcase/1` (nome/arità) |
| Pipe | `orders \|> Enum.filter(&paid?/1) \|> Enum.map(& &1.total)` |
| Struct | `%Order{id: 1, status: :pending}` |
| Sigil | `~w(paid shipped)a` → `[:paid, :shipped]` |

### Per gli esercizi di coding

| Ti serve | Funzione |
|---|---|
| Frequenze | `Enum.frequencies(list)` · `Enum.frequencies_by(list, &f/1)` |
| Raggruppare | `Enum.group_by(orders, & &1.customer_id)` |
| Accumulare | `Enum.reduce(list, acc, fn x, acc -> ... end)` |
| Aggiornare una mappa | `Map.update(map, key, default, &(&1 + 1))` |
| Ordinare | `Enum.sort_by(orders, & &1.total_cents, :desc)` |
| Finestre e coppie | `Enum.chunk_every(list, 3, 1, :discard)` · `Enum.zip(a, b)` |
| Coda FIFO | `:queue.new()`, `:queue.in/2`, `:queue.out/1` |
| Indice | `Enum.with_index(list)` |
| Uscita anticipata | `Enum.reduce_while(list, acc, fn x, acc -> {:cont, acc} \| {:halt, acc} end)` |

- Le liste sono **concatenate**: `[x | list]` costa `O(1)`, `list ++ [x]` e `Enum.at(list, i)` costano `O(n)`. Costruisci la lista al contrario e chiama `Enum.reverse/1` alla fine.
- Per accessi casuali usa una mappa con indici come chiavi oppure una tupla (`elem/2` è `O(1)`).

## Pattern matching e funzioni

Il pattern matching sostituisce gran parte degli `if`: ogni **clausola** di una funzione gestisce una forma dell'input, e la prima che corrisponde vince. Le **guard** (`when`) aggiungono condizioni.

```elixir
defmodule Shop.Pricing do
  @vat_rate 22  # attributo di modulo: costante a compile time

  def describe({:ok, %{status: :paid, total_cents: cents}}), do: "Pagato: #{cents} centesimi"
  def describe({:ok, %{status: status}}), do: "Stato: #{status}"
  def describe({:error, reason}), do: "Errore: #{inspect(reason)}"

  def gross(cents) when is_integer(cents) and cents >= 0 do
    div(cents * (100 + @vat_rate), 100)
  end
end

Shop.Pricing.describe({:ok, %{status: :paid, total_cents: 2599}})  # -> "Pagato: 2599 centesimi"
```

```elixir
order_id = 101
{:ok, ^order_id} = {:ok, 101}   # ^ (pin): confronta con il valore attuale invece di rilegare
[first | rest] = [:a, :b, :c]   # first = :a, rest = [:b, :c]
%{sku: sku} = %{sku: "MUG-2", qty: 2}  # le mappe matchano per sottoinsieme di chiavi
```

## Controllo di flusso

| Costrutto | Quando |
|---|---|
| `case value do pattern -> ... end` | scegliere in base alla forma di un valore |
| `cond do condizione -> ... end` | catena di condizioni booleane |
| `if` / `unless` | una sola condizione |
| `with` | concatenare passi che possono fallire (*happy path*) |

```elixir
# `with` prosegue finché ogni passo restituisce la forma attesa;
# al primo fallimento restituisce quel valore (es. {:error, :out_of_stock}).
def checkout(cart_id, payment) do
  with {:ok, cart} <- Carts.fetch(cart_id),
       :ok <- Inventory.reserve(cart.items),
       {:ok, charge} <- Payments.charge(payment, cart.total_cents) do
    {:ok, Orders.create(cart, charge)}
  end
end
```

Le funzioni con il **bang** (`File.read!/1`) lanciano un'eccezione invece di restituire `{:error, _}`: usale quando un errore è davvero inatteso.

## Collezioni: Enum e Stream

`Enum` è **eager** (calcola subito e crea liste intermedie); `Stream` è **lazy** (compone le trasformazioni ed elabora un elemento alla volta, utile per file grandi o sequenze infinite).

```elixir
orders = [
  %{id: 101, status: :paid, total_cents: 2598},
  %{id: 102, status: :pending, total_cents: 250},
  %{id: 103, status: :paid, total_cents: 4500}
]

orders
|> Enum.filter(&(&1.status == :paid))
|> Enum.map(& &1.total_cents)
|> Enum.sum()
# -> 7098

# Lazy: legge il CSV riga per riga senza caricarlo tutto in memoria.
"orders.csv"
|> File.stream!()
|> Stream.drop(1)
|> Stream.map(&String.trim/1)
|> Enum.take(10)
```

## Ricorsione

Non ci sono cicli `for` imperativi: si usa la ricorsione (o `Enum`). Con la **tail call optimization**, una chiamata ricorsiva in ultima posizione non fa crescere lo stack: per questo si usa un **accumulatore**.

```elixir
defmodule Shop.Stats do
  def paid_total(orders), do: paid_total(orders, 0)

  defp paid_total([], acc), do: acc
  defp paid_total([%{status: :paid, total_cents: c} | rest], acc), do: paid_total(rest, acc + c)
  defp paid_total([_ | rest], acc), do: paid_total(rest, acc)  # salta gli altri stati
end
```

## Struct, protocolli e behaviour

- Una **struct** è una mappa con campi fissi e un nome: chiavi sbagliate danno errore a compile time.
- Un **protocollo** è polimorfismo sul *tipo di dato* (come `String.Chars` per `to_string/1`).
- Un **behaviour** è un contratto di callback che un modulo promette di implementare (come `GenServer`).

```elixir
defmodule Shop.Order do
  @enforce_keys [:id, :customer_id]
  defstruct [:id, :customer_id, status: :pending, items: []]
end

defimpl String.Chars, for: Shop.Order do
  def to_string(order), do: "Ordine ##{order.id} (#{order.status})"
end

"#{%Shop.Order{id: 101, customer_id: 1}}"  # -> "Ordine #101 (pending)"
```

## Processi e messaggi

```elixir
parent = self()

pid = spawn(fn ->
  receive do
    {:price, sku} -> send(parent, {:price_of, sku, 1299})  # risponde al mittente
  end
end)

send(pid, {:price, "MUG-2"})

receive do
  {:price_of, sku, cents} -> IO.puts("#{sku}: #{cents}")
after
  1_000 -> IO.puts("timeout")  # mai attendere all'infinito
end
```

- Ogni processo ha una **mailbox**; `receive` estrae il primo messaggio che corrisponde a un pattern.
- **Link** (`spawn_link`): se uno dei due muore, muore anche l'altro. È il meccanismo su cui si basano i supervisor.
- **Monitor** (`Process.monitor`): ricevi un messaggio `:DOWN` quando il processo osservato muore, senza morire anche tu.

## OTP: GenServer e Supervisor

Un **GenServer** è un processo con stato e un'API: il client chiama funzioni normali, che mandano messaggi al processo.

```elixir
defmodule Shop.Inventory do
  use GenServer

  # API client: è eseguita nel processo del chiamante.
  def start_link(stock), do: GenServer.start_link(__MODULE__, stock, name: __MODULE__)
  def reserve(sku, qty), do: GenServer.call(__MODULE__, {:reserve, sku, qty})

  # Callback: eseguite nel processo del server, un messaggio alla volta (niente race condition).
  @impl true
  def init(stock), do: {:ok, stock}

  @impl true
  def handle_call({:reserve, sku, qty}, _from, stock) do
    case Map.get(stock, sku, 0) do
      available when available >= qty -> {:reply, :ok, Map.put(stock, sku, available - qty)}
      _ -> {:reply, {:error, :out_of_stock}, stock}
    end
  end
end
```

- `call` è **sincrono** (aspetta la risposta, timeout di default 5 s); `cast` è **asincrono** (nessuna risposta, nessuna backpressure).
- Il GenServer elabora un messaggio alla volta: è un modo semplice di serializzare l'accesso a uno stato, ma può diventare un collo di bottiglia.

**`handle_info`** riceve tutti i messaggi che non arrivano da `call` o `cast`: timer, notifiche `:DOWN` dei monitor, messaggi inviati con `send`. Lo schema classico per un lavoro periodico è un messaggio che il processo si rimanda da solo:

```elixir
# variante di init/1 dell'esempio sopra: controllo delle scorte ogni 5 minuti
@impl true
def init(stock) do
  schedule_check()
  {:ok, stock}
end

@impl true
def handle_info(:check_stock, stock) do
  low = for {sku, qty} <- stock, qty < 3, do: sku
  if low != [], do: IO.puts("Scorte basse: #{Enum.join(low, ", ")}")
  schedule_check()  # ripianifica il prossimo controllo
  {:noreply, stock}
end

defp schedule_check, do: Process.send_after(self(), :check_stock, :timer.minutes(5))
```

**Trappola:** l'`handle_info` di default registra e scarta i messaggi inattesi; se lo definisci tu, un messaggio senza clausola fa crashare il server (`FunctionClauseError`). Chiudi con `def handle_info(_msg, state), do: {:noreply, state}`.

```elixir
# In lib/shop/application.ex
children = [
  {Shop.Inventory, %{"MUG-2" => 10}},
  {Task.Supervisor, name: Shop.TaskSupervisor}
]
Supervisor.start_link(children, strategy: :one_for_one)
```

| Strategia | Se un figlio muore… |
|---|---|
| `:one_for_one` | riavvia solo quel figlio |
| `:one_for_all` | riavvia tutti i figli |
| `:rest_for_one` | riavvia quel figlio e quelli avviati dopo di lui |

**Riavvii infiniti?** No: oltre `max_restarts` riavvii in `max_seconds` (default 3 in 5 s) il supervisor termina e passa il problema al proprio supervisor, fino alla radice. Meglio fermare l'applicazione che girare in un ciclo di crash.

**`DynamicSupervisor`** avvia figli **a runtime**, uno per entità che nasce e muore: un processo per ogni carrello o sessione. Si abbina al **Registry**, che dà ai processi un nome derivato da un id:

```elixir
# illustrativo: Shop.Cart è un GenServer che in start_link/1 si registra
# con name: {:via, Registry, {Shop.CartRegistry, cart_id}}
children = [
  {Registry, keys: :unique, name: Shop.CartRegistry},
  {DynamicSupervisor, name: Shop.CartSupervisor, strategy: :one_for_one}
]

DynamicSupervisor.start_child(Shop.CartSupervisor, {Shop.Cart, "cart-42"})
GenServer.call({:via, Registry, {Shop.CartRegistry, "cart-42"}}, :items)  # trova il processo per id
```

Altri strumenti: **Task** (`Task.async/await`, `Task.async_stream` per lavoro parallelo con concorrenza limitata), **Agent** (stato semplice), **ETS** (tabelle in memoria condivise e molto veloci).

## Progetti e test

```bash
mix new shop --sup      # progetto con albero di supervisione
mix deps.get && mix test
iex -S mix              # shell interattiva con il progetto caricato
```

```elixir
defmodule Shop.PricingTest do
  use ExUnit.Case, async: true   # i test async girano in parallelo
  doctest Shop.Pricing           # esegue gli esempi `iex>` presenti nella documentazione

  test "applica l'IVA" do
    assert Shop.Pricing.gross(1000) == 1220
  end
end
```

**Phoenix** è il framework web di riferimento; **LiveView** costruisce UI interattive renderizzate dal server, con aggiornamenti via WebSocket e poco JavaScript.

## Domande da colloquio

**Base**
- **Con `id = 7`, cosa succede se eseguo `{:ok, ^id} = {:ok, 8}`?** Ottengo `MatchError` perché `^id` richiede proprio `7`. Senza `^`, `id` verrebbe associato a `8`.
- **Lista vs tupla?** La lista è concatenata (prepend `O(1)`, accesso `O(n)`), adatta a collezioni di dimensione variabile; la tupla è contigua (accesso `O(1)`), adatta a gruppi fissi come `{:ok, value}`.
- **A cosa serve la pipe?** Passa il risultato a sinistra come primo argomento della funzione a destra, rendendo leggibili le trasformazioni in sequenza.

**Intermedio**
- **Enum vs Stream?** Enum calcola subito e crea liste intermedie; Stream compone le operazioni in modo pigro e le esegue elemento per elemento solo alla fine.
- **Perché `{:ok, _}` / `{:error, _}` invece delle eccezioni?** Gli errori attesi diventano dati gestibili con pattern matching e `with`; le eccezioni restano per i bug e i casi imprevisti.
- **`call` vs `cast`?** `call` è sincrono e restituisce una risposta (offre backpressure); `cast` è fire-and-forget e rischia di riempire la mailbox se il server è lento.
- **Link vs monitor?** Il link è bidirezionale e propaga la morte (base della supervisione); il monitor è unidirezionale e notifica soltanto.
- **Come si accede al database?** Con **Ecto**: schema per mappare le tabelle, **changeset** per validare e tracciare le modifiche prima di scriverle, `Repo` per eseguire le query, query componibili con una sintassi simile a SQL.
- **Come è strutturata un'app Phoenix?** Endpoint → router → controller o LiveView, con la logica di dominio nei **context** (moduli come `Shop.Orders`), separati dal livello web.

**Avanzato**
- **Dopo un riavvio ritrovo lo stato di un GenServer?** Il processo riparte da `init/1`. Se il carrello deve sopravvivere al riavvio, salvalo fuori dal processo e ricaricalo all'avvio.
- **Un worker continua a crashare: cosa succede?** Il supervisor lo riavvia finché non supera `max_restarts` in `max_seconds`; poi termina anch'esso e l'errore risale l'albero. Si indaga con i log del crash e, su un nodo live, con `:observer` o `Process.info/2` (lunghezza della mailbox, memoria).
- **Supervisor o DynamicSupervisor?** Il primo per figli noti all'avvio (cache, pool, repository); il secondo per processi creati e distrutti a runtime (una sessione, un job), di solito insieme al Registry.
- **Perché la BEAM ha latenze prevedibili?** Lo scheduling è preemptive per riduzioni e il GC lavora per singolo processo, senza pause globali "stop the world".
- **Quando un GenServer è un collo di bottiglia?** Quando molti client lo chiamano: serializza tutto. Le soluzioni sono ETS per le letture concorrenti, il partizionamento in più processi o un pool.
- **Una ricorsione in coda usa sempre memoria costante?** La chiamata finale consente di riusare lo spazio sullo stack. Un accumulatore che contiene una lista di `n` risultati occupa comunque `O(n)` memoria.
- **Quali sono i limiti di prestazioni da tenere a mente?** Creare processi costa poco, ma i messaggi vengono copiati tra processi (i binari grandi no: sono condivisi tramite riferimento); il calcolo numerico intensivo è lento rispetto al codice nativo (si delega a NIF o Nx).

## Approfondisci

- [Elixir — Getting Started](https://hexdocs.pm/elixir/introduction.html)
- [GenServer](https://hexdocs.pm/elixir/GenServer.html) · [Supervisor](https://hexdocs.pm/elixir/Supervisor.html) · [Enum](https://hexdocs.pm/elixir/Enum.html)
- [Phoenix](https://hexdocs.pm/phoenix/overview.html)
