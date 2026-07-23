# PRD.md — Columa: Columnar Semantic Programming Language

**Version**: 1.0  
**Date**: 2026-07-23  
**Status**: Technical Specification (Ready for Development)  
**Author**: Columa Core Team

---

## 1. EXECUTIVE SUMMARY

Columa adalah bahasa pemrograman domain-spesifik (DSL) yang mengintegrasikan:
- **Columnar architecture** untuk throughput tinggi
- **Semantic type system** untuk reasoning makna
- **GPU acceleration** untuk operasi vector
- **Context algebra** untuk meaning resolution

Columa menyediakan abstraksi tingkat tinggi untuk semantic reasoning pada structured data dengan performa 40-80x lebih cepat daripada Python dan 20-50x lebih cepat daripada Prolog.

**Primary Deliverable**: Compiler, Runtime Engine, Standard Library, dan CLI tooling.

---

## 2. VISION & GOALS

### 2.1 Vision Statement

Columa adalah platform semantic programming yang memungkinkan AI kecil untuk melakukan reasoning cepat pada makna tanpa bergantung pada model besar atau API eksternal.

### 2.2 Primary Goals

1. **Menyediakan bahasa pemrograman untuk representasi dan query semantik yang efisien**
   - Harus mendukung concept, relation, context sebagai first-class citizens
   - Harus bisa compile ke GPU kernels secara otomatis
   - Harus punya type system yang aware akan semantic meaning

2. **Menciptakan columnar engine yang lebih cepat dari Apache Arrow untuk operasi semantic**
   - Query latency: 40-80x lebih cepat dari Python pandas
   - Throughput: >100K semantic queries/second pada 1M rows
   - Memory efficiency: 50-70% lebih efisien daripada Arrow

3. **Integrasikan embedding native sebagai first-class type**
   - Auto-generate vector representation dari semantic properties
   - Support cosine similarity queries
   - Cache embedding results untuk reusability

4. **Mendukung context-aware reasoning**
   - Meaning value bisa berubah berdasarkan context frame
   - Otomatis blend context saat query
   - Support pattern matching pada context states

5. **Operasi offline tanpa dependency eksternal**
   - Tidak perlu API call ke embedding services
   - Tidak perlu internet koneksi untuk reasoning
   - Bisa run di edge devices dengan GPU/CPU

### 2.3 Secondary Goals

1. Menjadi bahasa semantic tercepat untuk small AI systems
2. Support seamless interop dengan Python/Rust ecosystem
3. Provide developer-friendly error messages dan debugging tools
4. Build vibrant community around semantic programming

### 2.4 Non-Goals

- Bukan general-purpose language (no string manipulation, I/O, etc.)
- Bukan replacement untuk SQL atau database engines
- Bukan ML training framework (inference only)
- Bukan knowledge base storage system (no full knowledge graphs)
- Tidak fokus pada natural language processing langsung
- Tidak support distributed computing (single-machine only)

---

## 3. TARGET USERS & USE CASES

### 3.1 Primary User Personas

1. **Researcher (Small AI Systems)**
   - Building semantic search engines
   - Experimenting dengan lightweight reasoning
   - Need fast iteration cycles
   - Fluent dalam Python/Rust

2. **Edge AI Developer**
   - Deploying inference on embedded devices
   - Need sub-millisecond latency
   - Memory-constrained environments
   - No internet connectivity requirement

3. **Semantic Database Engineer**
   - Building columnar storage systems
   - Optimizing for meaning-aware queries
   - Integrating with existing data pipelines
   - Need raw performance

### 3.2 Use Cases

#### UC1: Contextual Recommendation Engine
**Scenario**: Query 1M user profiles untuk find "users similar to X dengan minimum strength 0.7 dalam context Y"

**Current approach**: Python (load data) + embedding API call + compute similarity → 500-1000ms

**Columa approach**: Native columnar query + context blending + GPU similarity → 5-10ms

**Requirement**: Support 1M+ row filtering + relation traversal + vector similarity dalam < 10ms

#### UC2: Semantic Search at Scale
**Scenario**: "Find all people who are happy in comedy context, who also love people who love science"

**Current approach**: Multiple SQL queries + post-processing + embedding re-ranking → 2000-5000ms

**Columa approach**: Single semantic query compiled to GPU kernel sequence → 20-50ms

**Requirement**: Support multi-hop relation traversal + context filtering + semantic aggregation

#### UC3: Real-time Sentiment + Context Analysis
**Scenario**: Stream 10K events/second, extract sentiment + context, store in Columa, query aggregates

**Current approach**: Apache Kafka + Python consumer + periodic recompute → high latency

**Columa approach**: Streaming column insertion + instant query response → <100ms

**Requirement**: Support incremental column updates + lock-free reads during concurrent writes

#### UC4: Lightweight Reasoning Engine
**Scenario**: Execute semantic rules ("if A loves B and B loves C, then A might like C") on 100K entities

**Current approach**: Prolog + SLD resolution → 100-500ms per query

**Columa approach**: Compiled relation traversal pattern → 5-20ms

**Requirement**: Support pattern matching on relations + rule composition

#### UC5: Embedding Generation at Scale

**Scenario**: Generate semantic embeddings untuk 1M entities dari composite properties

**Current approach**: Python loop + embedding API → 10000ms+

**Columa approach**: Batch GPU kernel → 50-100ms

**Requirement**: Support auto-vectorization dari structured properties

---

## 4. FUNCTIONAL REQUIREMENTS

### 4.1 Language Features

#### 4.1.1 Concept Definition
**Requirement**: User dapat mendefinisikan semantic concepts dengan typed properties

```
concept Manusia {
    id: u64
    emosi: f32 @semantic(valence, range=[-1.0, 1.0])
    traits: Vec<f32> @embedding(256)
    nama: String
}
```

**Details**:
- `@semantic` annotation: declares semantic meaning + constraints
- `@embedding` annotation: marks as vector embedding
- String support untuk identifiers only (no full text)
- Support optional properties dengan `Option<T>`
- Support nested concepts dengan `&Concept`

**Acceptance Criteria**:
- [ ] Parser dapat parse concept definitions
- [ ] Type checker dapat validate property types
- [ ] Codegen dapat generate GPU-ready struct layouts
- [ ] Support up to 100 properties per concept
- [ ] Support nested concepts 3 levels deep

#### 4.1.2 Relation Definition
**Requirement**: User dapat mendefinisikan directed, typed relations antar concepts

```
relation sayang(from: Manusia, to: Manusia) {
    strength: f32 @semantic(weight, range=[0.0, 1.0])
    context: Vec<f32> @embedding(32)
    created_at: u64
}
```

**Details**:
- Relations adalah directed edges dalam conceptual graph
- Relations punya properties seperti concepts
- Relations bersifat columnar (stored dalam separate column group)
- Support self-relations
- Support multiple relations antar concept pair

**Acceptance Criteria**:
- [ ] Parser dapat parse relation definitions
- [ ] Relation storage dapat handle 100M+ edges
- [ ] Relation queries dalam <100ms untuk 1M sources
- [ ] Support relation traversal patterns (A→B→C)

#### 4.1.3 Context Definition
**Requirement**: User dapat mendefinisikan semantic frames (contexts) yang mempengaruhi interpretation

```
context PercakapanSerius {
    formality: f32 @semantic(formality, range=[0.0, 1.0])
    topic_vectors: Vec<f32> @embedding(32)
    audience_count: u32
}
```

**Details**:
- Contexts adalah frames yang mengubah meaning interpretation
- Contexts dapat di-compose (context algebra)
- Context blending formula: interpolate semantic values
- Support context hierarchy

**Acceptance Criteria**:
- [ ] Parser dapat parse context definitions
- [ ] Context blending kernel dapat compute dalam <1ms per value
- [ ] Support up to 50 concurrent contexts per query
- [ ] Support context algebra operations

#### 4.1.4 Query Language
**Requirement**: User dapat write semantic queries menggunakan fluent API

```
query find_happy_lovers_in_comedy(person_id: u64) {
    let source = PercakapanSerius;
    let target = PercakapanHumor;
    
    return Manusia
        .filter(|m| m.id == person_id)
        .collect_relations(sayang, strength > 0.7)
        .filter(|m| blur_context(m.emosi, source, target) > 0.5)
}
```

**Details**:
- Method chaining style
- Lazy evaluation (compile entire chain into single kernel)
- Support standard predicates: `==`, `<`, `>`, `<=`, `>=`, `!=`, `&&`, `||`
- Support aggregation: `.count()`, `.sum()`, `.max()`, `.min()`, `.avg()`
- Support grouping: `.group_by(property)`

**Acceptance Criteria**:
- [ ] Parser dapat parse complex query chains
- [ ] Query optimizer dapat merge multiple filters
- [ ] Compiler dapat generate efficient kernel code
- [ ] Support up to 10-level query chains
- [ ] Query execution <100ms untuk 1M rows

#### 4.1.5 Pattern Matching
**Requirement**: Support pattern matching pada semantic values dengan guards

```
match (context, emosi, relation_count) {
    (_, x, _) if x > 0.8 => "very_positive",
    (PercakapanSerius, x, _) if x > 0.5 => "serious_happy",
    (PercakapanHumor, x, _) if x > 0.3 => "amused",
    (_, x, c) if c > 5 => "socially_active",
    _ => "other"
}
```

**Details**:
- Support tuple destructuring
- Support guards dengan boolean expressions
- Match hasil itu expression (bisa assign ke variable)
- Support wildcard `_`

**Acceptance Criteria**:
- [ ] Parser dapat parse match expressions
- [ ] Type checker dapat infer result type
- [ ] Compiler dapat optimize match ke branch table
- [ ] All patterns covered atau error

#### 4.1.6 Type System
**Requirement**: Comprehensive type system dengan semantic awareness

**Supported Types**:
- Primitives: `u8`, `u16`, `u32`, `u64`, `i32`, `i64`, `f32`, `f64`, `bool`
- Collections: `Vec<T>`, `[T; N]` (fixed array)
- Semantic: `embedding<D>`, `semantic<Name>`
- User-defined: `ConceptName`, `RelationName`
- Optional: `Option<T>`
- Reference: `&T` (concept reference)

**Semantic Type Properties**:
```
type SemanticF32 = f32 @semantic(
    meaning: String,           // e.g., "valence"
    range: (f32, f32),        // e.g., (-1.0, 1.0)
    unit: String              // e.g., "valence_units"
)
```

**Acceptance Criteria**:
- [ ] Type checker dapat enforce semantic constraints
- [ ] Type inference bekerja untuk 90% cases
- [ ] Error messages jelas dan actionable
- [ ] Support generic types (future phase)

#### 4.1.7 Annotation System
**Requirement**: Flexible annotation system untuk semantic metadata

```
@semantic(meaning: String, range: (f32, f32))
@embedding(dims: u32, model: String?)
@compressed(codec: String)
@indexed(type: String)
@cached(ttl: u64)
```

**Details**:
- Annotations guide compiler optimizations
- Annotations provide runtime metadata
- Support custom annotations (extension mechanism)

**Acceptance Criteria**:
- [ ] Parser dapat parse all built-in annotations
- [ ] Codegen dapat utilize annotation metadata
- [ ] Support user-defined annotation types

---

### 4.2 Compiler & Codegen Requirements

#### 4.2.1 Semantic Parser
**Input**: Columa source code  
**Output**: Semantic AST

**Components**:
1. Lexer: Tokenize input
2. Parser: Build AST
3. AST structure: Support concepts, relations, contexts, queries, patterns

**Acceptance Criteria**:
- [ ] Parse valid syntax tanpa error
- [ ] Reject invalid syntax dengan clear error
- [ ] Error recovery untuk multiple errors per file
- [ ] Support file size up to 100MB
- [ ] Parse time <1s untuk typical files (100KB)

#### 4.2.2 Type Checker & Semantic Analysis
**Input**: Semantic AST  
**Output**: Type-checked AST dengan resolution info

**Checks**:
1. Concept/relation/context name uniqueness
2. Property type compatibility
3. Query filter predicate types
4. Relation source/target concept compatibility
5. Semantic constraint satisfaction (range checks, etc.)
6. Context compatibility pada blur operations

**Acceptance Criteria**:
- [ ] Detect type errors dengan precise location
- [ ] Reject semantic constraint violations
- [ ] Report undefined concepts/relations/contexts
- [ ] Inference untuk generic types
- [ ] Check time <500ms untuk typical programs

#### 4.2.3 Query Optimizer
**Input**: Type-checked query AST  
**Output**: Optimized execution plan

**Optimizations**:
1. Filter pushdown: Move filters as early as possible
2. Predicate combination: Merge adjacent filters
3. Early termination: Detect when query can short-circuit
4. Column pruning: Load only needed columns
5. Relation reordering: Execute filters in optimal order

**Acceptance Criteria**:
- [ ] Predicate combination mengurangi kernel calls
- [ ] Filter pushdown valid untuk semua cases
- [ ] Column pruning mengurangi memory bandwidth
- [ ] Optimizations preserve query semantics

#### 4.2.4 GPU Kernel Generator
**Input**: Optimized execution plan  
**Output**: GPU kernel code (CUDA/HIP)

**Generated Kernels**:
```
kernel_filter_scalar(column, predicate, output_mask)
kernel_filter_vector(vectors, threshold, metric, output_mask)
kernel_blend_context(values, ctx_from, ctx_to, output)
kernel_gather(column, mask, output)
kernel_relation_join(relation_src, relation_dst, output)
kernel_similarity(vec_a, vec_b, output)
kernel_aggregate(column, mask, op, output)
```

**Details**:
- Generate efficient SIMD-aware kernels
- Support block/thread mapping untuk different array sizes
- Generate host-device synchronization code
- Error handling dan bounds checking

**Acceptance Criteria**:
- [ ] Generated kernels compile tanpa warning
- [ ] Kernel launches sukses pada target GPU
- [ ] Memory transfers optimal
- [ ] Support NVIDIA GPU (CUDA) minimal

#### 4.2.5 Host Code Generator
**Input**: Optimized execution plan  
**Output**: Rust host code

**Generated Code**:
- Struct definitions untuk concepts, relations, contexts
- Buffer allocation dan GPU memory management
- Query execution orchestration
- Result marshalling

**Acceptance Criteria**:
- [ ] Generated code compiles dengan rustc
- [ ] Memory safe (no unsafe blocks dalam generated code)
- [ ] Correct GPU/CPU synchronization
- [ ] Support Rust 1.70+

#### 4.2.6 Linking & Binary Generation
**Input**: GPU kernels + host code  
**Output**: Executable or library

**Process**:
1. Compile CUDA kernels dengan nvcc
2. Compile Rust code ke object files
3. Link GPU objects + Rust objects
4. Generate final binary/shared library

**Acceptance Criteria**:
- [ ] Final binary dapat dijalankan standalone
- [ ] Shared library dapat di-link dari external code
- [ ] Binary size <50MB (tanpa bloat)

---

### 4.3 Runtime & Execution Requirements

#### 4.3.1 Memory Management

**Host Memory Layout**:
```
┌─────────────────────────────────┐
│ Concept Metadata                │
│ - Property names, types         │
│ - Semantic annotations          │
│ - Relation definitions          │
├─────────────────────────────────┤
│ Context Metadata                │
│ - Context definitions           │
│ - Property schemas              │
├─────────────────────────────────┤
│ Runtime State                   │
│ - GPU buffer pointers           │
│ - Buffer sizes & formats        │
│ - Compressed column handles     │
└─────────────────────────────────┘
```

**GPU Memory Layout**:
```
┌──────────────────────────────────────────┐
│ Concept Column Data                      │
│ [Concept1.prop1: column]                 │
│ [Concept1.prop2: column]                 │
│ [Concept2.prop1: column]                 │
├──────────────────────────────────────────┤
│ Relation Column Data                     │
│ [Relation1.from: column]                 │
│ [Relation1.to: column]                   │
│ [Relation1.strength: column]             │
├──────────────────────────────────────────┤
│ Context Column Data                      │
│ [Context1.prop1: column]                 │
│ [Context1.prop2: column]                 │
├──────────────────────────────────────────┤
│ Query Scratch Space                      │
│ [Temporary masks, results]               │
└──────────────────────────────────────────┘
```

**Acceptance Criteria**:
- [ ] Support up to 1GB GPU memory allocation
- [ ] Zero-copy data transfer (pinned memory)
- [ ] Automatic cleanup saat out of scope
- [ ] Memory fragmentation <10%

#### 4.3.2 Column Storage Format

**Scalar Column** (f32, u64, etc.):
```
┌────────────────────────────────────────┐
│ Column Header (32 bytes)               │
│ - Type: u8                             │
│ - Element count: u64                   │
│ - Compression codec: u8                │
│ - Min/max values: 2×f64                │
├────────────────────────────────────────┤
│ Column Data (variable)                 │
│ - Compressed or raw element array      │
│ - Padding to 64-byte alignment         │
└────────────────────────────────────────┘
```

**Vector Column** (Vec<f32>):
```
┌────────────────────────────────────────┐
│ Column Header (32 bytes)               │
│ - Type: u8                             │
│ - Row count: u64                       │
│ - Vector dim: u32                      │
│ - Compression codec: u8                │
├────────────────────────────────────────┤
│ Offsets Array (8 bytes × row_count)    │
├────────────────────────────────────────┤
│ Column Data (variable)                 │
│ - All vectors concatenated             │
│ - Padding to 64-byte alignment         │
└────────────────────────────────────────┘
```

**Relation Column** (edges):
```
┌────────────────────────────────────────┐
│ Column Header (32 bytes)               │
│ - Source concept: String               │
│ - Target concept: String               │
│ - Edge count: u64                      │
├────────────────────────────────────────┤
│ Source IDs (8 bytes × edge_count)      │
├────────────────────────────────────────┤
│ Target IDs (8 bytes × edge_count)      │
├────────────────────────────────────────┤
│ Properties (variable)                  │
│ - Each property as separate column     │
└────────────────────────────────────────┘
```

**Compression Codecs**:
- `None`: Raw data
- `RLE`: Run-length encoding (good untuk constant regions)
- `Delta`: Delta encoding (good untuk monotonic data)
- `Quantize`: 8-bit quantization untuk floats (±5% accuracy)
- `Dictionary`: Dictionary encoding untuk few distinct values

**Acceptance Criteria**:
- [ ] Format dapat store 1B rows per column
- [ ] Load time dari disk <1s per GB
- [ ] Compressed size 30-50% original untuk typical data
- [ ] Decompression pada-the-fly dalam kernels

#### 4.3.3 Query Execution Engine

**Execution Model**: Stream-based columnar processing

**Steps**:
1. **Load**: Transfer column data to GPU
2. **Filter**: Apply predicates, generate mask
3. **Context**: Load context vectors, blend values
4. **Join**: Traverse relations
5. **Aggregate**: If needed, reduce results
6. **Gather**: Extract final rows from mask
7. **Transfer**: Copy results back to host

**Acceptance Criteria**:
- [ ] Single query execution <100ms untuk 1M rows
- [ ] Pipelined execution (overlap compute + transfer)
- [ ] Error recovery tanpa data corruption
- [ ] Support concurrent queries (separate memory pools)

#### 4.3.4 Context Blending Engine

**Blending Algorithm**:
```
blend_value(v_original, ctx_from, ctx_to) {
    // Compute context distance
    delta = cosine_distance(ctx_from, ctx_to)  // 0.0 = same, 2.0 = opposite
    
    // Interpolation factor
    blend_factor = (delta - 1.0).abs()  // 0.0 if opposite, 1.0 if same
    
    // Blend value
    v_blended = v_original * (1.0 - blend_factor * 0.5)
    
    return v_blended
}
```

**Properties**:
- Deterministic (same input always same output)
- Smooth (small context changes produce small value changes)
- Symmetric (blending A→B similar to B→A)

**Acceptance Criteria**:
- [ ] Blending kernel compute time <1ms per 1M values
- [ ] Results consistent across multiple runs
- [ ] Support arbitrary context dimensions

#### 4.3.5 Embedding Encoding

**Encoding Pipeline**:
```
Instance → Extract Properties → Project to Vector → Normalize → Cache
```

**Auto-projection**:
- Scalar properties: Direct scaling to [-1, 1] range
- Vector properties: Pass-through dengan normalization
- Relations: Aggregate related entity embeddings (sum/mean)
- Nested concepts: Recursive encoding

**Example**:
```
Manusia { emosi: 0.8, traits: [0.1, 0.2, ...] } 
  → Extract: {emosi, traits}
  → Project: emosi→[0.8] + traits→[...] = 256-dim
  → Normalize: L2 normalize
  → Result: [0.0032, 0.0078, ...]
```

**Acceptance Criteria**:
- [ ] Encoding batch size 1M dalam <100ms
- [ ] Results L2 normalized (magnitude = 1.0)
- [ ] Support up to 500 properties per concept
- [ ] Deterministic (reproducible embeddings)

#### 4.3.6 Relation Traversal

**Traversal Patterns**:

```
// Single hop
src → dst

// Multi-hop
src → dst → dst2

// With filters
src → (dst where strength > 0.7) → dst2

// Aggregation
src → dst group by property
```

**Algorithm**:
```
traverse(start_mask, relation, filter_fn) {
    // Load relation edges
    edges = load_relation(relation)
    
    // Filter edges by predicate
    valid_edges = filter_fn(edges)
    
    // Gather target IDs
    targets = gather(valid_edges.target_ids, valid_edges.valid_mask)
    
    // Generate result mask
    result_mask = fill(false, num_rows)
    for target in targets {
        result_mask[target] = true
    }
    
    return result_mask
}
```

**Acceptance Criteria**:
- [ ] 1-hop traversal <10ms untuk 1M sources + 100M edges
- [ ] 3-hop traversal <50ms
- [ ] No duplicate results (handle relation multiplicity)
- [ ] Support reverse traversal (dst → src)

#### 4.3.7 Aggregation Operations

**Supported Operations**:
- `count()`: Count non-null rows
- `sum(column)`: Sum values
- `avg(column)`: Average values
- `min(column)`: Minimum value
- `max(column)`: Maximum value
- `group_by(column)`: Partition rows by value

**Acceptance Criteria**:
- [ ] Aggregation <10ms untuk 1M rows
- [ ] Group by <50ms untuk 1K groups
- [ ] Correct handling of null/missing values
- [ ] Support nested aggregations

---

### 4.4 Data I/O Requirements

#### 4.4.1 Serialization Format

**Format**: Custom columnar binary (not Arrow compatible)

**File Structure**:
```
[Magic: 4 bytes] = "COLU"
[Version: 4 bytes] = 1
[Header: variable]
  [Concept count: u32]
  [Concept definitions: ...]
  [Relation count: u32]
  [Relation definitions: ...]
  [Context count: u32]
  [Context definitions: ...]
[Data: variable]
  [Concept data: ...]
  [Relation data: ...]
  [Context data: ...]
[Footer: 32 bytes]
  [Checksum: u64]
  [Offset of header: u64]
  [Offset of data: u64]
  [File size: u64]
```

**Acceptance Criteria**:
- [ ] Write time <1s per GB
- [ ] Read time <500ms per GB
- [ ] File format stable across versions
- [ ] Support incremental writes (append mode)

#### 4.4.2 CSV/JSON Import

**CSV Import**:
- Auto-infer types (u64, f32, Vec<f32>)
- Parse semantic annotations dari header
- Support chunked upload (streaming)

**JSON Import**:
- Support nested JSON → concept nesting
- Auto-vectorize string fields (future: via embedding model)
- Support batch array format

**Acceptance Criteria**:
- [ ] Import 1M rows dalam <5s
- [ ] Type inference accuracy >95%
- [ ] Clear error messages untuk parse failures

#### 4.4.3 Export Capabilities

**Export Formats**:
- Columa binary format
- CSV (flatten vectors)
- JSON
- Parquet (Arrow compatibility)

**Acceptance Criteria**:
- [ ] Export time <2s per GB
- [ ] No data loss (roundtrip fidelity)
- [ ] Support selective column export

---

### 4.5 API & Integration Requirements

#### 4.5.1 CLI Tool

**Commands**:
```
columa compile <input.columa> -o <output.bin>
columa run <program.columa> --data <data.csv>
columa query <program.columa> "query_name(arg1, arg2)"
columa analyze <program.columa>  # type check, optimize
columa version
columa help
```

**Acceptance Criteria**:
- [ ] All commands implement correctly
- [ ] Error messages helpful
- [ ] Support piping input/output
- [ ] Exit codes follow Unix conventions

#### 4.5.2 Library API (Rust)

```rust
// Initialization
let mut db = Database::new();

// Define schema
let manusia = db.define_concept("Manusia", vec![
    Property::new("emosi", Type::F32, Some("valence")),
    Property::new("traits", Type::Vector(256), Some("embedding")),
]);

let sayang = db.define_relation("sayang", &manusia, &manusia);

// Load data
db.load_csv("manusia.csv", &manusia)?;
db.load_csv("sayang.csv", &sayang)?;

// Compile query
let query = db.compile_query("find_happy_lovers_in_comedy")?;

// Execute
let results = query.execute()?;

// Access results
for row in results.iter() {
    println!("{:?}", row);
}
```

**Acceptance Criteria**:
- [ ] API memungkinkan full control atas compilation
- [ ] Ergonomic builder patterns
- [ ] Error handling dengan Result types
- [ ] Thread-safe (Sync + Send traits)

#### 4.5.3 C/C++ FFI

**Bindings**:
```c
typedef struct {
    const char* name;
    uint32_t row_count;
} ColumaConcept;

ColumaDatabase* columa_db_create();
void columa_db_destroy(ColumaDatabase* db);
ColumaStatus columa_query_execute(
    ColumaDatabase* db,
    const char* query,
    ColumaResults* out
);
```

**Acceptance Criteria**:
- [ ] C bindings untuk core operations
- [ ] Memory safety (no dangling pointers)
- [ ] Support C99+ dan C++11+

#### 4.5.4 Python Bindings (PyO3)

```python
import columa

# Define schema
db = columa.Database()
manusia = db.define_concept("Manusia", {
    "emosi": columa.Float32(semantic="valence"),
    "traits": columa.Vector(256),
})

# Load data
db.load_csv("manusia.csv", manusia)

# Query
results = db.query("find_happy_lovers()")
for row in results:
    print(row["emosi"])
```

**Acceptance Criteria**:
- [ ] Python 3.8+ support
- [ ] NumPy array interoperability
- [ ] Pandas DataFrame compatibility
- [ ] Pickleable database state

---

## 5. DETAILED ARCHITECTURE SPECIFICATION

### 5.1 Compiler Architecture

```
Source Code (.columa)
        ↓
    [LEXER]
        ↓
    Token Stream
        ↓
    [PARSER]
        ↓
    Semantic AST
        ↓
    [TYPE CHECKER]
        ↓
    Type-Checked AST
        ↓
    [QUERY OPTIMIZER]
        ↓
    Optimized Execution Plan
        ↓
    ├─→ [GPU CODEGEN] → CUDA Kernels
    │
    └─→ [HOST CODEGEN] → Rust Code
        ↓
    [LINKER]
        ↓
    Executable / Library
```

### 5.2 Runtime Architecture

```
User Query
    ↓
[QUERY EXECUTOR]
    ├─→ Load columns from GPU
    ├─→ Execute filter kernel
    ├─→ Execute context blend kernel
    ├─→ Execute join kernel
    ├─→ Execute aggregation kernel
    ├─→ Gather results
    └─→ Transfer to host
    ↓
Results
```

### 5.3 Memory Hierarchy

```
L1: CPU Cache
  ↑
  ├── GPU Registers (fastest)
  │
L2: Shared Memory (thread block)
  │
L3: Global Memory (GPU VRAM) ← Main working set (1GB+)
  │
L4: Host RAM (CPU) ← Metadata + small working sets
  │
L5: Disk (SSD) ← Persistent storage
  ↑
  └── Network (Internet) [Future] ← Remote embeddings
```

### 5.4 GPU Memory Management

**Strategy**: Pre-allocated buffer pools

```
Pool structure:
┌─────────────────────────────┐
│ Scalar Pool (1GB)           │
│ ├─ Free blocks list          │
│ └─ Allocated blocks list     │
├─────────────────────────────┤
│ Vector Pool (5GB)           │
│ ├─ Free blocks list          │
│ └─ Allocated blocks list     │
├─────────────────────────────┤
│ Scratch Pool (2GB)          │
│ └─ Re-used per query        │
└─────────────────────────────┘
```

**Allocation**:
- First-fit strategy dengan coalescing
- Fragmentation tracking
- Compaction jika fragmentation >30%

**Acceptance Criteria**:
- [ ] Allocation time <1ms per buffer
- [ ] Fragmentation <10%
- [ ] No out-of-memory crashes (graceful error)

---

## 6. DATA MODEL SPECIFICATION

### 6.1 Concept Schema

**Example**: Manusia Concept

```
Concept: Manusia
Properties:
  - id: u64 (primary key, indexed)
  - nama: String
  - emosi: f32 @semantic(valence, range=[-1.0, 1.0])
  - traits: Vec<f32> @embedding(256, model="meaning-v1")
  - bunga: &Hobi (optional, nested reference)
  
Instances: 1,000,000
Memory: ~1.2 GB (GPU)
```

**Storage**:
```
Column: Manusia.id
  Type: u64
  Count: 1,000,000
  Size: 8 MB
  Index: B-tree

Column: Manusia.nama
  Type: String
  Count: 1,000,000
  Size: 50 MB (variable length)
  Index: None

Column: Manusia.emosi
  Type: f32 @semantic
  Count: 1,000,000
  Size: 4 MB
  Index: Range (for range queries)

Column: Manusia.traits
  Type: Vec<f32, 256>
  Count: 1,000,000
  Size: 1,024 MB (1M × 256 × 4 bytes)
  Index: Faiss (for similarity search)

Column: Manusia.bunga
  Type: &Hobi (reference)
  Count: 1,000,000
  Size: 8 MB (1 reference per row, most null)
  Index: Hash (for existence check)
```

### 6.2 Relation Schema

**Example**: sayang Relation

```
Relation: sayang
From: Manusia
To: Manusia
Properties:
  - strength: f32 @semantic(weight, range=[0.0, 1.0])
  - context: Vec<f32> @embedding(32)
  - created_at: u64

Edges: 100,000,000
Memory: ~1.5 GB (GPU)
```

**Storage**:
```
Column: sayang.from
  Type: u64 (Manusia.id)
  Count: 100,000,000
  Size: 800 MB

Column: sayang.to
  Type: u64 (Manusia.id)
  Count: 100,000,000
  Size: 800 MB

Column: sayang.strength
  Type: f32 @semantic
  Count: 100,000,000
  Size: 400 MB

Column: sayang.context
  Type: Vec<f32, 32>
  Count: 100,000,000
  Size: 12.8 GB ← Largest
  Compression: Quantize to i8 → 3.2 GB
  Index: None (not queryable directly)
```

**Total Storage with Compression**: ~1.5 GB

### 6.3 Context Schema

**Example**: PercakapanSerius Context

```
Context: PercakapanSerius
Properties:
  - formality: f32 @semantic(formality, range=[0.0, 1.0])
  - topic: Vec<f32> @embedding(32, model="topic-v1")
  - audience_count: u32
  - is_heated: bool

Instances: 1 (singleton) or 10,000+ (per conversation)
Memory: ~1-100 KB
```

**Storage** (if per-conversation):
```
Column: PercakapanSerius.formality
  Type: f32
  Count: 10,000
  Size: 40 KB

Column: PercakapanSerius.topic
  Type: Vec<f32, 32>
  Count: 10,000
  Size: 1.28 MB
  Total: ~1.3 MB
```

---

## 7. PERFORMANCE SPECIFICATION

### 7.1 Query Latency Targets

| Operation | Target | Baseline (Python) | Speedup |
|-----------|--------|-------------------|---------|
| Point lookup (id=X) | 0.1ms | 10ms | 100× |
| Range filter (col > X) | 1ms | 40ms | 40× |
| Vector similarity (top 10) | 10ms | 100ms | 10× |
| Relation traversal (1-hop) | 5ms | 200ms | 40× |
| Relation traversal (3-hop) | 20ms | 500ms | 25× |
| Context blending | 1ms | 50ms | 50× |
| Aggregation (COUNT/SUM) | 2ms | 100ms | 50× |
| GROUP BY (10K groups) | 50ms | 1000ms | 20× |

**Test Setup**:
- Data: 1M rows per concept, 100M edges per relation
- Hardware: NVIDIA RTX 4090, AMD Ryzen 9
- Baseline: Python pandas + NumPy (optimized)

### 7.2 Memory Efficiency Targets

| Metric | Target | Arrow | Improvement |
|--------|--------|-------|-------------|
| f32 column | 4 bytes/row | 4 bytes/row | Same |
| Vec<f32, 256> | 800 bytes/row | 800 bytes/row | Same |
| Compression ratio (i8 quantize) | 75% | N/A | Smaller |
| Index overhead | 10% | 20% | 2× |
| Total memory per 1M rows | 1.2 GB | 1.5 GB | 20% |

### 7.3 Throughput Targets

| Operation | Target | Notes |
|-----------|--------|-------|
| Queries/sec (typical) | 100,000 | On 1M dataset, simple filters |
| Rows/sec (scan) | 1 billion | Full column scan with filter |
| Embedding generation | 10M/sec | Batch vectorization |

### 7.4 Compilation Time Targets

| Stage | Target |
|-------|--------|
| Lexing & Parsing | <100ms |
| Type Checking | <200ms |
| Query Optimization | <100ms |
| Codegen (CUDA) | <500ms |
| CUDA Compilation | <3000ms |
| Linking | <500ms |
| **Total** | **<5s** |

### 7.5 Start-up Time Targets

| Component | Target |
|-----------|--------|
| Program initialization | <100ms |
| GPU context creation | <500ms |
| Load dataset (1GB) | <1s |
| **Total** | **<2s** |

---

## 8. SECURITY & RELIABILITY SPECIFICATION

### 8.1 Memory Safety

**Requirements**:
- No unsafe code dalam host compiler-generated code
- All GPU memory operations bounds-checked
- Buffer overflow protection (stack canaries)
- Null pointer dereference prevention

**Acceptance Criteria**:
- [ ] MIRI static analysis passes
- [ ] AddressSanitizer detects no errors
- [ ] No segfaults on invalid input
- [ ] Graceful error handling untuk OOM

### 8.2 Type Safety

**Requirements**:
- All type violations detected at compile-time
- No uninitialized memory access
- Semantic constraint violations detected
- Range checks enforced

**Acceptance Criteria**:
- [ ] Rustc compiles with no warnings
- [ ] Type checker rejects invalid programs
- [ ] Semantic constraints enforced
- [ ] Clear error messages

### 8.3 Data Integrity

**Requirements**:
- Checksum verification pada load
- Corruption detection
- Transaction-like semantics untuk writes (future)
- Atomic updates

**Acceptance Criteria**:
- [ ] Corrupted files detected pada load
- [ ] Partial writes handled gracefully
- [ ] Consistency maintained after crash
- [ ] Version compatibility checks

### 8.4 Error Handling

**Strategy**:
- No panics dalam release build
- All errors returned as Result<T, E>
- Clear error messages dengan context
- Suggestions untuk common mistakes

**Error Categories**:
```
FileNotFound
TypeMismatch
CompilationError
RuntimeError
OutOfMemory
GPUError
InvalidInput
```

**Acceptance Criteria**:
- [ ] All errors have recovery path
- [ ] Error messages include fix suggestions
- [ ] Stack traces in debug mode
- [ ] Structured error logging (JSON)

### 8.5 Reliability Targets

| Metric | Target |
|--------|--------|
| Mean Time Between Failure (MTBF) | >1000 hours |
| Data loss incidents | 0 |
| Unrecovered crashes | 0 |
| Correctness (query results) | 100% |

---

## 9. TESTING SPECIFICATION

### 9.1 Unit Tests

**Lexer Tests**: 50+ test cases
- Valid tokens
- Invalid tokens
- Edge cases (empty input, EOF)
- Unicode handling

**Parser Tests**: 100+ test cases
- Valid syntax
- Invalid syntax
- Operator precedence
- Nested structures

**Type Checker Tests**: 150+ test cases

- Type compatibility
- Semantic constraints
- Error detection
- Type inference

**Codegen Tests**: 100+ test cases
- Kernel generation
- Correct CUDA syntax
- Host code generation

**Runtime Tests**: 200+ test cases
- Column operations
- Relation traversal
- Context blending
- Aggregations

### 9.2 Integration Tests

**End-to-End Tests**: 50+ scenarios
- Compile → Execute → Verify results
- Various data sizes (1K to 1M rows)
- Different query patterns
- Error scenarios

**Performance Tests**: 20+ benchmarks
- Latency measurements
- Throughput measurements
- Memory usage tracking
- Scaling characteristics

### 9.3 Regression Tests

**Version Compatibility**: 
- Test loading old file formats
- Test query compatibility
- Test API backwards compatibility

### 9.4 Fuzzing

**Targets**:
- Lexer/Parser (coverage-guided)
- Query executor (stress testing)
- Type checker

**Acceptance Criteria**:
- [ ] No crashes on random input
- [ ] No memory leaks
- [ ] No incorrect results

---

## 10. DEPLOYMENT SPECIFICATION

### 10.1 Distribution Artifacts

**Binary Releases**:
```
columa-linux-x86_64.tar.gz (~30MB)
columa-macos-arm64.tar.gz (~30MB)
columa-windows-x86_64.zip (~35MB)
```

**Library Packages**:
```
crates.io: columa (Rust)
PyPI: columa (Python)
npm: columa (Node.js bindings, future)
conan: columa/1.0 (C++)
```

**Docker Image**:
```
docker.io/columa/columa:latest
- Base: Ubuntu 22.04 LTS
- CUDA: 12.2
- Size: <2GB
```

### 10.2 Installation Methods

**Linux Package Manager** (APT, YUM):
```bash
apt install columa-dev  # Headers + libs
apt install columa-cli  # CLI tool
```

**Rust**:
```bash
cargo add columa
```

**Python**:
```bash
pip install columa
```

**Manual**:
- Download binary
- Add to PATH
- Verify: `columa --version`

### 10.3 System Requirements

**Minimum**:
- CPU: x86-64 or ARM (Apple Silicon)
- RAM: 4GB
- GPU: NVIDIA GPU dengan Compute Capability 6.0+ (optional, CPU fallback)
- OS: Linux/macOS/Windows 10+

**Recommended**:
- CPU: 8+ cores
- RAM: 16GB+
- GPU: NVIDIA RTX 3060 or better
- SSD: Fast NVMe drive
- OS: Ubuntu 22.04 LTS, macOS 12+, Windows 11

**GPU Support**:
- NVIDIA: CUDA 12.0+ (primary)
- AMD: HIP (future)
- Intel: oneAPI (future)
- Apple: Metal (future)

---

## 11. SUCCESS METRICS

### 11.1 Performance Metrics

**Primary KPI**:
- Query latency: Achieve 40-80× speedup vs Python
- Memory efficiency: Achieve 50-70% efficiency improvement vs Arrow
- Reasoning speed: Achieve 20-50× speedup vs Prolog

**Measurement Method**:

- Benchmark suite (20+ workloads)
- Automated regression testing
- Comparison against baseline (Python + NumPy + scikit-learn)

**Acceptance**:
- [ ] 5/5 speedup targets achieved
- [ ] Benchmarks reproducible
- [ ] Performance stable across versions

### 11.2 Functionality Metrics

**Language Completeness**:
- [ ] All 7 language features implemented (concept, relation, context, etc.)
- [ ] All query operations working (filter, join, aggregate, etc.)
- [ ] All type system features working
- [ ] Error handling comprehensive

**Compiler Correctness**:
- [ ] 100% of valid programs compile
- [ ] 100% of invalid programs rejected with clear errors
- [ ] Type safety maintained
- [ ] Semantics preserved through compilation

**Runtime Correctness**:
- [ ] Query results 100% correct
- [ ] No data corruption
- [ ] Memory safe
- [ ] Deterministic (reproducible results)

### 11.3 Quality Metrics

**Code Quality**:
- [ ] Test coverage: >90%
- [ ] No unsafe code in release build
- [ ] Clippy warnings: 0
- [ ] Documentation: 100% of public API

**Performance**:
- [ ] Queries <100ms untuk 1M rows
- [ ] Memory <2GB untuk 1M rows
- [ ] Startup <2s

**Reliability**:
- [ ] MTBF >1000 hours
- [ ] 0 unrecovered crashes
- [ ] 0 data loss incidents

### 11.4 Community & Adoption Metrics

**Developer Experience**:
- [ ] Setup time <10 minutes
- [ ] First query <1 hour tutorial
- [ ] Documentation completeness
- [ ] Community engagement

**Adoption Targets** (Year 1):
- [ ] 1000+ GitHub stars
- [ ] 100+ downloads/month
- [ ] 10+ community projects
- [ ] 2+ academic publications

---

## 12. CONSTRAINTS & ASSUMPTIONS

### 12.1 Constraints

**Technical**:
- Single-machine only (no distributed computing)
- NVIDIA GPU required untuk performance (CPU fallback possible but slow)
- No remote code execution security features needed
- English-only documentation initially

**Scope**:
- No ML training support
- No natural language processing
- No knowledge graph storage (just reasoning on existing data)
- No transaction support initially

**Time**:
- Phase 1 (MVP): 3 months
- Phase 2-5: 6 months additional

**Resource**:
- 3-4 person team
- Budget untuk GPU hardware + cloud infra

### 12.2 Assumptions

**User**:
- Users comfortable dengan programming languages (Rust/Python level)
- Users have GPU access (or willing to buy)
- Users understand columnar data model
- Users OK dengan compile-time query compilation

**Technical**:
- CUDA 12.0+ stable on target systems
- Rust 1.70+ toolchain widely available
- No breaking NVIDIA API changes
- Arrow format stable (for future interop)

**Market**:
- Small AI systems market exists and growing
- Developers tired dengan Python slowness
- Edge AI is viable product category
- Willingness to adopt new language for 50× speedup

---

## 13. GLOSSARY & TERMINOLOGY

| Term | Definition |
|------|------------|
| **Concept** | First-class semantic entity type with properties |
| **Relation** | Directed edge type between two concepts with properties |
| **Context** | Semantic frame that affects meaning interpretation |
| **Blending** | Process of interpolating meaning values based on context change |
| **Semantic Query** | Query that understands meaning, not just data |
| **Columnar** | Storage format organized by column (not row) |
| **Kernel** | GPU function for parallel computation |
| **Embedding** | Vector representation of semantic meaning |
| **Traversal** | Following relation edges (graph traversal) |
| **Mask** | Boolean array marking selected rows |
| **Codegen** | Automatic code generation (from semantic AST to GPU kernels) |
| **Type Safety** | Guarantee that all operations are type-correct |
| **Zero-Copy** | Data transfer without duplication |
| **SIMD** | Single Instruction Multiple Data (vectorization) |

---

## 14. FUTURE WORK (Out of Scope for v1.0)

- Distributed computing (multi-GPU, multi-machine)
- Incremental queries (continuous/streaming updates)
- ML training support
- Advanced pattern matching (regex, fuzzy matching)
- Remote embeddings (API integration)
- Knowledge base storage
- Transaction support
- Horizontal scaling
- Multi-language support (non-English docs)
- IDE plugins

---

## 15. APPENDIX: EXAMPLE PROGRAMS

### Example 1: Simple Query

```columa
concept Person {
    id: u64
    happiness: f32 @semantic(valence, range=[-1.0, 1.0])
}

query happy_people() {
    return Person.filter(|p| p.happiness > 0.5)
}
```

### Example 2: Relations & Context

```columa
concept Person {
    id: u64
    mood: f32 @semantic(valence, range=[-1.0, 1.0])
}

relation loves(from: Person, to: Person) {
    strength: f32 @semantic(weight, range=[0.0, 1.0])
}

context Party {
    energy: f32 @semantic(energy, range=[0.0, 1.0])
}

query lovers_happy_at_party() {
    let party = load_context(Party);
    let sad_context = Vector::from_values([-0.8]);
    
    return Person
        .filter(|p| p.mood < -0.5)  // sad people
        .collect_relations(loves, strength > 0.8)  // who are loved
        .filter(|p| blur_context(p.mood, sad_context, party) > 0.0)  // but happy at party
}
```

### Example 3: Aggregation

```columa
query lover_statistics() {
    return Person
        .group_by(|p| p.id)
        .aggregate(|group| {
            count: group.count(),
            avg_strength: group.relations(loves).avg(),
            happiest: group.max(mood)
        })
}
```

---

**END OF PRD**

This PRD is the single source of truth for Columa development. Any changes require PRD update and team review.
