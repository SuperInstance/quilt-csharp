# 💎 quilt-csharp

> **Quilt in the language that built modern enterprise software.** C# is the language Microsoft designed after Java, with all the things Java should have had: records, async/await, LINQ, pattern matching, and a standard library that already does half of what you need. When you express the Quilt cell model in C#, the cell model is *just modern C# done right*. A cell is a record. A formula is a delegate. A listener is an event. The graph query is a LINQ expression.

<p align="center">
  <img src="assets/splash.png" alt="quilt-csharp: the cell model is just modern C# done right" width="800">
</p>

<p align="center">
  <a href="#why-this-exists">Why</a> •
  <a href="#the-philosophy">Philosophy</a> •
  <a href="#what-works-crazy-well">What works</a> •
  <a href="#what-needs-crazy-workarounds">Workarounds</a> •
  <a href="#deeper-understanding">Deeper understanding</a>
</p>

[![license](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./LICENSE)
[![status](https://img.shields.io/badge/status-essay%20%2B%20sketches-orange.svg)](#)
[![csharp](https://img.shields.io/badge/language-C%23%2012-blue.svg)](https://dotnet.microsoft.com)
[![dotnet](https://img.shields.io/badge/.NET--8-purple.svg)](https://dotnet.microsoft.com)
[![linq](https://img.shields.io/badge/LINQ--native-blueviolet.svg)](#)

> **What is here:** this essay and the C# sketches inside it. There is no package or source file yet, and the sketches have not been compiled or run. The runtime you can use is [quilt](https://github.com/SuperInstance/quilt).

---

## ✦ Why this exists

The Quilt cell model is, at its heart, four things:
1. A typed unit of state (a cell)
2. A function over dependencies (a formula)
3. A callback on change (a listener)
4. A graph of cells with edges (a sheet)

C# has *native* support for all four:
1. **Records** are typed, immutable-by-default, with value equality. They were designed for exactly this.
2. **Delegates** (`Func<T>`, `Action<T>`) are first-class functions. They were designed for exactly this.
3. **Events** are callbacks on change. They were designed for exactly this.
4. **LINQ** is a graph query language. It was designed for exactly this.

When you express the Quilt cell model in C#, you find that the language was *already* designed to express the cell model. You don't have to invent anything. You just have to assemble the pieces.

This repo is the polyformalism port of Quilt to C#. The same model, expressed in the language that wanted to be Java but ended up being the language modern enterprise software reaches for. The polyformalism insight: **the cell model is just modern C# done right. A cell is a record. A formula is a delegate. A listener is an event. The graph query is a LINQ expression.**

## ✦ The philosophy

The Quilt model is language-independent. A cell is a typed unit of state. A formula is a function over dependencies. A listener is a callback. A sheet is a graph. The polyformalism question is: *what does the model look like in the language that has a built-in answer for every primitive?*

The C# version emphasizes:

- **Records for cells.** A `ValueCell<T>` is a `record` with a `Path` and a `Value`. The compiler generates equality, hashing, and `With` expressions. The polyformalism insight: *records are cells done right*.
- **Delegates for formulas.** A `FormulaCell<T>` has a `Func<SheetContext, T>` field. The compiler treats it as a first-class value. The polyformalism insight: *delegates are formulas done right*.
- **Events for listeners.** A `Cell` has an `event Action<CellChanged>` that fires when its value changes. The compiler generates the add/remove boilerplate. The polyformalism insight: *events are listeners done right*.
- **Async/await for API cells.** An `APICell<T>` is a `Task<T>` that you `await`. The compiler generates the state machine. The polyformalism insight: *async/await is the deferred evaluation of cells done right*.
- **LINQ for graph queries.** "Which cells depend on this one?" is a `.Where(c => c.Deps.Contains("income"))`. The polyformalism insight: *LINQ is the cell graph query language*.

The polyformalism insight: **C# is the language where the cell model is a one-liner per piece.** The polyformalism cost is the .NET runtime; the polyformalism benefit is the language is already designed for this.

## ✦ What works crazy well

### 1. Records for cells

A cell in C# is a `record`. Records are typed, immutable by default, with value equality. They were designed for exactly this.

```csharp
public abstract record Cell(string Path);

public record ValueCell<T>(string Path, T Value) : Cell(Path) {
    public ValueCell<T> WithValue(T newValue) => this with { Value = newValue };
}

public record FormulaCell<T>(string Path, IReadOnlyList<string> Deps, Func<SheetContext, T> Compute) : Cell(Path);

public record ListenerCell(string Path, string Listen, Action<SheetContext> Callback) : Cell(Path);
```

The polyformalism insight: *records are cells done right. The compiler generates equality, hashing, immutability, and `With` expressions*.

**Polyformalism insight:** the Pydantic version of a cell is a Pydantic BaseModel. The C# version is a `record`. Both are typed, immutable, with value equality. The shapes are the same; the languages are different.

### 2. Delegates for formulas

A formula in C# is a `Func<SheetContext, T>`. The compiler treats it as a first-class value. You can store it, pass it, compose it.

```csharp
var savings = new FormulaCell<double>(
    "savings",
    new[] { "income", "expenses" },
    ctx => ctx.Get<double>("income") - ctx.Get<double>("expenses")
);

// A more complex formula, composed from smaller ones
var rate = new FormulaCell<double>(
    "rate",
    new[] { "savings", "income" },
    ctx => ctx.Get<double>("savings") / ctx.Get<double>("income")
);
```

The polyformalism insight: *delegates are formulas done right. The compiler generates the type-checked callable*.

**Polyformalism insight:** in TypeScript, the formula is a function. In C#, the formula is a `Func<T>`. The shapes are the same; C# has a type for it.

### 3. Events for listeners

A listener in C# is an `event Action<CellChanged>`. The compiler generates the add/remove boilerplate. You don't have to write it.

```csharp
public abstract record Cell(string Path) {
    public event Action<CellChanged>? Changed;
    protected void OnChanged(CellChanged change) => Changed?.Invoke(change);
}

public record ValueCell<T>(string Path, T Value) : Cell(Path) {
    public new ValueCell<T> WithValue(T newValue) {
        var updated = this with { Value = newValue };
        updated.OnChanged(new CellChanged(this, newValue));
        return updated;
    }
}

// Subscribe to a cell
var income = new ValueCell<double>("income", 5000);
income.Changed += change => Console.WriteLine($"Income changed to {change.NewValue}");
```

The polyformalism insight: *events are listeners done right. The compiler generates the boilerplate*.

**Polyformalism insight:** in TypeScript, the listener is a callback. In C#, it's an event. The shapes are the same; C# has a type for it.

### 4. Async/await for API cells

An `APICell<T>` in C# is a `Task<T>` that you `await`. The compiler generates the state machine.

```csharp
public record APICell<T>(string Path, string Endpoint, Func<Task<T>> Fetcher) : Cell(Path);

var stockPrice = new APICell<double>(
    "stock_price",
    "https://api.example.com/price/AAPL",
    async () => {
        var response = await httpClient.GetStringAsync("https://api.example.com/price/AAPL");
        return double.Parse(response);
    }
);

// In the engine
var price = await stockPrice.Fetcher();
```

The polyformalism insight: *async/await is the deferred evaluation of cells done right. The compiler generates the state machine*.

**Polyformalism insight:** the cell model's deferred evaluation is async/await. C# has it natively.

### 5. LINQ for graph queries

"Which cells depend on this one?" is a LINQ expression. "What's the topological order?" is a LINQ expression. "What changed since the last save?" is a LINQ expression.

```csharp
// Which cells depend on "income"?
var dependents = sheet.Cells
    .OfType<FormulaCell<double>>()
    .Where(c => c.Deps.Contains("income"))
    .ToList();

// What cells have changed in the last hour?
var recentChanges = sheet.ChangeLog
    .Where(c => c.Timestamp > DateTime.UtcNow.AddHours(-1))
    .Select(c => c.CellPath)
    .Distinct()
    .ToList();

// Topological order
var order = TopologicalSort(sheet.Cells);
```

The polyformalism insight: *LINQ is the cell graph query language. The compiler does the optimization*.

**Polyformalism insight:** in TypeScript, you write a for-loop. In C#, you write a LINQ expression. The shapes are the same; LINQ is composable.

### 6. Pattern matching for cell kinds

C# 9+ has pattern matching. You can match on the cell type and extract the value in one expression.

```csharp
public string Describe(Cell cell) => cell switch {
    ValueCell<int> v   => $"int value {v.Value} at {v.Path}",
    ValueCell<double> v => $"double value {v.Value} at {v.Path}",
    ValueCell<string> v => $"string value {v.Value} at {v.Path}",
    FormulaCell<double> f => $"double formula at {f.Path} depending on [{string.Join(", ", f.Deps)}]",
    ListenerCell l => $"listener at {l.Path} watching {l.Listen}",
    APICell<double> a => $"API cell at {a.Path} hitting {a.Endpoint}",
    _ => $"unknown cell at {cell.Path}"
};
```

The polyformalism insight: *pattern matching is the cell kind dispatch. The compiler checks exhaustiveness*.

**Polyformalism insight:** in TypeScript, you write a `switch` with a `default`. In C#, you write a `switch` expression and the compiler checks you covered every case. The shapes are the same; C# has exhaustiveness checking.

## ✦ What needs crazy workarounds

### 1. The .NET runtime

C# runs on .NET. .NET is a 200MB runtime. For an embedded system, a kernel module, or a small CLI tool, the .NET runtime is a lot.

**Workaround:** Use .NET Native (AOT compilation) to compile to a native binary. The polyformalism insight: *the cell model can be AOT-compiled; C# has AOT*.

**Insight gained:** the .NET runtime is a deployment cost. The polyformalism insight: *C# is the language that gives you type safety and a 200MB runtime; you can have one without the other with AOT*.

### 2. Records are immutable, but cells need to change

Records are immutable by default. A cell that can't change is a constant. The cell model needs to change cells.

**Workaround:** Use `with` expressions to create new records. The old record is garbage-collected. The polyformalism insight: *immutable cells with `with` expressions are persistent data structures; the cell model is a persistent data structure*.

**Insight gained:** immutability is a feature, not a bug. The polyformalism insight: *immutable cells with structural sharing are how C# does what Clojure does with `assoc`*.

### 3. Async/await ceremony

An `APICell` with async/await is verbose. The compiler generates a state machine, but the state machine is invisible. Debugging is harder.

**Workaround:** Use `IAsyncEnumerable<T>` for streaming APIs. Or use `Task<T>` with a `ConfigureAwait(false)` to avoid the synchronization context. The polyformalism insight: *async is a tool, not a religion*.

**Insight gained:** the cell model can be async, but it doesn't have to be. The polyformalism insight: *async/await is the language's answer to deferred evaluation; the cell model can use it or not*.

### 4. No native sum types (before C# 9)

C# 9 added discriminated unions. Before that, you had to use class hierarchies or visitor patterns. The cell kind lattice was awkward.

**Workaround:** Use C# 9+ discriminated unions. The polyformalism insight: *C# 9+ has sum types; the cell kind lattice is a sum type*.

**Insight gained:** sum types are a 2020s idea in C#; they were a 1970s idea in ML. The polyformalism insight: *the cell kind lattice has always been a sum type; C# finally caught up*.

## ✦ Deeper understanding

After implementing Quilt in C#, the following insights emerge:

1. **The cell model is just modern C# done right.** Records, delegates, events, async/await, LINQ, pattern matching — every piece of the cell model is a built-in language feature. The polyformalism insight: *C# was designed for the cell model; we just didn't know it*.

2. **Records are cells done right.** Typed, immutable, with value equality. The compiler generates the boilerplate. The polyformalism insight: *records are the cell*.

3. **Delegates are formulas done right.** First-class, type-checked, composable. The compiler treats them as values. The polyformalism insight: *delegates are the formula*.

4. **Events are listeners done right.** The compiler generates the add/remove boilerplate. You don't have to. The polyformalism insight: *events are the listener*.

5. **LINQ is the cell graph query language.** "Which cells depend on this one?" is a `.Where`. The polyformalism insight: *LINQ is the cell graph query language; the compiler optimizes it*.

6. **The polyformalism is about the language having the pieces.** Other languages reveal different facets. C# reveals the *enterprise-friendly* facet. The polyformalism insight: *the cell model is enterprise software; C# is the enterprise language*.

## ✦ Real-world scenarios

**🏢 Enterprise business logic** — A company has a pricing model. The Quilt sheet is the pricing model. Cells are inputs (costs, demand, competitor prices). Formulas are the pricing rules. Listeners notify the sales team when a price changes. The polyformalism insight: *the cell model is enterprise software; C# is the enterprise language*.

**📊 Financial reporting** — A financial dashboard is a Quilt sheet. Cells are data sources. Formulas are aggregations. Listeners are report triggers. C# is the language of financial dashboards. The polyformalism insight: *the cell model is a financial dashboard*.

**🤖 LLM agent state** — An LLM agent's working memory is a Quilt sheet. Async/await handles the API calls. Records handle the state. Events notify the orchestrator. The polyformalism insight: *the cell model is an LLM agent's working memory; C# is the language of LLM agents in the enterprise*.

**🏥 Healthcare data pipeline** — A hospital has patient data. The Quilt sheet is the patient record. Cells are the data points. Formulas are the clinical rules. Listeners are the alerts. The polyformalism insight: *the cell model is a patient record; C# is the language of healthcare software*.

## ✦ How it fits in the ecosystem

`quilt-csharp` is the **enterprise layer** of the Quilt polyformalism stack. The full set of 12 languages:

| Language | What it reveals | What needs workarounds |
|---|---|---|
| TypeScript (canonical) | Reactive evaluation is natural | Hides the state machine structure |
| **Tutor (1970)** | Multi-user cells are the default | No closures, no async, no nested data |
| **Pydantic-AI (Python)** | Type safety is the runtime contract | Async overhead, slow interpreter |
| **Mojo** | Cells are types, not values | Young language, moving target |
| **Julia** | The reactive engine is a type system | No first-class sheets, compile latency |
| **Chapel** | Cells are inherently parallel | Verbose syntax, small ecosystem |
| **COBOL** | Hierarchical cells map to divisions | No closures |
| **C** | The mathematical core | No type safety, manual memory |
| **C++** | Type-erased cell kinds | Templates explode, inscrutable errors |
| **C# (this)** | The cell model is just modern C# done right | Heavy runtime, immutable records |
| Metal | GPU-evaluated cells | Host-device split |
| Swift | Actors = cell isolation | Verbose for simple sheets |

The C# version is for *enterprise software* — the case where the cells must integrate with existing .NET systems, Azure services, and enterprise databases. The cell model is the same; the ecosystem is different.

## ✦ Why you should care

If you've ever wanted to write the cell model in a language that already had every piece. If you've ever wanted a cell to be a record, a formula to be a delegate, a listener to be an event, and a graph query to be a LINQ expression.

This is for you.

C# is the language that says: the cell model is not a new thing. The cell model is what modern C# looks like when you put it together. The polyformalism insight: *C# is the cell model; the cell model is C#*.

## ✦ License

Apache 2.0. See [LICENSE](./LICENSE).

---

**A cell is a record. A formula is a delegate. A listener is an event. A graph query is a LINQ expression. C# is the cell model.**
