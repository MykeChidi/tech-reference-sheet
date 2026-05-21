# The Ultimate Comprehensive Technology & Computer Science Reference

**A comprehensive reference with 1000+ programming and technology terms in tabular format.**

---

## Table of Contents

* [Fundamentals](#programming-fundamentals)
* [Languages](#programming-languages)
* [Web Frontend](#web-development---frontend)
* [Databases](#databases)
* [Data Structures](#data-structures)
* [Algorithms](#algorithms)
* [ML & AI](#machine-learning--ai)
* [Cloud & DevOps](#cloud-computing--devops)
* [Networking](#networking)
* [Security](#security--cryptography)
* [Architecture](#software-architecture--design)
* [Dev Methodologies](#development-methodologies--practices)
* [OS & Systems](#operating-systems--systems)
* [Compilers](#compilers--language-design)
* [Testing & QA](#testing--quality-assurance)
* [Performance](#performance--optimization)
* [Formal Methods](#formal-methods--verification)
* [Graphics & Rendering](#graphics--rendering)
* [Data Engineering](#data-engineering--big-data)
* [BI & Analytics](#business-intelligence--analytics)
* [Distributed Systems](#distributed-systems)
* [Type Theory](#type-theory--category-theory)
* [Robotics](#robotics--automation)
* [Quant Finance](#quantitative-finance--trading)
* [Emerging Tech](#specialized--emerging-technologies)
* [GIS](#geospatial-information-systems-gis)
* [Bioinformatics](#bioinformatics--computational-biology)
* [SysAdmin & IT Ops](#systems-administration--it-operations)
* [Hardware & Architecture](#hardware--computer-architecture)
* [Network Protocols](#network-protocols)
* [Storage](#storage--persistence)

---

## Programming Fundamentals

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Bitwise Operation** | Operating on individual bits | Binary manipulation | Bit-by-bit operation | Flags, optimization | AND, OR, XOR, NOT, shift |
| **Boolean** | True/false logical value | Yes or no | Truth value | Conditions | Two-valued logic |
| **Break** | Immediately exiting a loop | Stopping early | Exit door | Early termination | Skips remaining iterations |
| **Callback** | Function passed as argument to be called later | Phone number to call when ready | Deferred call | Event handlers, async | Inverts control |
| **Closure** | Function capturing variables from surrounding scope | Recording context for later | Sealed envelope | Callbacks, factories | Maintains outer variable reference |
| **Code Style** | Conventions for writing readable code | Consistent formatting | Uniform appearance | Team consistency | Enforced by linters |
| **Comments** | Explanatory text ignored by the compiler | Notes for humans | Margin notes | Documentation | Single-line vs block |
| **Conditional** | Code executing based on a condition | Branching path | Fork in road | Decision logic | if/else, switch |
| **Constant** | Value that cannot be modified after initialization | Locked container | Sealed box | Configuration values | Immutable after assignment |
| **Continue** | Skipping to next iteration | Skip current item | Skip to next | Conditional skipping | Executes increment/condition |
| **Control Flow** | Statements determining the execution path | Decision tree | Flowchart | All programs | Determines which code runs |
| **Data Type** | Classification specifying what values a variable holds | Category of information | File folder label | Type systems | Determines operations and memory |
| **Dereferencing** | Accessing the value pointed to by a pointer | Fetching the actual value stored at a given memory address | Following a signpost to the destination it points at | Pointer access | Opposite of taking an address |
| **DRY (Don't Repeat Yourself)** | Avoid code duplication | One source of truth | Write once, use everywhere | Code organization | Reduces bugs and maintenance |
| **Function/Method** | Reusable code block performing a specific task | Recipe or procedure | Reusable step | Code organization | Takes parameters, returns value |
| **Higher-Order Function** | Function taking or returning other functions | Recipe for recipes | Function factory | Callbacks, map/filter | Enables functional programming |
| **KISS (Keep It Simple)** | Prefer simplicity over complexity | Simple is best | Simplicity rule | Design principle | Simpler code is easier to maintain |
| **Lambda/Anonymous Function** | Unnamed function defined inline | Disposable function | Sticky-note function | Callbacks, sorting | Usually single expression |
| **Loop** | Repeatedly executing a code block | Repeating action | Circular path | Iteration | for, while, do-while |
| **Magic Number** | Unexplained numeric constant in code | Mysterious number | Number with no name | Code smell | Extract to named constant |
| **Memory Address** | The unique number labeling a specific byte in RAM | The unique number that labels a specific byte in RAM | Street address for a memory location | Low-level programming | Base unit of memory |
| **Naming Convention** | Rules for variable/function names | Consistent naming patterns | Labeling system | Code clarity | camelCase, snake_case |
| **Null/None/Undefined** | Absence of value | Nothing here | Empty slot | Default uninitialized state | Common bug source |
| **Operator** | Symbol performing an operation | Arithmetic/logic symbol | Operation symbol | Calculations | Unary, binary, ternary |
| **Optional Type** | Type explicitly marking values that may be absent | Maybe there is a value | Sealed envelope | Safe null handling | Rust Option, Java Optional |
| **Parameter** | Named input to a function | Recipe ingredient | Input slot | Function definition | Formal parameter vs argument |
| **Pointer** | Variable storing a memory address | Directions to a house | Address card | C/C++ | Risk of invalid access |
| **Primitive Type** | Basic built-in types (int, float, bool, char) | Fundamental building blocks | LEGO bricks | All languages | Cannot be decomposed |
| **Recursion** | Function calling itself with a base case | Russian nesting dolls | Self-similar decomposition | Tree traversal, backtracking | Needs base case to terminate |
| **Reference** | Alias to another variable | Different name for the same thing | Nickname | Function parameters | Cannot change referent |
| **Reference Type** | Type referring to memory location of object | Forwarding address | Mail-forwarding address | Objects, arrays | Can be null/None |
| **Regular Expression** | Pattern matching for text search and replacement | Text search formula | Pattern search formula | Validation, extraction | Complex but powerful |
| **Return Value** | Result produced by a function | Recipe output | Output | Result consumption | May be void/None |
| **Scope** | Visibility and lifetime of variables | Who can see this variable | Room walls | Variable access | Global, local, block |
| **String** | Sequence of characters | Text | Word or sentence | Text processing | Often immutable |
| **Try-Catch** | Error handling with recovery code | Safety net | Error catcher | Exception handling | May include finally block |
| **Type Casting** | Converting value from one type to another | Changing data format | Format converter | Type conversion | May lose precision |
| **Variable** | Named storage location holding a value | A labeled box holding information | Labeled container | All programs | Must be declared in typed languages |
| **YAGNI (You Aren't Gonna Need It)** | Don't implement features until needed | Don't build for hypotheticals | Present focus | Agile practice | Avoids wasted effort |

---

## Programming Languages

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Bash/Shell** | Command interpreter and scripting language | System command automation | Script automation | System administration | Simple but powerful |
| **C** | Low-level compiled language with minimal abstraction | The portable assembly language | Bare metal | Systems, embedded, OS kernels | Unsafe but fast |
| **C#** | Managed statically typed language, similar to Java | Microsoft's Java | Familiar syntax | Game dev (Unity), enterprise | Excellent tooling |
| **C++** | Compiled, statically typed, with low-level access | Powerful but dangerous | Formula race car | Systems, performance-critical | Steep learning curve |
| **Clojure** | Functional Lisp on JVM with immutable data | Practical Lisp | Data transformation | Data processing, concurrency | Excellent concurrency model |
| **Elixir** | Functional language on Erlang VM with pattern matching | Productive Erlang | Pattern matching language | Distributed systems, web | Great for concurrency |
| **Go** | Compiled, statically typed, simple, concurrent | Simple and fast | Practical language | Microservices, DevOps tools | Growing ecosystem |
| **Haskell** | Pure functional, lazy evaluation, strong typing | Mathematical functions | Math-like language | Theoretical, research | Steep learning curve |
| **Java** | Compiled to bytecode, JVM-based, statically typed | Write once, run anywhere | Platform-portable language | Enterprise, Android | Verbose but safe |
| **JavaScript** | Dynamic interpreted language for browser and server | Language of the web | Browser automation | Web development, Node.js | Flexible with quirks |
| **Julia** | High-performance computing language | Python for science | Speed and readability | Scientific computing, ML | Growing community |
| **Kotlin** | JVM language, more concise than Java | Better Java | Simplified Java | Android (primary) | Fully interoperable with Java |
| **Lisp/Scheme** | Functional language where code is data | Code and data unified | Parentheses everywhere | Symbolic computation, AI | Beautiful but different |
| **MATLAB** | Numerical computing with interactive environment | Numerical workbench | Matrix manipulation | Scientific computing, engineering | Expensive license |
| **Perl** | Text processing language, flexible | There Is More Than One Way To Do It | Swiss Army chainsaw | Text processing | Complex syntax |
| **PHP** | Server-side scripting, dynamic | The original web language | Simple web scripting | Web development | Often criticized but ubiquitous |
| **Python** | Interpreted language prioritizing readability | Easy-to-read Swiss Army knife | English-like code | Data science, automation, scripting | Slow but productive |
| **R** | Statistical computing language | Statistician's language | Statistical workbench | Data analysis, statistics | Rich statistical libraries |
| **Ruby** | Dynamic, readable, high-level | Prioritizes joy and productivity | English-like dynamic | Web (Rails), scripting | Metaprogramming is powerful |
| **Rust** | Compiled, statically typed, memory-safe without GC | Safe systems language | Safety-focused | Systems, performance-critical, safety | Strict but rewarding compiler |
| **Scala** | JVM language, functional and OO hybrid | Java with functional features | Hybrid approach | Big data (Spark), enterprise | Complex syntax |
| **Solidity** | Smart contract language for Ethereum | Blockchain scripting | Immutable code | Smart contracts, DeFi | Security-critical |
| **SQL** | Declarative language for database queries | Ask for what you want | Data query language | Databases, analytics | Required in most jobs |
| **Swift** | Modern compiled type-safe Apple language | Modern Objective-C replacement | Modern syntax | iOS, macOS | Great tooling |
| **TypeScript** | Superset of JavaScript adding static types | JavaScript with a safety net | JavaScript plus types | Web development | Compiles to JavaScript |

---

## Web Development - Frontend

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Accessibility (a11y)** | Designing for people with disabilities | Building for everyone | Accessible to all | Public websites | Legal and ethical requirement |
| **Angular** | Full-featured opinionated framework | Enterprise framework | Heavy MVC | Large applications | Steep learning curve |
| **ARIA** | Attributes improving accessibility for screen readers | Accessibility metadata | Hidden labels | Dynamic content | Supplements HTML semantics |
| **Axios** | HTTP client library with interceptors | HTTP helper | Request library | Promise-based HTTP | Better error handling than Fetch |
| **Babel** | JavaScript transpiler converting ES6+ to ES5 | Code translator | Code converter | Browser compatibility | Huge ecosystem |
| **Bootstrap** | Popular CSS framework with components | Component library | Ready-made components | Rapid prototyping | Large but feature-rich |
| **Bundler** | Tool combining multiple JavaScript files | File combiner | Module assembler | Build process | Webpack, Vite, Parcel |
| **Canvas API** | HTML element for drawing 2D graphics | Pixel drawing surface | Whiteboard | Games, visualizations | Lower-level than SVG |
| **Code Splitting** | Breaking JavaScript into chunks loaded on demand | Code division | On-demand chunk loading | Performance optimization | Improves initial load time |
| **Content Security Policy** | HTTP header restricting allowed script sources | Script whitelist | Trusted source list | XSS prevention | Nonce or hash for inline scripts |
| **Cookies** | Small data sent with requests to same domain | Session tracking | Persistent ID token | Session management | Sent with every request |
| **CSS Animations** | Smooth transitions between states over time | Moving elements smoothly | Changing over time | Loading states, hover effects | Prefer transform and opacity |
| **CSS Flexbox** | One-dimensional flexible layout system | Flexible rows/columns | Flexible container | Modern layouts | Replaces floats |
| **CSS Grid** | Two-dimensional layout system | Grid positioning | 2D grid | Complex layouts | Powerful and precise |
| **CSS Media Queries** | Applying styles based on device characteristics | Conditional styling | Responsive conditions | Responsive design | Foundation of responsive web |
| **CSS Position** | Positioning scheme (static, relative, absolute, fixed) | Placement rules | Element positioning | Overlays, sticky headers | Determines stacking context |
| **CSS Selectors** | Patterns for targeting HTML elements | Element targeting patterns | Highlight rules | Styling | Specificity determines precedence |
| **CSS Transitions** | Smooth change from one property value to another | Property interpolation | Smooth change | Hover effects | Simpler than animations |
| **DOM (Document Object Model)** | JavaScript-accessible tree of HTML | Live blueprint of page | Page structure tree | All dynamic interactions | Can be modified at runtime |
| **Fetch API** | Modern HTTP requests from JavaScript | HTTP requests in JS | Network call | AJAX, API integration | Promise-based |
| **Hot Module Replacement** | Replacing modules without page reload | Live refresh | Module updating | Development speed | Preserves application state |
| **HTML5** | Latest HTML standard with semantic tags | Web document structure | Document blueprint | Web content | Semantic tags improve accessibility |
| **IndexedDB** | Large-scale client-side database | Browser database | NoSQL in browser | Large data, offline apps | Complex API |
| **Lazy Loading** | Deferring resource loading until needed | Load only when needed | On-demand loading | Performance optimization | Images, routes, components |
| **Local Storage** | Browser key-value store persisting across sessions | Client-side storage | Persistent memory | User preferences | 5-10 MB limit |
| **Material Design** | Google's design system | Google design language | Component design system | Google-like appearance | Comprehensive |
| **Minification** | Removing unnecessary characters from code | Code compression | File size reduction | Production bundles | Breaks readability |
| **Mobile-First Design** | Designing for mobile first, then scaling up | Mobile-first approach | Small to large | Responsive apps | Better performance |
| **Next.js** | React framework with SSR and routing | React with superpowers | Full-stack React | Modern web apps | Opinionated but powerful |
| **Nuxt** | Vue framework with SSR | Vue++ | Full-stack Vue | Vue applications | Rich plugin ecosystem |
| **Polyfill** | Code implementing a missing browser feature | Feature backport | Missing feature filler | Old browser support | Adds file size |
| **Progressive Enhancement** | Basic functionality works without JavaScript | Graceful degradation | Core works without JS | Accessibility, resilience | Enhanced but not dependent |
| **React** | Component-based library with virtual DOM | Building blocks with logic | Reusable components | Modern web apps | Large ecosystem |
| **React Hooks** | Functions enabling state in functional components | State in functions | Function superpowers | Modern React | Cleaner than class components |
| **Responsive Image** | Image adapting to different screen sizes | Image that scales | Adaptive image | Performance, multiple sizes | srcset and sizes attributes |
| **SameSite Attribute** | Restricting cookies in cross-site requests | CSRF protection | Same-site limit | CSRF prevention | None/Lax/Strict |
| **Sass/SCSS** | CSS preprocessor with variables and nesting | Enhanced CSS | CSS superpowers | Production stylesheets | Compiles to CSS |
| **Semantic HTML** | HTML using meaningful tags | Labeled structure | Purposeful markup | Accessibility, SEO | Better than generic divs |
| **Service Worker** | Background script intercepting requests | Background agent | Request interceptor | Offline functionality, PWA | Requires HTTPS |
| **Shadow DOM** | Encapsulated DOM tree isolated from main document | Hidden internal structure | Sealed component | Component encapsulation | Prevents style leakage |
| **Source Map** | Maps minified code back to original source | Debugging translator | Code reference map | Development debugging | Don't ship to production |
| **Svelte** | Compiler-based frontend framework | Compiled framework | Disappearing framework | Performance-sensitive apps | Unique compile-time approach |
| **SVG** | Scalable vector graphics format | Scalable geometric shapes | Vector art | Icons, diagrams, charts | Resolution independent |
| **Tailwind CSS** | Utility-first CSS framework | Utility class framework | Atomic styling | Rapid development | Requires paradigm buy-in |
| **Transform** | 2D/3D visual manipulation without layout recalculation | Geometric transformation | Visual transformation | Animations, effects | GPU accelerated |
| **Tree Shaking** | Removing unused code at build time | Dead code removal | Unused item pruning | Bundle size reduction | Requires ES6 modules |
| **useEffect** | React hook handling side effects | Effect hook | Side-effect handler | Data fetching, subscriptions | Replaces lifecycle methods |
| **useState** | React hook managing component state | State hook | State container | React components | Triggers re-render on update |
| **Virtual DOM** | In-memory representation of UI | Proposed changes before applying | Change staging area | React, Vue | Minimizes real DOM updates |
| **Vite** | Fast modern build tool with native ESM | Lightning-fast builder | ESM-first | Modern development | Rapidly gaining adoption |
| **Vue.js** | Progressive framework with templates | Approachable framework | Gentle learning curve | Web apps | Good balance |
| **Web Components** | Native browser API for encapsulated components | Native custom elements | HTML extension | Reusable components | Framework-agnostic |
| **Web Worker** | Background thread for CPU-intensive work | Background processing | Separate JS thread | Heavy computation | Cannot access DOM |
| **Webpack** | Complex but powerful JavaScript bundler | Flexible bundler | Configuration-heavy assembler | Large projects | Steep learning curve |
| **WebSocket** | Full-duplex persistent connection | Persistent bidirectional channel | Always-open connection | Real-time chat, notifications | Lower latency than polling |
| **Z-Index** | Controls layering of positioned elements | Depth ordering | Layering order | Overlapping elements | Works only on positioned elements |

---

## Databases

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **ACID (Atomicity, Consistency, Isolation, Durability)** | Guarantees for reliable transactions | Reliability guarantees | Transaction promises | Data integrity | Database fundamental promise |
| **AGGREGATE Functions** | Functions combining rows (SUM, AVG, COUNT, MAX, MIN) | Row summarizers | Combining calculations | Statistics, reporting | Usually require GROUP BY |
| **Backup** | Copy of database for recovery | Safety copy | Emergency duplicate | Disaster recovery | Regular backups essential |
| **Cassandra** | Distributed wide-column database | Scalable no-downtime database | Distributed storage | High availability, write-heavy | Eventual consistency |
| **COMMIT** | Making transaction changes permanent | Finalizing changes | Save point | Data persistence | Cannot be undone after commit |
| **Connection Pooling** | Reusing database connections | Connection reuse | Worker pool | Performance | Reduces connection overhead |
| **Constraint** | Rule enforcing data integrity | Data validation rule | Guard rail | Data correctness | Prevents invalid states |
| **CTE (Common Table Expression)** | Named temporary result set | Named sub-query | Reusable query | Complex queries | WITH clause |
| **Deadlock** | Circular wait where transactions block each other | Mutual blocking | Circular dependency | Concurrency handling | Requires timeout or detection |
| **DELETE** | Removing rows from a table | Deleting data | Removing records | Data removal | WHERE clause prevents global delete |
| **Dirty Read** | Reading uncommitted data from another transaction | Reading incomplete changes | Pre-commit peek | Data consistency issue | Highest isolation level prevents |
| **DISTINCT** | Removing duplicate rows from results | Deduplication | Unique values | Unique identification | Applies to full row |
| **Elasticsearch** | Distributed search and analytics engine | Full-text search engine | Search power | Log analysis, search | Powerful querying |
| **Execution Plan** | How the database engine executes a query | Step-by-step plan | Database strategy | Optimization | Use EXPLAIN to view |
| **Foreign Key** | Reference linking to another table's primary key | Cross-table link | Relationship pointer | Relationships | Enforces referential integrity |
| **Graph Database** | Database using nodes and edges as first-class primitives for relationship traversal | A database built around connections rather than tables | Relationship network map | Social networks, fraud detection, knowledge graphs | Neo4j dominant; Cypher query language; O(1) relationship traversal |
| **GROUP BY** | Aggregating rows by column values | Row grouping | Data grouping | Aggregation | Used with aggregate functions |
| **HAVING** | Filtering groups after aggregation | Group filter | Post-aggregation condition | Group-level filtering | Unlike WHERE, runs after GROUP BY |
| **Index** | Data structure accelerating lookups | Fast lookup directory | Shortcut to data | Query optimization | Slows writes, speeds reads |
| **INNER JOIN** | Returning only matching rows from both tables | Intersection | Both-sides match | Common queries | Most used join type |
| **INSERT** | Adding new rows to a table | Adding data | Inserting a record | Creating records | Must specify values or use defaults |
| **Isolation Level** | Degree of transaction isolation from concurrent transactions | Transaction separation | Interference control | Concurrency safety | Four standard levels |
| **JOIN** | Combining data from multiple tables | Table combiner | Data merger | Related data queries | Multiple types available |
| **LEFT JOIN** | Returning all rows from left, matching from right | Left table priority | Left includes non-matches | Outer data retention | Nulls for non-matching right |
| **Lock** | Preventing concurrent access to data | Access control | Exclusive access | Data consistency | Can cause deadlocks |
| **MongoDB** | Document database storing JSON-like documents | Document storage | JSON storage | Web applications, flexible schema | No rigid schema |
| **MySQL** | Popular open-source relational database | Web standard database | Web database | Web applications | Still widely used |
| **Normalization** | Organizing tables to minimize redundancy | Data organization | Structure optimization | Data integrity | Prevents update anomalies |
| **ORDER BY** | Sorting query results | Result ordering | Sorting | Result organization | ASC or DESC |
| **PostgreSQL** | Feature-rich open-source relational database | Swiss Army knife database | Full-featured RDBMS | Production applications | Excellent reliability |
| **Primary Key** | Unique identifier for each row | Row ID | Unique label | Every table | Cannot be null |
| **Query Optimization** | Improving query execution time | Speed improvement | Performance tuning | Query performance | Use EXPLAIN to diagnose |
| **RDBMS** | Relational database management system | Table-based data storage | Spreadsheet of spreadsheets | Enterprise, business | Most mature technology |
| **Redis** | In-memory key-value store | Fast cache | In-memory storage | Caching, sessions, queues | Very fast, data structures |
| **Replication** | Copying data across multiple servers | Data copying | Synchronized copies | High availability | Synchronous or async |
| **ROLLBACK** | Undoing transaction changes | Reverting changes | Undo operation | Error recovery | Reverts to transaction start |
| **SELECT** | Retrieving data from database | Data retrieval | Query | Reading | Most common operation |
| **Sharding** | Distributing data by key range across servers | Data partitioning | Horizontal splitting | Horizontal scaling | Complex to implement |
| **SQL** | Declarative language for database queries | Data query language | Ask for what you want | All relational databases | Required in most jobs |
| **SQLite** | Embedded relational database | In-process database | Database library | Mobile apps, testing | Simple but limited |
| **Stored Procedure** | Precompiled routine stored in database | Database function | Saved routine | Complex operations | Reduces network round trips |
| **Subquery** | Query nested within another query | Nested query | Query within query | Complex filtering | Can appear in SELECT, FROM, WHERE |
| **Time-Series Database (TSDB)** | Database optimized for high-throughput ingestion and time-range queries on timestamped data | A database purpose-built for tracking metrics or prices over time | Chronological measurement journal | IoT telemetry, infrastructure metrics, financial data | InfluxDB, TimescaleDB, Prometheus; retention policies expire old data |
| **Transaction** | Atomic unit of work with all-or-nothing semantics | All-or-nothing operation | Complete bundle | Data consistency | ACID guarantees |
| **Trigger** | Automatic action executed on data change | Automatic reaction | Auto-response | Data validation, auditing | Can be risky |
| **UPDATE** | Modifying existing rows | Changing data | Updating records | Changing records | WHERE clause prevents global update |
| **Vector Database** | Database storing high-dimensional embeddings for approximate nearest-neighbor queries | A database that finds similar items based on AI-generated numerical fingerprints | Similarity search engine | Semantic search, RAG pipelines, recommendations | Pinecone, Weaviate, pgvector; distance metrics: cosine, L2, inner product |
| **View** | Virtual table based on a query | Saved query | Virtual table | Data abstraction | Usually read-only |
| **WHERE Clause** | Filtering rows based on condition | Condition filter | Row selector | Targeted retrieval | Essential for safe updates |
| **Window Function** | Applying function over a window of rows | Sliding calculation | Row window calculation | Rankings, running totals | OVER clause |

---

## Data Structures

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Adjacency List** | Lists of neighbors for each vertex | Neighbor lists per node | Per-node connections | Sparse graphs | O(n+m) space |
| **Adjacency Matrix** | 2D array representing edges | Edge lookup table | Grid of connections | Dense graphs | O(n²) space |
| **Array/List** | Contiguous memory storage accessed by index | Numbered list | Numbered shelf | Static collections | Zero-indexed |
| **AVL Tree** | Self-balancing BST with height constraint | Always-balanced tree | Auto-rotating tree | Guaranteed O(log n) | Complex rebalancing |
| **B-Tree** | Multi-way self-balancing tree | Disk-efficient wide tree | Wide branching tree | Database indexes | Optimized for disk I/O |
| **Binary Search Tree** | Ordered tree: left < parent < right | Ordered tree | Sorted structure | Searching, sorting | Can become unbalanced |
| **Bloom Filter** | Probabilistic set membership structure | Fuzzy membership checker | Quick false-hit filter | Pre-filter before expensive lookup | False positives possible; no false negatives |
| **DAG (Directed Acyclic Graph)** | Directed graph with no cycles | No-loop directed structure | One-way no-cycle | Dependency resolution | Enables topological sort |
| **Deque (Double-Ended Queue)** | Collection supporting add/remove at both ends | Flexible double-ended queue | Both-ends queue | Sliding window, palindromes | Efficient at both ends |
| **Disjoint Set Union** | Union-find structure for connected components | Grouping connector | Component grouper | Cycle detection, MST | Nearly O(1) amortized |
| **Forest** | Collection of disconnected trees | Multiple separate trees | Multiple trees | Multiple hierarchies | n vertices, no single root |
| **Graph** | Vertices connected by edges | Network | Node-connection map | Networks, relationships | Directed or undirected |
| **Hash Table** | Key-value pairs using a hash function | Dictionary | Hash mapping | Caching, deduplication | O(1) average case |
| **Heap** | Complete binary tree satisfying heap property | Pyramid of priority | Priority pyramid | Priority queues, heapsort | Min-heap or max-heap |
| **Linked List** | Nodes each holding a reference to the next | Chain of items | Chain link | Insertion-heavy lists | Linear traversal only |
| **Priority Queue** | Queue where elements are dequeued by priority | Urgent-first queue | Priority ranking | Dijkstra, task scheduling | Commonly backed by a heap |
| **Queue** | First-in-first-out collection | Line of people | FIFO line | BFS, task queues | Enqueue/dequeue |
| **Red-Black Tree** | Self-balancing BST with color constraints | Color-balanced tree | Flexible self-balance | Java TreeMap, Linux kernel | Fewer rotations than AVL |
| **Segment Tree** | Tree for efficient range queries and updates | Range query tree | Hierarchical ranges | Range sum/min/max, updates | O(log n) operations |
| **Skip List** | Probabilistic layered linked list | Layered linked list | Expressway lanes | Ordered key-value store | Probabilistic balance |
| **Stack** | Last-in-first-out collection | Stack of plates | Pile structure | Undo/redo, recursion stack | Push/pop operations |
| **Tree** | Acyclic connected graph | Hierarchical structure | Tree structure | Hierarchies | n vertices, n-1 edges |
| **Trie** | Tree for string prefix matching | Spelling tree | Prefix tree | Autocomplete, spell checking | Space-efficient for strings |

---

## Algorithms

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **A* Algorithm** | Informed search using a heuristic estimate | Smart pathfinding | Heuristic-guided search | Game pathfinding, puzzles | Quality depends on heuristic |
| **Algorithm** | Step-by-step procedure solving a defined problem | Recipe for a solution | Solution steps | All computing | Finite, unambiguous steps |
| **Amortized Complexity** | Average cost over a long sequence of operations | Long-term average cost | Amortized cost | Dynamic arrays | Better than worst case |
| **Backtracking** | Exploring all solutions with pruning | Trying and undoing | Solution maze | N-queens, Sudoku | Exponential worst case |
| **Bellman-Ford Algorithm** | Shortest path allowing negative-weight edges | Distance with negatives | Negative-weight handling | Negative weights, arbitrage | Slower than Dijkstra |
| **BFS (Breadth-First Search)** | Exploring graph level by level | Level-by-level exploration | Layer expansion | Shortest path (unweighted) | Queue-based |
| **Big O Notation** | Asymptotic upper bound on growth rate | Worst-case growth | Upper bound | Complexity analysis | Standard notation |
| **Binary Search** | Halving search space repeatedly on sorted data | Halving possibilities | Divide and conquer | Sorted data lookup | O(log n) |
| **Bubble Sort** | Repeatedly swapping adjacent out-of-order elements | Bubble largest to end | Repeated swap passes | Teaching, tiny data | O(n²) |
| **DFS (Depth-First Search)** | Exploring graph as deep as possible before backtracking | Going deep first | Recursive exploration | Topological sort, connectivity | Stack-based or recursive |
| **Dijkstra's Algorithm** | Shortest path with non-negative edge weights | Shortest route navigation | Greedy distance expansion | Navigation, network routing | Greedy approach |
| **Divide and Conquer** | Recursively dividing, solving, then combining | Breaking into pieces | Divide-solve-combine | Merge sort, FFT | Recursive structure |
| **Dynamic Programming** | Solving overlapping subproblems with memoization | Breaking into cached subproblems | Build-up optimization | Fibonacci, knapsack, edit distance | Requires optimal substructure |
| **Greedy Algorithm** | Making locally optimal choices at each step | Always pick the best immediate option | Immediate optimization | Activity selection, Huffman | Not always globally optimal |
| **Heap Sort** | Building a heap then repeatedly extracting max | Heap extraction sort | Max extraction | O(n log n) guaranteed | Not stable |
| **Insertion Sort** | Building sorted array one element at a time | Inserting cards into sorted hand | Incremental building | Small or nearly-sorted data | Efficient for partially sorted |
| **Integer Programming (IP)** | Mathematical optimization with integer-valued decision variables | Optimization where the answer must be whole numbers | Constrained whole-number search | Scheduling, resource allocation, combinatorial problems | Generally NP-hard; solved with branch-and-bound or cutting planes |
| **KMP Algorithm** | String matching with failure function | Smart string search | Failure-function skipping | Pattern matching | O(n + m) |
| **Kruskal's Algorithm** | MST by adding edges in ascending weight order | Adding cheapest edge | Greedy edge selection | Minimum spanning tree | Uses union-find |
| **Linear Programming (LP)** | Optimizing a linear objective subject to linear constraints | Finding the best outcome given a set of linear rules and limits | Maximize or minimize within a convex region | Operations research, logistics, economics | Polynomial-time solvable; Simplex and interior-point methods |
| **Linear Search** | Checking each element sequentially | Checking one by one | Sequential scan | Unsorted data | O(n) |
| **Merge Sort** | Divide and conquer with merging sorted halves | Split and recombine | Divide-and-merge | Large data, external sorting | O(n log n) guaranteed, stable |
| **Minimum Spanning Tree** | Spanning tree with minimum total edge weight | Cheapest network connection | Minimum weight edges | Network design, clustering | Kruskal or Prim |
| **Optimization** | Finding the input values that minimize or maximize an objective function | Getting the best possible answer within your constraints | Navigating a landscape to find the lowest valley or highest peak | All engineering, ML training, operations research | Distinguish local vs global optima; premature optimization is an anti-pattern |
| **Prim's Algorithm** | MST by growing from a starting vertex | Expanding from a seed | Growing tree | Minimum spanning tree | Similar performance to Kruskal |
| **Quick Sort** | Partitioning around a pivot then recursing | Partition and sort | Divide by pivot | Average case fastest sort | O(n²) worst case |
| **Selection Sort** | Repeatedly selecting minimum and moving to front | Selecting the smallest | Repeated minimum finding | Teaching, tiny data | O(n²) guaranteed |
| **Space Complexity** | How memory usage scales with input size | Memory vs input size | Memory scaling | Algorithm selection | Secondary to time usually |
| **Time Complexity** | How runtime scales with input size | Speed vs input size | Runtime scaling | Algorithm comparison | Dominates algorithm selection |
| **Topological Sort** | Ordering DAG vertices by dependencies | Dependency order | Precedence order | Task scheduling, build systems | DAG only |

---

## Machine Learning & AI

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Accuracy** | Fraction of correct predictions | Correctness percentage | Correctness rate | Classification | Misleading on imbalanced data |
| **Activation Function** | Non-linear transformation applied at each neuron | Non-linear gate | Gating function | Neural networks | ReLU, sigmoid, tanh |
| **Artificial Intelligence** | Systems exhibiting intelligent behavior | Thinking machines | Smart behavior simulation | All intelligent systems | Broader than ML |
| **Attention Mechanism** | Focusing on the most relevant parts of input | Selective focus | Importance weighting | Transformer, language models | Query-key-value triples |
| **Backpropagation** | Computing gradients via the chain rule | Gradient computation through layers | Error propagation backwards | Training neural networks | Efficient gradient calculation |
| **Bagging (Bootstrap Aggregating)** | Training models on different random samples | Resampled ensemble | Parallel ensemble by resampling | Variance reduction | Random forest is an example |
| **BERT** | Bidirectional encoder representations from transformers | Context from both sides at once | Bidirectional context model | NLP pre-training, classification | Masked language model |
| **Boosting** | Sequentially training models to correct prior errors | Sequential error correction | Iterative correction | Bias reduction | XGBoost, AdaBoost |
| **Classification** | Predicting discrete categories | Assigning to groups | Categorizer | Spam detection, diagnosis | Discrete output |
| **Clustering** | Grouping similar data points together | Grouping by similarity | Similarity grouping | Customer segmentation, genomics | Unsupervised; no labels needed |
| **Convolutional Neural Network (CNN)** | Using convolutions to detect spatial features | Spatial pattern detector | Sliding feature detector | Image classification, computer vision | Efficient for grid-like data |
| **Cross-Validation** | Evaluating model using multiple train/test splits | Multiple test scenarios | Rotation testing | Model evaluation | Reduces evaluation variance |
| **Data Augmentation** | Creating training variations from existing data | Synthetic data generation | Training multiplication | Improving generalization | Rotation, crop, noise |
| **DBSCAN** | Density-based clustering finding arbitrary shapes | Clustering dense regions | Dense region grouper | Arbitrary shape clusters | No k needed |
| **Decision Tree** | Tree of if-then decisions | Decision flowchart | If-then branching tree | Interpretable models, baseline | Prone to overfitting |
| **Dimensionality Reduction** | Reducing feature count while preserving information | Compressing features | Structure-preserving compression | Visualization, efficiency | Reduces overfitting risk |
| **Ensemble Method** | Combining multiple model predictions | Model combination voting | Wisdom of the crowd | Improved accuracy | Often the best approach |
| **Explainability** | Understanding why a model makes a decision | Transparency | Decision rationale | Trust, compliance, regulation | Critical for regulated industries |
| **F1 Score** | Harmonic mean of precision and recall | Precision-recall balance | Balanced score | Classification | Useful on imbalanced datasets |
| **Feature Engineering** | Creating informative features from raw data | Feature creation | Feature crafting | Model improvement | Domain knowledge critical |
| **Feature Scaling** | Normalizing feature value ranges | Feature normalization | Standardization | Gradient descent, distance models | Standardization or min-max |
| **Feature Selection** | Choosing the most relevant features | Feature filtering | Relevance pruning | Model simplification | Reduces noise and overfitting |
| **Fine-Tuning** | Adapting a pre-trained model to a specific task | Model adaptation | Targeted training | Transfer learning | Requires task-specific data |
| **Generalization** | Model performance on unseen data | Applying learning beyond training | New data performance | Goal of ML | Better than training accuracy |
| **GPT** | Generative pre-trained transformer | Autoregressive language generator | Left-to-right generation | Text generation, coding, Q&A | Increasingly capable |
| **Gradient Descent** | Minimizing loss by following the gradient downhill | Optimization algorithm | Downhill walking | Training all neural models | Fundamental training algorithm |
| **Hierarchical Clustering** | Building a dendrogram of cluster relationships | Tree of clusters | Cluster dendrogram | Cluster analysis, biology | Agglomerative or divisive |
| **Hyperparameter** | Configuration parameter set before training | Model dial | Tunable setting | Learning rate, tree depth | Different from learned parameters |
| **Hyperparameter Tuning** | Finding optimal configuration values | Optimization of settings | Dial tuning | Model improvement | Grid search or random search |
| **Interpretability** | Degree to which a model's logic can be understood | Human understandability | Clear reasoning | Model inspection | Important for trust |
| **K-Fold Cross-Validation** | K rounds of evaluation with rotation | Rotating test sets | Rotation folds | Standard evaluation | K typically 5 or 10 |
| **K-Means** | Clustering into k groups around centroids | Centroid-based clustering | Group-center assignment | Unsupervised clustering | Simple and fast; k must be chosen |
| **K-Nearest Neighbors (KNN)** | Classifying by majority vote of nearest neighbors | Neighbor voting | Neighborhood consensus | Simple baseline, anomaly detection | No training phase |
| **Large Language Model (LLM)** | Large transformer model trained on text | Predictive text at massive scale | Next-token predictor | Text generation, Q&A, coding | GPT, Claude, Llama |
| **Learning Rate** | Step size in gradient descent | Optimization speed dial | Update magnitude | Gradient descent | Too high diverges; too low is slow |
| **Logistic Regression** | Binary classification using sigmoid function | Probability-based binary classifier | Probability model | Binary classification, baseline | Interpretable linear model |
| **Loss Function** | Measuring prediction error | Error measurement | Error signal | Training signal | Choose based on task type |
| **LSTM (Long Short-Term Memory)** | RNN variant with gating mechanisms | Memory-enhanced RNN | Gated memory cell | Language models, time series | Solves vanishing gradient |
| **Machine Learning** | Systems improving automatically from data | Learning from examples | Pattern extraction from data | Predictions, classification | Subset of AI |
| **Naive Bayes** | Probabilistic classifier using Bayes' theorem | Probability-based text classifier | Conditional probability | Text classification, spam | Assumes feature independence |
| **Neural Network** | Layers of interconnected weighted neurons | Simulated brain layers | Network of weights | All deep learning | Non-linear learning |
| **Overfitting** | Model memorizing training data instead of generalizing | Over-specialization | Memorizing not learning | Common ML problem | Use validation set to detect |
| **Perceptron** | Single neuron for binary classification | Basic classifier unit | Single decision unit | Linear classification | Building block of networks |
| **Precision** | Fraction of positive predictions that are correct | Positive prediction accuracy | Positive precision | When false positives are costly | TP divided by (TP + FP) |
| **Principal Component Analysis (PCA)** | Linear dimensionality reduction maximizing variance | Variance-maximizing projection | Dimension compression | Visualization, preprocessing | Unsupervised |
| **Random Forest** | Ensemble of decision trees with random subsets | Tree ensemble voting | Multiple trees voting | General-purpose, robust baseline | Robust and interpretable |
| **Recall** | Fraction of actual positives correctly detected | Sensitivity | True positive rate | When false negatives are costly | TP divided by (TP + FN) |
| **Recurrent Neural Network (RNN)** | Network with feedback connections for sequences | Sequence-aware network | State memory | Language, time series | Recurrent connections |
| **Regression** | Predicting continuous values | Predicting numbers | Value predictor | Price prediction, forecasting | Continuous output |
| **Regularization** | Penalizing model complexity to improve generalization | Complexity penalty | Simplicity constraint | Preventing overfitting | L1, L2 regularization |
| **Reinforcement Learning** | Learning through rewards and penalties | Learning from trial and error | Trial-and-error feedback | Game playing, robotics | Reward signal is essential |
| **Semi-Supervised Learning** | Learning with mostly unlabeled data | Learning with sparse labels | Mostly-unlabeled training | Large datasets with few labels | Leverages unlabeled structure |
| **Supervised Learning** | Learning from labeled input-output pairs | Learning with an answer key | Guided learning | Classification, regression | Requires labeled data |
| **Support Vector Machine (SVM)** | Finding optimal decision boundary with max margin | Best-separator classifier | Maximum-margin boundary | Classification, regression | Kernel trick for nonlinear |
| **t-SNE** | Nonlinear dimensionality reduction for visualization | Neighbor-preserving projection | Cluster emphasis | High-dimensional visualization | Computationally expensive |
| **Transfer Learning** | Using a pre-trained model as the starting point | Knowledge reuse | Model reuse | Rapid development, small data | Fine-tuning a pre-trained model |
| **Transformer** | Self-attention-based sequence model | Attention-based architecture | Parallel self-attention | Language models, vision | Replaced RNNs as dominant architecture |
| **Underfitting** | Model too simple to capture data complexity | Under-specialization | Oversimplified model | Model capacity issue | Need more complex model or features |
| **Unsupervised Learning** | Finding patterns in unlabeled data | Learning without answers | Pattern discovery | Clustering, dimensionality reduction | No labels needed |
| **XGBoost** | Optimized gradient boosting implementation | Enhanced gradient boosting | Regularized boosting | Competition winner, tabular data | Fast, accurate, widely used |

---

## Cloud Computing & DevOps

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Alert** | Notification sent when a metric crosses a threshold | Problem notification | Alert signal | Incident triggering | Reduce alert fatigue |
| **Alerting** | Notifying on-call engineers of system issues | Issue notification | Problem notification system | Problem response | Minimize alert noise |
| **Ansible** | Agentless configuration management and automation | Agentless automation | YAML-driven automation | Server configuration | Push-based; no agent needed |
| **APM (Application Performance Monitoring)** | Tools tracking application performance in real time | App performance monitor | Performance dashboard | Performance optimization | Real-time visibility |
| **Auto-Scaling** | Automatically adjusting server count based on load | Demand-driven scaling | Automatic capacity adjustment | Cost optimization, performance | Rules or metric-based |
| **AWS (Amazon Web Services)** | Market-leading cloud provider | Largest cloud platform | Market leader | Enterprise, startups | Broadest feature set |
| **Azure** | Microsoft's cloud platform | Microsoft cloud | Microsoft integration | Enterprise, Windows workloads | Windows-friendly |
| **Backup** | Copy of data for recovery | Safety copy | Emergency data copy | Data protection | Regular backups essential |
| **Blue-Green Deployment** | Running two identical environments and switching traffic | Dual-environment switchover | Instantaneous swap | Zero-downtime deployments | Quick rollback by switching back |
| **Canary Deployment** | Gradually routing increasing traffic to new version | Gradual rollout | Percentage-based risk reduction | Risk mitigation | Monitor before full release |
| **Chaos Engineering** | Deliberately injecting failures to verify system resilience | Intentionally breaking things in a controlled way | Planned disaster rehearsal | Production resilience validation | Pioneered by Netflix; Principles of Chaos Engineering |
| **CI/CD** | Continuous integration and deployment pipeline | Automated build-test-deploy pipeline | Software assembly line | Rapid, reliable delivery | Industry standard practice |
| **CircleCI** | Cloud-hosted CI/CD platform | Cloud CI/CD | Service-based pipeline | Fast CI/CD | Simple setup |
| **CloudFormation** | AWS native infrastructure as code service | AWS IaC | AWS-specific IaC | AWS infrastructure | JSON/YAML templates |
| **Container** | Isolated self-contained execution environment | Lightweight portable VM | Self-contained package | Deployment, testing | Consistent everywhere |
| **Container Image** | Immutable template for creating containers | Container blueprint | Blueprint | Container building | Immutable artifact |
| **Containerization** | Packaging apps with all their dependencies | Lightweight portable packaging | Portable package | Microservices, consistent deploy | Docker is the standard |
| **Continuous Delivery** | Automating releases so code is always production-ready | Always deployable code | Pipeline to ready state | Rapid releases | Final deployment is still manual |
| **Continuous Deployment** | Automatically deploying every passing build to production | Fully automated releases | Zero-touch deployment | Maximum deployment velocity | No manual gate |
| **Continuous Integration** | Frequently integrating code changes with automated tests | Constant merging and testing | Daily integration | Quality assurance | Catches errors early |
| **Dark Launch** | Deploying code hidden by a feature flag | Deployed but invisible | Silent deployment | Pre-launch testing | Code is live but inactive |
| **Disaster Recovery** | Plan for restoring systems after catastrophic failure | System recovery plan | Backup-and-restore plan | Business continuity | RTO/RPO metrics |
| **Distributed Tracing** | Following requests across microservices | Cross-service request tracking | Service-to-service journey | Microservices debugging | Jaeger, Zipkin |
| **Docker** | Industry-standard containerization platform | Container tool | Container builder | Building and running containers | Industry standard |
| **Docker Compose** | Tool for orchestrating multi-container local environments | Multi-container local orchestration | Local multi-service runner | Local development | Not for production |
| **Elasticity** | Automatic scaling up and down with demand | Demand-responsive capacity | Automatic capacity | Cost efficiency | Key cloud benefit |
| **Error Budget** | Allowable downtime derived from an SLO target | How much downtime you can spend while shipping | Reliability bank account | SRE, continuous deployment gating | Exhausted budget freezes releases |
| **FaaS** | Function as a service | Event-triggered micro-functions | Event-driven functions | Microservices, automation | Scales to zero |
| **Feature Flag** | Toggling features on or off without redeploying | Runtime feature toggle | On/off switch at runtime | A/B testing, dark launches | Decouples deploy from release |
| **GitHub Actions** | GitHub's integrated CI/CD workflow platform | GitHub-native automation | YAML-based workflows | GitHub users | Marketplace of actions |
| **GitLab CI** | GitLab's built-in CI/CD system | Integrated CI/CD | Native GitLab pipeline | GitLab users | Config in .gitlab-ci.yml |
| **GitOps** | Using Git pull requests as the sole mechanism for infrastructure changes | Your entire system is described in Git; merging deploys it | Version-controlled operations | Kubernetes deployments | ArgoCD and Flux are the leading engines |
| **Google Cloud Platform** | Google's cloud infrastructure | Google cloud | Data and ML-centric cloud | Analytics, ML workloads | Strong in ML and data |
| **Helm** | Package manager for Kubernetes | Kubernetes package manager | Application packager | Kubernetes deployment | Charts and values files |
| **High Availability** | System continues operating despite component failures | Continuous operation | Fault-tolerant design | Reliability | Requires redundancy |
| **Horizontal Scaling** | Adding more servers to handle increased load | Scale out by adding machines | More machines | Distributed systems | Scale-out strategy |
| **IaaS** | Infrastructure as a service | Raw compute, storage, network for rent | Virtual machines on demand | Building blocks | AWS EC2, Azure VMs |
| **Immutable Infrastructure** | Servers are never modified; new images replace old ones | Disposable servers built fresh from templates | Disposable cattle, not pets | Cloud-native deployments | Eliminates configuration drift |
| **Incident** | Unexpected situation requiring urgent response | System emergency | Crisis event | Production crisis management | Requires immediate response |
| **Infrastructure as Code (IaC)** | Defining infrastructure in version-controlled files | Infrastructure as text | Code-defined infrastructure | Reproducible infrastructure | Terraform, CloudFormation, Pulumi |
| **Jenkins** | Open-source automation and CI/CD server | Self-hosted automation engine | Pipeline engine | Large enterprises | Self-hosted; highly extensible |
| **Kubernetes** | Container orchestration platform | Container manager | Orchestra conductor | Production container scaling | De facto standard for orchestration |
| **Load Balancer** | Distributing incoming traffic across multiple servers | Traffic distributor | Load spreader | Scalability, high availability | Hardware or software |
| **Logs** | Time-stamped records of events and state changes | Activity log | Written event history | Debugging, compliance | Text-searchable |
| **Metrics** | Time-series numeric system measurements | Quantitative measurements | Data points over time | Performance tracking | CPU, memory, RPS |
| **Monitoring** | Checking systems against known failure conditions | System health watching | Health checking | System reliability | Alerts on known problems |
| **Observability** | Understanding system behavior from its external outputs | System insight from outputs | Black-box analysis | System reliability | Logs + metrics + traces |
| **PaaS** | Platform as a service | Managed runtime and dev tools | Development platform | Quick deployment | Heroku, Google App Engine |
| **Pod** | Smallest deployable unit in Kubernetes | Container wrapper | One or more containers together | Kubernetes deployment | Usually single container |
| **Post-Mortem** | Review of an incident to learn and improve | Incident retrospective | Learning from failure | Continuous improvement | Blameless culture is key |
| **Replication** | Copying data across multiple servers for redundancy | Data copying | Synchronized copies | High availability | Synchronous or async |
| **Rolling Deployment** | Gradually replacing old instances one at a time | Incremental instance replacement | Progressive update | Service continuity during updates | Maintains availability |
| **RPO (Recovery Point Objective)** | Maximum acceptable data loss | Data loss tolerance | Backup frequency target | Backup strategy | Business decision |
| **RTO (Recovery Time Objective)** | Target time to restore service after failure | Restoration speed goal | Downtime allowance | SLA | Business decision |
| **SaaS** | Software delivered over the internet | Web-based software | App on the web | End users | Gmail, Salesforce, Slack |
| **Serverless** | Running functions without managing servers | No server management | Function execution | Event-driven workloads | AWS Lambda, Azure Functions |
| **Service** | Stable network address for a set of pods in Kubernetes | Virtual service endpoint | Load balancer inside Kubernetes | Service discovery | Stable DNS endpoint |
| **SLA (Service Level Agreement)** | Contractual guarantee of service level | Service promise | Legal commitment | Customer accountability | Penalties for breach |
| **SLI (Service Level Indicator)** | Actual measured metric of SLO performance | Performance measurement | Real measurement | Compliance tracking | Must achieve the SLO target |
| **SLO (Service Level Objective)** | Target metric for availability or performance | Performance target | Availability goal | Service quality | Based on business requirements |
| **SRE (Site Reliability Engineering)** | Applying software engineering to operations for quantified reliability | Software engineers who own production reliability | Operations treated as a software problem | Large-scale production systems | Originated at Google; error budgets and toil reduction |
| **Synthetic Monitoring** | Continuously scripted transactions checking production availability | A robot that checks your site 24/7 | Always-on simulated user | Uptime detection, SLA compliance | Catches issues during off-peak periods |
| **Terraform** | Open-source multi-cloud IaC tool | Multi-cloud IaC | Cloud-agnostic infrastructure | Infrastructure definition | HCL language; plan-apply workflow |
| **Traces** | Records following a request through distributed services | Request journey | End-to-end request path | Distributed systems debugging | End-to-end visibility |
| **Vertical Scaling** | Upgrading a server to be more powerful | Upgrade the machine | Bigger machine | Single-machine performance | Scale-up strategy |

---

## Networking

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Bandwidth** | Maximum data transfer capacity | Speed limit | Transfer ceiling | Network capacity | Measured in bits per second |
| **CDN (Content Delivery Network)** | Geographically distributed cache for content | Distributed content delivery | Geographic cache | Fast global content delivery | Edge caching reduces latency |
| **Certificate** | Cryptographic proof of identity and public key | Digital ID card | Identity proof | HTTPS, code signing | Issued by Certificate Authority |
| **Congestion** | Network overload reducing throughput | Traffic jam | Network bottleneck | Network performance | Requires throttling |
| **DNS (Domain Name System)** | Translating domain names to IP addresses | Phone book for the internet | Name-to-address resolver | Web browsing | Hierarchical; cached aggressively |
| **Failover** | Automatic switch to a backup system on failure | Automatic backup activation | Redundant switch | High availability | Automatic detection required |
| **Firewall** | Filtering incoming and outgoing network traffic | Traffic gatekeeper | Access control guard | Network security | Stateful or stateless |
| **Gateway** | Node serving as network entrance or exit | Network edge | Connection point | Inter-network communication | Router serves as gateway |
| **HTTP** | Hypertext transfer protocol | Web communication protocol | Request-response dialogue | Web browsing, APIs | Stateless |
| **HTTPS** | Secure HTTP over TLS/SSL | Encrypted web | Secure HTTP | Modern web | Standard requirement |
| **IP Address** | Unique device identifier on a network | Device address | Network address | Network routing | IPv4 or IPv6 |
| **IPv4** | 32-bit IP address space | Classic IP address | 32-bit dot-quad | Internet backbone | Running out of addresses |
| **IPv6** | 128-bit IP address space | Next-generation IP | 128-bit hex address | Future internet | Backward compatible |
| **Jitter** | Variability in packet latency | Delay inconsistency | Variable delay | Real-time quality | Affects voice/video quality |
| **Latency** | Delay from sending to receiving | Response delay | Time-to-first-byte | Real-time applications | Critical for interactive apps |
| **Load Balancing** | Distributing traffic across multiple servers | Traffic distribution | Load sharing | Server scalability | Layer 4 or Layer 7 |
| **MAC Address** | Physical hardware address of a network card | Hardware device address | Device serial | Local network | 48-bit; never changes |
| **MTU (Maximum Transmission Unit)** | Largest packet size for a network | Packet size limit | Size constraint | Fragmentation threshold | Default 1500 bytes on Ethernet |
| **NAT (Network Address Translation)** | Translating private IPs to a public IP | Address translation | Internal-to-external address | Private networks | Enables private addressing |
| **Network** | Connected computers exchanging data | Computer network | Interconnected system | All distributed computing | Enables communication |
| **Packet** | Data unit with header and payload | Message container | Encapsulated data | All network transmission | Includes routing metadata |
| **Peering** | Direct network connection between autonomous systems | Direct backbone connection | Shortcut connection | ISP connections | Cost sharing |
| **Port** | Numbered endpoint for a specific service | Service number | Service address | Application targeting | 65535 possible; well-known ports under 1024 |
| **Proxy** | Intermediary that forwards requests on behalf of clients | Request intermediary | Man in the middle | Caching, filtering, anonymity | Forward or reverse |
| **QoS (Quality of Service)** | Prioritizing specific types of network traffic | Traffic prioritization | Service level | Voice, video, critical data | Reservation mechanism |
| **Router** | Forwarding packets between different networks | Network connector | Packet forwarder | Network interconnection | Makes intelligent routing decisions |
| **Subnet** | Logical division of an IP network | Network segment | Address subdivision | Network organization | Subnet mask defines boundaries |
| **Switch** | Connecting devices on the same local network | Local network connector | Local hub | LAN connectivity | Operates on MAC addresses |
| **TCP** | Connection-oriented reliable transport protocol | Guaranteed delivery | Handshake-then-deliver | Web, email, databases | Ordered, reliable, congestion control |
| **Throughput** | Actual data transfer rate achieved | Effective bandwidth | Real-world speed | Real-world performance | Limited by congestion and distance |
| **TLS/SSL** | Transport layer security protocol | Encryption protocol | Secure channel | Web encryption, all secure comms | TLS is successor to SSL |
| **UDP** | Connectionless fast transport protocol | Fast unreliable delivery | Best-effort delivery | Streaming, gaming, DNS | No handshake; connectionless |
| **VPN (Virtual Private Network)** | Encrypted tunnel over a public network | Secure tunnel | Encrypted connection | Remote access, privacy | Encapsulation |
| **WebSocket** | Full-duplex persistent HTTP upgrade connection | Always-open two-way connection | Bidirectional channel | Real-time communication | Lower latency than polling |

---

## Security & Cryptography

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **AES** | Advanced encryption standard symmetric cipher | Government-approved symmetric encryption | Industry standard lock | All encryption | Most widely used |
| **Asymmetric Encryption** | Different public and private keys | Public key cryptography | Two-key system | Key exchange, signatures | Slower than symmetric |
| **Authentication** | Verifying the identity of a user or system | Proving who you are | Identity confirmation | Access control | First step before authorization |
| **Authorization** | Determining what an authenticated entity may do | Deciding what you can do | Permission granting | Access control | After authentication |
| **bcrypt** | Slow password hashing function with built-in salt | Deliberately slow hash for passwords | Intentional slowness | Password storage | Incorporates salt |
| **Biometric Authentication** | Using biological characteristics to verify identity | Fingerprint or face or iris ID | Unique biological identifier | Mobile devices, high security | Convenient but permanent |
| **Botnet** | Network of compromised computers controlled remotely | Zombie network | Controlled herd | DDoS, spam campaigns | Centralized or P2P |
| **Buffer Overflow** | Writing beyond allocated memory boundaries | Memory overwrite | Out-of-bounds write | Code execution attacks | Stack-based or heap-based |
| **Certificate** | Cryptographic proof of identity and public key | Digital ID card | Identity certificate | HTTPS, code signing | Issued by a CA |
| **Certificate Authority (CA)** | Trusted entity issuing digital certificates | Certificate issuer | Trust anchor | PKI backbone | Critically trusted |
| **Compliance** | Meeting regulatory and legal requirements | Regulatory conformance | Standard adherence | Legal requirement | GDPR, HIPAA, PCI-DSS |
| **Cryptography** | Mathematical techniques for encoding data | Secret encoding | Message concealment | All modern security | Foundational to privacy |
| **CSRF (Cross-Site Request Forgery)** | Tricking a browser into making unauthorized requests | Unauthorized browser action | Trick-the-browser attack | Session exploitation | CSRF tokens prevent |
| **DDoS (Distributed Denial of Service)** | Flooding target with traffic from many sources | Overwhelming attack | Traffic flood | System unavailability | Botnets used |
| **Decryption** | Converting ciphertext back to plaintext | Decoding a message | Reverse transformation | Authorized access | Requires the correct key |
| **Digital Signature** | Cryptographic proof of authorship and integrity | Encrypted signature | Tamper-evident seal | Contracts, code signing | Provides non-repudiation |
| **Encryption** | Converting plaintext to unreadable ciphertext | Encoding a message | Transformation | Data protection | Process of concealing |
| **Exploit** | Code or technique leveraging a vulnerability | Attack implementation | Weaponized weakness | System compromise | Proof-of-concept to real attack |
| **Firewall** | Filtering network traffic by rules | Traffic gatekeeper | Access control guard | Network security | First line of defense |
| **Hash Function** | Mapping arbitrary data to a fixed-size value | Data fingerprinting | Unique digest | Integrity checking, passwords | One-way; cannot be reversed |
| **HMAC** | Hash-based message authentication code | Keyed hash | Authenticated hash | Data integrity, API authentication | Proves integrity and shared key |
| **Incident Response** | Structured process for addressing security breaches | Crisis response | Emergency procedure | Breach handling | Defined playbook essential |
| **Intrusion Detection System (IDS)** | Monitoring for attack patterns | Attack detector | Threat monitor | Security monitoring | Alerts on suspicious activity |
| **JWT (JSON Web Token)** | Self-contained signed token carrying claims | Stateless portable credential | Signed envelope | API authentication, SSO | Token in Authorization header |
| **Malware** | Malicious software designed to harm | Harmful program | Adversarial code | System infection | Viruses, trojans, ransomware |
| **MITM (Man-in-the-Middle)** | Intercepting communication between two parties | Eavesdropper in the middle | Communication interceptor | Network exploitation | HTTPS prevents most MITM |
| **Multi-Factor Authentication** | Requiring multiple verification methods | Multiple proof checks | Layered verification | High-security systems | Significantly reduces account compromise |
| **OAuth 2.0** | Delegated authorization protocol | Permission delegation protocol | Third-party authorization | Social login, API access | Industry standard |
| **Password Hashing** | Computing one-way hash of password for storage | One-way password encoding | Irreversible storage | Password storage | Never store plaintext |
| **Phishing** | Deceptive communication to steal credentials | Impersonation scam | Social engineering bait | Credential theft | Education is the best defense |
| **Privilege Escalation** | Gaining higher access than initially granted | Permission elevation | Unauthorized privilege climb | System compromise | Local or remote |
| **Ransomware** | Malware encrypting data for extortion payment | Extortion malware | Data-locking ransom | Extortion | Regular backups are critical |
| **Rate Limiting** | Restricting request frequency from a client | Request throttling | Frequency cap | DDoS mitigation, abuse prevention | Simple but effective |
| **RSA** | Public-key cryptographic algorithm | Large-number factorization puzzle | Prime decomposition | TLS, digital signatures | Widely used standard |
| **Salt** | Random data added to password before hashing | Randomization additive | Unique per-user additive | Password security | Prevents rainbow table attacks |
| **SHA-256** | Secure hash algorithm producing 256-bit digest | Industry standard hash | Standard fingerprint | Blockchain, TLS certificates | Standard choice |
| **Social Engineering** | Manipulation to gain unauthorized access | Human exploitation | Psychology-based attack | Credential theft, breaches | Technical controls are insufficient |
| **SQL Injection** | Injecting SQL into user input fields | Database attack | Query hijacking | Database exploitation | Parameterized queries prevent |
| **Symmetric Encryption** | Same key used to encrypt and decrypt | One shared key | Single secret | Fast bulk encryption | Key distribution is the challenge |
| **TLS/SSL** | Transport layer security protocol | Encryption protocol | Secure channel | Encrypted web traffic | TLS is successor to SSL |
| **Vulnerability** | Security weakness that can be exploited | Security flaw | Exploitable gap | Exploitation target | Must be patched promptly |
| **WAF (Web Application Firewall)** | Application-layer HTTP filtering | HTTP attack filter | Request validator | Web security | Blocks SQLi, XSS at application layer |
| **XSS (Cross-Site Scripting)** | Injecting malicious scripts into a web page | Script injection | Malicious code execution | Web exploitation | Stored, reflected, and DOM-based |
| **Zero-Day** | Vulnerability unknown to the vendor | Unknown vulnerability | Surprise attack | Critical security | No patch exists yet |

---

## Software Architecture & Design

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Adapter Pattern** | Making incompatible interfaces work together | Interface translator | Plug adapter | Legacy integration | Also called the Wrapper pattern |
| **Behavioral Patterns** | Patterns defining how objects interact | Interaction patterns | Communication templates | Observer, Strategy, State | Define object communication |
| **Builder Pattern** | Constructing complex objects step by step | Step-by-step construction | Fluent builder | Configuration objects | Readable construction |
| **Bulkhead** | Isolating resources to prevent total failure | Compartmentalized failure | Blast wall | System resilience | Compartmentalization |
| **Caching** | Storing frequently accessed data for fast retrieval | Speed-up storage layer | Fast lookup layer | Performance | Cache invalidation is hard |
| **Circuit Breaker** | Detecting and stopping cascading failures | Automatic failure prevention | Electrical circuit breaker | Resilience, graceful degradation | Opens on failure; closes after recovery |
| **Clean Architecture** | Independence from frameworks, UI, and databases | Framework-independent design | Core in the center | Testable, long-term maintainable | Long-term flexibility |
| **Composition over Inheritance** | Preferring object composition to inheritance | Prefer building from parts | Flexible combination | Code reuse | More flexible than inheritance |
| **CQRS** | Command Query Responsibility Segregation | Read-write separation | Separate read and write | Performance optimization, event sourcing | Complex but powerful |
| **Creational Patterns** | Patterns abstracting object creation | Object creation strategies | Creation templates | Factory, Builder, Singleton | Abstract the instantiation process |
| **Dependency Inversion** | Depend on abstractions, not concrete implementations | Abstract dependency | Loose coupling | Testability, flexibility | Enables mocking |
| **Design Pattern** | Reusable solution to a common design problem | Solution template | Recipe for problems | Problem solving | Best practices; not copy-paste |
| **Distributed Transactions** | Coordinating transactions across multiple systems | Multi-system transaction | Coordination challenge | Data consistency | Complex and slow; use sagas instead |
| **Domain-Driven Design** | Organizing code around the business domain | Business-focused design | Domain modeling | Complex business logic | Aligns code with business language |
| **Event Sourcing** | Storing state as a log of immutable events | Event-based state | Append-only log | Audit trail, temporal queries | Replay capability |
| **Event-Driven** | Components communicating via events | Event-based communication | Publish-subscribe | Decoupled systems | Loose coupling |
| **Factory Pattern** | Creating objects without specifying exact class | Object creation abstraction | Object factory | Plugin systems, database drivers | Encapsulates creation |
| **Fallback** | Alternative behavior when primary operation fails | Backup behavior | Plan B | Graceful degradation | Maintains service level |
| **Hexagonal Architecture** | Core logic isolated from external concerns via ports and adapters | Isolated core with adapters | Ports and adapters | Testable, flexible | Adapts to changing externals |
| **Interface Segregation** | Clients should not depend on methods they do not use | Focused interfaces | Small, targeted contracts | Clean contracts | No fat interfaces |
| **Layered Architecture** | Horizontal separation: presentation, business, data | Layer stack | Stacked layers | Enterprise applications | Simple but monolithic |
| **Liskov Substitution** | Subtypes must be substitutable for their base types | Interchangeable types | Safe substitution | Inheritance correctness | Prevents behavioral surprises |
| **Microservices** | Small independent services communicating via APIs | Independent service team | Autonomous services | Scalable distributed systems | Complex to coordinate |
| **Monolithic** | Single unified codebase and deployment | Single system | One big app | Starting projects, simple domains | Simple initially; harder to scale |
| **MVC (Model-View-Controller)** | Separating data, presentation, and logic | Three-layer separation | Three-part architecture | Web frameworks, GUI | Clear separation of concerns |
| **MVP (Model-View-Presenter)** | View delegates logic to a presenter | Presenter mediates | Testable intermediate | Mobile, desktop UI | Better testability than MVC |
| **MVVM (Model-View-ViewModel)** | Two-way data binding between view and viewmodel | Data binding | Bidirectional sync | WPF, Angular, SwiftUI | Automatic synchronization |
| **Observer Pattern** | Notifying multiple subscribers of state changes | Broadcast notification | Publisher-subscriber | Event handling, MVC | Decoupled notification |
| **Open/Closed Principle** | Open for extension, closed for modification | Extensible without changing | Plugin-friendly | Plugin architectures | Supports future evolution |
| **Retry** | Re-attempting an operation after transient failure | Automatic retry | Second attempt | Transient failures | Exponential backoff |
| **Saga Pattern** | Coordinating distributed transactions via local events | Long-running transaction sequence | Event chain | Microservices transactions | Eventual consistency |
| **Scalability** | Ability to handle increased load | Growing capacity | Load-handling growth | Performance, growth | Horizontal or vertical |
| **Separation of Concerns** | Distinct aspects belong in distinct modules | Each module has one job | Modular design | Code organization | Enables independent focus |
| **Service-Oriented Architecture** | Services exposing discrete functionality | Service composition | Building blocks | Enterprise integration | SOAP/REST-based |
| **Single Responsibility** | Each class has exactly one reason to change | One job per class | Focused responsibility | Code maintainability | Enables reuse and testing |
| **Singleton Pattern** | Ensuring only one instance of a class exists | Single global instance | Unique instance | Logger, configuration | Be careful with testability |
| **SOLID Principles** | Five principles for maintainable OO design | Quality design guidelines | Design quality | All OO programming | S, O, L, I, D |
| **State Pattern** | Changing behavior based on internal state | State-based behavior | State machine | Workflows, games, parsers | Cleaner than large if/else chains |
| **Strategy Pattern** | Selecting algorithms at runtime | Interchangeable algorithms | Algorithm selector | Sorting, processing, routing | Avoids conditionals |
| **Structural Patterns** | Patterns composing objects into larger structures | Assembly patterns | Structural templates | Adapter, Bridge, Facade | Build complex from simple |
| **Template Method Pattern** | Defining algorithm skeleton in base class with hooks | Algorithm skeleton with overridable steps | Hook-based skeleton | Framework callbacks | Enforces structure |
| **Timeout** | Maximum wait time before assuming failure | Deadline enforcement | Time limit | Failure detection | Prevents hanging |

---

## Development Methodologies & Practices

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Agile** | Iterative adaptive development methodology | Flexible incremental development | Incremental improvement | Modern software teams | Embraces change |
| **API Documentation** | Formal specification of API endpoints and behavior | API usage guide | Endpoint reference | Developer experience | Critical for adoption |
| **Branch** | Parallel development line in version control | Separate work path | Isolated work | Feature development | Merged back when done |
| **Code Comments** | Inline explanatory text in code | Notes for future readers | Why explanation | Code understanding | Explain why, not what |
| **Code Quality** | Maintainability, clarity, and correctness of code | Code health | Quality metric | Long-term success | Enforced by linters and reviews |
| **Code Review** | Peer examination of proposed code changes | Quality review | Collaborative quality gate | Knowledge sharing, bug prevention | Reduces bugs significantly |
| **Commit** | Recording a set of changes with a message | Atomic checkpoint | Save point | History | Atomic unit of change |
| **Continuous Integration** | Frequently merging and automatically testing changes | Constant merging and testing | Daily integration | Build quality | Catches errors early |
| **Debugging** | Finding and fixing the root cause of bugs | Problem solving | Systematic troubleshooting | Error resolution | Essential skill |
| **Documentation** | Written explanation of code and systems | Written explanation | Knowledge transfer | Onboarding, reference | Often neglected; always important |
| **Extreme Programming (XP)** | Rigorous engineering practices for high quality | Intense best-practice methodology | Best practices intensified | High-quality engineering | Pair programming, TDD, CI |
| **Git** | Distributed version control system | Version control tool | Code history manager | All software projects | Industry-standard DVCS |
| **Kanban** | Continuous flow work management system | Visualizing continuous workflow | Visual board | Ongoing operations, support | No fixed sprints |
| **Lean** | Eliminating waste and maximizing customer value | Waste-eliminating process | Value-focus | Process optimization | Toyota Production System origins |
| **Logging** | Recording application events and state changes | Event recording | Activity log | Debugging, monitoring | Has performance cost |
| **Merge** | Combining two branches into one | Integration | Combining work | Feature completion | Requires conflict resolution |
| **Merge Conflict** | Incompatible changes in two branches | Conflicting changes | Manual resolution needed | Integration | Requires human judgment |
| **Pair Programming** | Two programmers working together on one task | Collaborative coding | Real-time review | Knowledge transfer, quality | Improves quality |
| **Pull Request** | Proposing changes for review | Change proposal | Review gate | Code quality | Requires approval before merging |
| **Rebase** | Replaying commits on a new base commit | History rewriting | Linear history | Clean history | Rewrites history; do not rebase shared |
| **Refactoring** | Improving code structure without changing behavior | Code improvement | Internal improvement | Technical health | Keeps code clean and maintainable |
| **Release** | Deploying a version to production | Shipping software | Go-live event | Customer delivery | Coordinated event |
| **Release Notes** | Documentation of what changed in a release | Change documentation | What's new list | Communication | Version history |
| **Repository** | Centralized or distributed code storage | Code storage | Project container | All software projects | Single source of truth |
| **Scrum** | Agile framework using time-boxed sprints | Sprint-based iteration | Sprint cycle | Team organization | Most popular Agile framework |
| **Sprint** | Time-boxed iteration of work, typically 2 weeks | Focused work cycle | Work block | Scrum teams | Typically 2 weeks |
| **Stash** | Temporarily saving uncommitted changes | Temporary change parking | Parked changes | Context switching | Recoverable with git stash pop |
| **Technical Debt** | Deferred quality and design work | Accumulated shortcuts | Future rework burden | Maintenance burden | Must be paid eventually |
| **Version Control** | Tracking and managing code changes over time | Change tracking | History management | Collaboration | Git is the standard |
| **Waterfall** | Sequential phase-based development | Linear step-by-step | Rigid pipeline | Traditional projects | Not flexible; high risk |

---

## Operating Systems & Systems

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Asynchronous I/O** | Non-blocking I/O that does not wait for completion | Non-waiting I/O | Concurrent I/O | High-performance systems | Callback or future-based |
| **Block** | Fixed-size disk allocation unit | Storage chunk | Fixed-size piece | Physical storage layout | Typical 4KB |
| **Buffer** | Temporary data storage for smoothing transfers | Temporary holding area | Transfer queue | I/O optimization | Reduces system call frequency |
| **Cache** | Fast temporary storage holding recent data | Speed-up layer | Fast lane | Performance | Different levels: L1, L2, L3 |
| **Compare-and-Swap (CAS)** | Atomic conditional memory update primitive | Atomic check-then-update | Optimistic lock primitive | Lock-free algorithms | Fundamental concurrency primitive |
| **Context Switching** | Saving and restoring process state for multitasking | Execution switching | Task switching overhead | Multitasking | Has non-trivial overhead |
| **Dangling Pointer** | Pointer to memory that has been freed | Pointer to nothing | Dead reference | Use-after-free bugs | Undefined behavior |
| **Data Race** | Concurrent unsynchronized access to shared data | Concurrent write conflict | Undefined concurrent access | Serious concurrency bug | May corrupt data unpredictably |
| **Deadlock** | Circular wait preventing all involved threads from progressing | Mutual blocking | Circular dependency | Concurrency | Requires prevention or detection |
| **Device Driver** | Software layer interfacing with hardware | Hardware translator | Device control | Hardware access | Kernel module |
| **Device File** | File representing a hardware device | Device as a file | Device interface | Hardware access | /dev/ in Unix systems |
| **Directory** | Container grouping files | Folder | Hierarchical folder | File organization | Tree structure |
| **Exception** | Synchronous CPU event such as division by zero | CPU error event | Exceptional condition | Error handling | Synchronous; from running code |
| **File** | Named unit of stored data | Data container | Document | All data | Named entity |
| **File System** | OS-level abstraction organizing storage into a hierarchy of directories, files, and metadata | How the OS organizes data on a disk into folders and files | Hierarchical directory tree | All persistent storage | FAT32, NTFS (Windows), ext4 (Linux), APFS (macOS) |
| **Garbage Collection** | Automatic reclamation of unreachable memory | Automatic memory cleanup | Self-cleaning memory | High-level languages | Performance trade-off |
| **Heap** | Dynamic memory pool for runtime allocation | Dynamic memory pool | Free-form allocation space | Allocated objects | Slower than stack; flexible size |
| **I/O (Input/Output)** | Reading and writing data to and from devices | Data exchange with devices | Device interaction | Hardware communication | Synchronous or async |
| **Inode** | File system metadata structure for a file | File information record | File properties | File systems | Unique identifier per file |
| **Interrupt** | Hardware signal triggering a kernel handler | System notification | Alert signal | Hardware events | Asynchronous; from hardware |
| **Kernel** | Core OS component managing hardware and processes | Computer's core manager | System core | Hardware abstraction | Runs in privileged mode |
| **Livelock** | Threads repeatedly responding to each other without progress | Busy waiting loop | Circular activity | Rare concurrency condition | Different from deadlock; still no progress |
| **Lock** | Preventing concurrent access to a shared resource | Resource lock | Exclusive access | Thread synchronization | Can cause deadlocks |
| **Lock-Free** | Data structure allowing concurrent access without locks | Lock-free concurrency | Atomic-only operations | Concurrent systems | Complex but fast |
| **Memory Allocation** | Assigning memory regions to programs | Space assignment | Memory distribution | Runtime | Stack or heap |
| **Memory Leak** | Allocated memory never freed | Abandoned memory | Lost memory | Memory exhaustion | Gradual degradation |
| **Memory Management** | Allocating, tracking, and reclaiming memory | Memory organization | Memory distribution | All programs | Resource-constrained |
| **Monitor** | High-level synchronization combining lock and condition | Object-level synchronization | Synchronized object | Safe concurrent access | Condition variables |
| **Mounting** | Attaching a file system to a directory | File system attachment | Making accessible | Multi-drive systems | Makes it visible to the OS |
| **Mutex** | Mutual exclusion lock allowing one thread at a time | Resource lock | Exclusive access | Thread synchronization | Prevents race conditions |
| **Operating System** | Software managing hardware and providing services | System manager | Computer manager | All computers | Essential layer |
| **Paging** | Managing memory in fixed-size pages | Page-based memory management | Fixed-block memory | Virtual memory | Hardware TLB |
| **Partition** | Division of a disk | Disk section | Separate storage area | Storage organization | Independent file system |
| **Pointer** | Variable storing a memory address | Address holder | Location reference | C/C++ systems code | Unsafe; potential for corruption |
| **Priority Inversion** | Low-priority task blocking a high-priority task | Priority reversal | Unexpected priority blocking | Real-time systems | Use priority inheritance to prevent |
| **Privilege Mode** | Separation of user and kernel execution contexts | Execution privilege level | Permission level | Security | Protected operations in kernel mode |
| **Process** | Running instance of a program | Execution context | Running program | All programs | Has its own memory space |
| **Process States** | Ready, running, blocked, terminated | Process lifecycle | State diagram | Process management | Scheduler moves between states |
| **Race Condition** | Unsynchronized access producing incorrect results | Timing-dependent bug | Timing dependency | Concurrency bug | Unpredictable behavior |
| **Read-Write Lock** | Allows multiple readers or one exclusive writer | Shared read lock | Writer exclusivity | Concurrent read-heavy access | More efficient than mutex for reads |
| **Reference** | Safe handle to an object without exposing address | Safe object handle | Indirect access | High-level languages | Cannot become dangling |
| **Scheduler** | OS component determining process execution order | Work scheduler | Task ordering | CPU time allocation | Algorithm-dependent |
| **Segmentation** | Memory divided into variable-size logical segments | Segment-based memory | Variable-block memory | Memory organization | Less common in modern systems |
| **Semaphore** | Counter-based synchronization allowing N concurrent | Counting lock | Counter-based access | Resource limits | N threads allowed simultaneously |
| **Stack** | Automatic memory region for function call frames | Function memory | LIFO call structure | Local variables, call chain | Fast; limited size |
| **Starvation** | Thread unable to progress because others always win | Permanently queued thread | A thread permanently queued while others keep getting served first | Scheduler fairness issue | Priority-based scheduling can cause |
| **Swap** | Using disk space as overflow for virtual memory | Disk-based memory overflow | Slow virtual memory | Memory overflow handling | Very slow compared to RAM |
| **Synchronous I/O** | Blocking I/O that waits for completion | Waiting I/O | Blocking operation | Simple code | Process blocks until done |
| **System Call** | Requesting a service from the kernel | OS service request | Privileged kernel call | OS access | Crosses privilege boundary |
| **Thread** | Lightweight execution unit within a process | Sub-process execution unit | Parallel execution path | Concurrent execution | Shares memory with siblings |
| **Translation Lookaside Buffer (TLB)** | Hardware cache for virtual-to-physical address translations | Address translation cache | Virtual address shortcut | Memory management | Speeds up address translation |
| **Virtual Memory** | Abstraction making processes see a large private address space | Illusion of more memory | Extended memory illusion | Large programs | Backed by disk via swap |

---

## Compilers & Language Design

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Abstract Syntax Tree (AST)** | Tree representation of code structure after parsing | Code structure tree | Parse tree | Compilers, interpreters, linters | Intermediate representation |
| **Ahead-of-Time (AOT)** | Compiling to machine code before execution | Pre-execution compilation | Static compilation | Native code, fast startup | Fast startup; large binary |
| **Application Binary Interface (ABI)** | Low-level binary interface specification | Binary compatibility contract | Hardware-level contract | Portability | CPU and OS specific |
| **Borrowing** | Temporary access to a resource without ownership transfer | Lending a resource | Temporary use | Rust | Prevents use-after-free |
| **Bounds Checking** | Verifying array index is within valid range | Array access validation | Index safety check | Memory safety | Has runtime overhead |
| **Calling Convention** | Protocol specifying how functions pass arguments and return | Function call protocol | Argument-passing contract | ABI | Register vs stack usage |
| **Code Generation** | Converting AST to target machine code | Code production | AST to binary | Compiler backend | Produces executable |
| **Compiler** | Translating source code to executable code | Code translator | Language transformer | All compiled languages | Creates machine-level output |
| **Constant Folding** | Evaluating constant expressions at compile time | Early evaluation | Compile-time arithmetic | Optimization | 3+4 becomes 7 |
| **Dead Code Elimination** | Removing code that can never execute | Pruning unreachable code | Unused code removal | Optimization | No effect on output |
| **Declarative** | Specifying what to achieve rather than how | Goal-oriented specification | Result specification | SQL, CSS, HTML | Result-focused |
| **Dynamic Linking** | Resolving library symbols at runtime | Runtime library loading | Late binding | Shared libraries | .so, .dll files |
| **Functional** | Computation via pure function composition | Function composition | Mathematical functions | Haskell, Lisp, Clojure | Immutable data |
| **Garbage Collection** | Automatic reclamation of unreachable memory | Automatic memory cleanup | Self-cleaning memory | High-level languages | Performance trade-off |
| **Generational GC** | Collecting short-lived objects more frequently | Age-based collection | Youth-first collection | Most modern GCs | Most objects die young |
| **Generic** | Code parameterized by a type variable | Type-parameterized code | Polymorphic template | Java generics, Go, Rust | Runtime or compile-time |
| **Imperative** | Programming by specifying explicit steps | Step-by-step commands | Recipe style | C, Java, Python | Mutable state |
| **Inlining** | Replacing a function call with the function body | Call elimination | Inline substitution | Performance | Reduces call overhead |
| **Interpreter** | Executing source code line by line | Direct code executor | Immediate execution | Scripting languages | No compilation step |
| **Just-In-Time (JIT)** | Compiling to machine code at runtime | Runtime compilation | Lazy compilation | Java, JavaScript, Python | Performance improvement |
| **Language Paradigm** | Programming style classification | Coding philosophy | Thinking style | Language choice | Determines approach |
| **Lexical Analysis** | Breaking source code into tokens | Tokenization | Code word breaking | Parsing stage | Identifies token types |
| **Lifetime** | Duration during which a reference is valid | Reference validity window | Validity period | Rust | Compile-time tracked |
| **Linker** | Combining object files into an executable | File combiner | Assembly stage | Final compilation stage | Resolves symbol references |
| **Loader** | Loading an executable into memory for execution | Program loader | Execution setup | OS | Sets up process memory |
| **Logic** | Programming via facts and inference rules | Knowledge and rules | Fact-rule system | Prolog, Datalog | Query answering |
| **Loop Unrolling** | Expanding loop body to reduce branch overhead | Loop expansion | Removing jumps | Performance | Reduces branch count |
| **Macros** | Compile-time code generation via transformation | Template expansion | Code templates | Lisp, C preprocessor, Rust | Powerful but complex |
| **Mark and Sweep** | Two-phase GC marking live objects then freeing dead | Two-phase collection | Pause-mark-collect | GC algorithm | Causes stop-the-world pauses |
| **Memory Safety** | Preventing memory errors at compile or runtime | Absence of segfaults | No dangling pointers | Type system | Rust enforces at compile time |
| **Metaprogramming** | Code that generates or modifies other code | Code about code | Self-modification | Reflection, macros | Powerful but complex |
| **Object-Oriented** | Organizing code around objects and classes | Object organization | Blueprint and instance | Java, C++, Python | Encapsulation |
| **Optimization** | Improving generated code for speed or size | Code improvement | Performance enhancement | Compiler backend | Controlled via -O flags |
| **Ownership** | Strict single-owner resource model | Unique possession | One owner at a time | Rust | Compile-time enforced |
| **Parse Tree** | Full grammar-based tree including all tokens | Detailed grammar tree | Explicit grammar structure | Parser output | More verbose than AST |
| **Reference Counting** | Tracking object references to determine liveness | Reference counter | Usage count | Memory management | Cannot handle cycles |
| **Reflection** | Inspecting and modifying code at runtime | Runtime self-inspection | Self-awareness | Dynamic languages, frameworks | Has performance cost |
| **Register Allocation** | Assigning variables to CPU registers | Hardware assignment | Register-variable mapping | Code generation | Limited registers available |
| **Runtime** | Execution environment providing language services | Execution support system | Program support layer | All programs | Provides GC, I/O, etc |
| **Semantic Analysis** | Checking code meaning and type correctness | Meaning validation | Logic checking | Type checking stage | Catches logical errors |
| **Stack Frame** | Memory layout for a single function invocation | Function activation record | Function memory snapshot | Runtime | Local variables |
| **Static Linking** | Embedding all library code into the executable | Compile-time linking | Early binding | Standalone binaries | Larger executable |
| **Symbol Table** | Compiler data structure mapping identifiers to metadata | Identifier registry | Lookup dictionary | Compilation | Tracks scope and type |
| **Syntax Analysis** | Parsing token stream into a structured tree | Structure validation | Grammar checking | Parsing stage | Creates the AST from the token stream; also called parsing |
| **Template** | Generic code parameterized by type at compile time | Type-parameterized blueprint | Reusable pattern | C++ templates | Compile-time specialization |
| **Token** | Smallest meaningful unit in source code | Code atom | Atomic code unit | Language processing | Keywords, identifiers, operators |
| **Transpiler** | Converting source code to equivalent source in another language | Language converter | Same-level translator | TypeScript to JS, Babel | Same abstraction level |
| **Type Checking** | Verifying type correctness before or during execution | Type verification | Compatibility checking | Static languages | Compile-time or runtime |
| **Type Inference** | Deducing types from context without annotations | Automatic typing | Smart deduction | Modern languages | Reduces annotations |

---

## Testing & Quality Assurance

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **A/B Testing** | Comparing two versions with randomized user assignment | Version comparison | Controlled variant test | Feature evaluation | Requires statistical significance |
| **Acceptance Test** | Validating that requirements are met | Requirement validation | Specification check | Feature sign-off | Business-facing |
| **Accessibility Testing** | Testing for compatibility with assistive technologies | Disability accommodation | A11y verification | Inclusive design | Screen readers, keyboard nav |
| **Assertion** | Checking expected vs actual outcome in a test | Test validation | Correctness check | Test framework | Fails test on mismatch |
| **Behavior-Driven Development (BDD)** | Writing tests as executable specifications | Behavior specification | Living spec | Stakeholder alignment | Gherkin/Given-When-Then |
| **Beta Testing** | Testing by external users before release | External user testing | Real-world feedback | Pre-release | Uncontrolled environment |
| **Black Box Test** | Testing without knowledge of internal implementation | External behavior test | Input-output test | QA teams | Focus on behavior |
| **Branch Coverage** | Ensuring every code branch is exercised | Decision path testing | Branch exercise | Thorough testing | Stricter than line coverage |
| **Canary Testing** | Gradual rollout to a small percentage first | Incremental release | Percentage rollout | Risk mitigation | Early warning system |
| **Code Coverage** | Percentage of code lines exercised by tests | Line testing ratio | Code exercise measure | Quality measure | Line, branch, path |
| **Compatibility Testing** | Testing across different environments | Cross-environment testing | Environment matrix | Portability | Multiple OS, browser, device |
| **Continuous Testing** | Running tests automatically as part of the pipeline | Always-on testing | Pipeline-integrated testing | Quality assurance | Fast feedback |
| **End-to-End Test** | Testing the entire system from user perspective | Full workflow test | Complete flow test | User journey validation | Slowest; most realistic |
| **Exploratory Test** | Learning the system while testing it | Human-guided discovery | Investigation | Edge cases | Creative; unscripted |
| **Fixture** | Setup and teardown code shared across tests | Test environment | Test scaffolding | Test framework | Reusable preparation |
| **Gray Box Test** | Testing with partial knowledge of implementation | Partial-knowledge test | Hybrid approach | System testing | Between black and white box |
| **Integration Test** | Testing interactions between components | Component interaction test | Integration check | Multi-component quality | Slower than unit tests |
| **Load Test** | Testing system under expected peak load | Capacity test | Peak-load simulation | Performance validation | Find saturation point |
| **Localization Testing** | Testing translated versions for correctness | Translation testing | Language verification | International | Cultural adaptation |
| **Mock** | Fake object that records and verifies interactions | Interaction-verifying substitute | Behavior-verification double | Isolation testing | Verifies calls were made |
| **Mutation Testing** | Introducing bugs into source to verify tests catch them | Test quality validation | Bug-injection test | Test quality | Tests must catch mutations |
| **Path Coverage** | Testing every possible execution path | Complete path testing | Exhaustive paths | Maximum coverage | Often impractical |
| **Performance Testing** | Testing speed, scalability, and resource usage | Speed testing | Performance measurement | Optimization | Identifies bottlenecks |
| **Regression Test** | Verifying previously working functionality still works | Change verification | Break-detection check | Quality assurance | Catches regressions |
| **Sanity Test** | Quick check of specific feature after change | Targeted feature check | Spot check | Post-change validation | Quick verification |
| **Security Testing** | Finding vulnerabilities and weaknesses | Vulnerability discovery | Attack simulation | Security validation | Penetration testing |
| **Smoke Test** | Quick sanity check of critical paths | Basic sanity check | Go/no-go check | Release gate | Pass means proceed; fail means stop |
| **Soak Test** | Running under load for an extended duration | Endurance test | Long-duration stamina test that exposes memory leaks and slow resource exhaustion | Memory leak detection | Extended duration |
| **Stress Test** | Testing beyond normal capacity to find breaking point | Extreme stress test | Breaking-point discovery | System limits | Reveals failure modes |
| **Stub** | Fake object returning preset responses | Preset response double | Canned response supplier | Dependency isolation | Returns predefined values |
| **Test Automation** | Scripts verifying behavior without human interaction | Automated test scripts | Robot tester | Regression prevention | Repeatable and fast |
| **Test Runner** | Framework discovering and executing tests | Test launcher | Test executor | Automated testing | Reports results |
| **Test Suite** | Collection of related tests run together | Test group | Test collection | Test organization | Run together |
| **Test-Driven Development (TDD)** | Writing failing tests before writing code | Test-first development | Red-green-refactor cycle | Code quality, design | Improves design |
| **Unit Test** | Testing a single function or class in isolation | Small isolated test | Function test | Code quality | Fastest tests; run constantly |
| **Usability Testing** | Testing with real users to find UX issues | Real-user UX testing | User interaction | Product quality | Uncovers hidden pain points |
| **White Box Test** | Testing with full knowledge of implementation | Code-aware test | Internal logic test | Developer testing | Tests internal paths |

---

## Performance & Optimization

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Amdahl's Law** | Parallel speedup limited by the serial fraction | Diminishing parallel returns | Serial fraction ceiling | Parallel computing | Diminishing returns |
| **Bandwidth** | Data transfer capacity | Transfer ceiling | Speed limit | Network, memory | Bits per second |
| **Benchmarking** | Measuring and comparing performance | Speed measurement | Controlled comparison | Baseline establishment | Repeatable measurement |
| **Bottleneck** | Resource limiting overall system performance | Slowest part | Performance chokepoint | Optimization target | Always fix the bottleneck first |
| **Branch Prediction** | CPU guessing next instruction path speculatively | Branch guessing | Speculative path | Pipelined CPU performance | Mispredictions cost cycles |
| **Cache** | Fast temporary storage for frequently accessed data | Speed-up layer | Fast lane | Performance | L1/L2/L3 hierarchy |
| **Cache Coherency** | Consistency of data across multiple caches | Multi-cache agreement | Synchronized view | Multi-core correctness | Hardware maintained |
| **Cache Hit** | Data found in cache | Cache success | Requested data present | Performance | Fast access |
| **Cache Invalidation** | Removing stale data from cache | Staleness removal | Cache cleanup | Consistency | One of the hardest problems in CS |
| **Cache Locality** | Accessing memory near recently accessed locations | Memory proximity | Spatial locality | Performance | Improves hit rate |
| **Cache Miss** | Data not found in cache | Cache failure | Requested data absent | Performance | Triggers slow main memory fetch |
| **Copy-on-Write** | Deferring data copy until a write occurs | Lazy copying | Deferred duplication | Memory efficiency | Optimization technique |
| **CPU Cache** | Fast on-chip memory between CPU and RAM | Speed buffer | Speed layer | All modern CPUs | L1, L2, L3 levels |
| **False Sharing** | Cache line thrashing due to adjacent independent variables | Accidental cache sharing | Synchronization overhead | Multi-core | Severe performance killer |
| **Hotspot** | Code that executes very frequently | Performance critical code | Time hog | Optimization focus | Profile to find |
| **I/O Optimization** | Improving data transfer efficiency | I/O speedup | Transfer optimization | Disk, network | Buffers, batching, async |
| **Instruction-Level Parallelism** | Executing multiple instructions simultaneously | Simultaneous instructions | CPU-level parallelism | Pipelined CPUs | ILP limits |
| **Jitter** | Variability in response latency | Delay inconsistency | Variable delay | Real-time quality | Affects perceived performance |
| **Latency** | Delay from request to response | Time to first response | Delay time | Real-time systems | Milliseconds matter |
| **Lazy Evaluation** | Deferring computation until the result is needed | On-demand computation | Compute on demand | Haskell, optimization | Avoids unnecessary work |
| **Lock Contention** | Threads competing for the same lock | Lock conflict | Waiting threads | Multi-threading | Reduces parallelism |
| **Memoization** | Caching function results to avoid recomputation | Result caching | Computation cache | DP, pure functions | Trades memory for speed |
| **Memory Bandwidth** | Rate of data transfer between CPU and RAM | Transfer speed | Data flow rate | Performance | Limited resource |
| **Memory Mapping** | Mapping file content directly into process address space | File as memory | Direct file access | Performance | OS-level optimization |
| **Optimization** | Improving performance or reducing resource use | Speed improvement | Enhancement | All engineering | Diminishing returns |
| **Out-of-Order Execution** | CPU executing instructions in optimal order | Reordered execution | CPU reordering | Modern CPUs | Maintains correct result |
| **Page Fault** | Accessing a page not in physical memory | Memory miss | Disk access needed | Virtual memory | Expensive operation |
| **Parallelization** | Running code simultaneously on multiple cores | Parallel execution | Multi-core use | Multi-core systems | Speedup limited by Amdahl's Law |
| **Performance** | Speed, efficiency, and responsiveness of a system | Execution speed | Time measurement | All computing | Critical for user experience |
| **Premature Optimization** | Optimizing before measuring and identifying bottlenecks | Guess-based optimization | Blind optimization | Anti-pattern | Measure first always |
| **Profiling** | Measuring where a program spends its time | Performance measurement | Bottleneck finder | Optimization | CPU, memory profilers |
| **Register** | Ultra-fast CPU-internal storage | Fastest memory | CPU storage | Compilation | Very limited quantity |
| **Speculative Execution** | Executing instructions before it is known they are needed | Tentative execution | Assume-and-execute | CPU performance | Rolled back if wrong |
| **Thrashing** | Excessive paging between RAM and disk | Memory churn | Constant page faults | Memory exhaustion | Performance collapse |
| **Throughput** | Requests or data processed per unit time | Work rate | Processing rate | Scalability | Requests per second or MB/s |
| **Time-to-Live (TTL)** | Expiration time for cached data | Cache freshness timer | Automatic expiration | Caching | Age-based expiration |
| **Vectorization** | Using SIMD instructions for parallel data operations | Parallel array processing | Batch instruction | Numerical, graphics | SSE, AVX |
| **Zero-Copy** | Transferring data without unnecessary CPU copies | Copy elimination | Direct transfer | High-performance I/O | Memory savings |

---

## Formal Methods & Verification

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Abstraction** | Simplifying a model by hiding irrelevant details | Detail hiding | Simplified view | Verification | Maintains key properties |
| **Automated Theorem Prover** | Software mechanically proving logical theorems | Proof automation | Mechanical proof | Formal verification | ACL2, Coq |
| **Computation Tree Logic (CTL)** | Branching-time logic for multiple-future properties | Tree-of-futures logic | Branching state space | Model checking | Complements LTL |
| **Concolic Testing** | Combining concrete and symbolic execution | Hybrid execution | Concrete + symbolic | Better coverage testing | Combines dynamic and static |
| **Constraint Satisfaction** | Finding assignment satisfying all constraints | Constraint solving | Solution finding | CSP, scheduling | NP-complete in general |
| **Deadlock Detection** | Finding circular wait conditions | Circular-wait finder | Deadlock discovery | Verification, runtime | Safety property |
| **Formal Method** | Mathematically proving program correctness | Mathematical verification | Logical proof | Safety-critical systems | Rigorous approach |
| **Formal Verification** | Proving a program satisfies its specification | Correctness proof | Mathematical guarantee | Mission-critical systems | Complete verification |
| **Fuzzing** | Automated testing generating large volumes of mutated inputs to trigger crashes | Throwing random data at a program to find where it breaks | Random chaos monkey for inputs | Vulnerability discovery, robustness, compiler testing | Coverage-guided fuzzers (AFL, libFuzzer) are most effective |
| **Invariant** | Property that holds at every point during execution | Always-true property | Permanent truth | Verification | Proof requires invariant |
| **Linear Temporal Logic (LTL)** | Logic specifying properties over execution paths | Path-of-time logic | Linear sequence | Specification, model checking | Future state properties |
| **Livelock Detection** | Finding threads that busy-wait without progress | Busy-wait finder | Progress blocker | Verification | Progress property |
| **Loop Invariant** | Property maintained before and after each loop iteration | Loop truth | Iteration property | Verification | Proves partial correctness |
| **Model Checking** | Exhaustively verifying system properties | Exhaustive verification | Systematic state checking | Concurrent systems | Finite state space |
| **Partial Correctness** | Program is correct assuming it terminates | Conditional correctness | If-it-halts correct | Weaker guarantee | Easier to prove |
| **Postcondition** | Guarantee a function provides after execution | Exit guarantee | Post-state condition | Verification | Ensured by code |
| **Precondition** | Assumption that must hold before execution | Entry assumption | Pre-state condition | Verification | Caller must ensure |
| **Program Correctness** | Proof that a program meets its specification | Correctness guarantee | Spec matching | Formal methods | Total or partial |
| **Proof Assistant** | Interactive tool for constructing formal proofs | Human-guided proof tool | Guided proof builder | Formal verification | Coq, Isabelle/HOL |
| **Reachability Analysis** | Finding all states reachable from initial state | State exploration | Possible states | Verification | Can explode exponentially |
| **Refinement** | Adding detail to an abstract specification | Specification elaboration | Stepwise detail | Verification | Stepwise development |
| **SAT Solver** | Solver determining boolean formula satisfiability | Logic satisfiability solver | Truth finder | Verification, optimization | DPLL algorithm; NP-complete |
| **Satisfiability (SAT)** | Problem of finding a truth assignment satisfying a formula | Logic satisfiability | Truth assignment | Verification, constraint | NP-complete |
| **Satisfiability Modulo Theories (SMT)** | SAT extended with background theories | Theory-aware SAT | Extended logic | Verification | More expressive than plain SAT |
| **SMT Solver** | Solver for SMT formulas | Theory-aware solver | Extended truth finder | Verification | Z3, CVC5 |
| **State Space Explosion** | Exponential growth of verifiable states | Combinatorial explosion | Too many states | Verification challenge | Requires abstraction |
| **Symbolic Execution** | Exploring code with symbolic values for all inputs | Path exploration with unknowns | Variable symbolism | Program verification | Finds bugs systematically |
| **Taint Analysis** | Tracking information flow from untrusted sources | Data flow tracking | Information trail | Security | Finds data leaks |
| **Temporal Logic** | Logic reasoning about time and ordering | Time-aware logic | Sequence specification | Model checking | LTL and CTL |
| **Theorem Proving** | Mechanically constructing formal proofs | Automated proving | Logical deduction | Mathematics, verification | Constructive proof |
| **Total Correctness** | Program terminates and is correct | Termination and correctness | Guaranteed termination | Strong guarantee | Hardest to prove |

---

## Graphics & Rendering

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **3D Rendering** | Generating 2D images from 3D scene descriptions | Converting 3D to 2D images | 3D-to-pixel pipeline | Games, visualization, film | 3D to 2D conversion |
| **Ambient Light** | Uniform background illumination | Base lighting | Even illumination | Simple lighting model | Unrealistic alone |
| **Ambient Occlusion** | Darkening areas that receive less indirect light | Crevice shadowing | Indirect shadow approximation | Realism | Offline computation |
| **Anti-Aliasing** | Reducing jagged edges in rasterized images | Edge smoothing | Staircase removal | Image quality | Sampling trade-off |
| **Batching** | Combining multiple meshes into fewer draw calls | Mesh combining | Grouped draw calls | GPU performance | Reduces CPU-GPU overhead |
| **Bloom** | Glow effect around bright areas | Light bleed glow | Bright halo | HDR rendering | Simulated overexposure |
| **Canvas 2D** | Browser 2D drawing API | 2D pixel drawing | Simple graphics API | 2D games, charts | Not for 3D |
| **Compute Shader** | General-purpose GPU computation program | GPU computation | Parallel GPU processing | GPGPU, physics | Not graphics-specific |
| **CUDA** | NVIDIA GPU programming platform | GPU programming model | Parallel kernel | AI/ML, NVIDIA GPUs | Industry standard |
| **Culling** | Skipping geometry that cannot be seen | Hiding invisible geometry | Exclusion | Rendering performance | Frustum, back-face, occlusion |
| **Depth of Field** | Blurring objects outside the focal range | Camera focus simulation | Focal blur | Camera effect | Shallow focus |
| **DirectX** | Microsoft's graphics API for Windows | Windows graphics API | Game graphics on Windows | Windows games | Proprietary |
| **Double Buffering** | Rendering to a back buffer while displaying the front | Smooth display pipeline | Flicker prevention | All real-time graphics | Standard technique |
| **Fragment Shader (Pixel Shader)** | GPU program determining per-pixel color | Pixel coloring program | Per-pixel computation | Color output | Determines final pixel color |
| **Frame Rate** | Frames rendered per second | Animation smoothness | FPS | Performance | 60 FPS is standard target |
| **Framebuffer** | Off-screen render target in GPU memory | Off-screen canvas | Render target | Effects, post-processing | Off-screen rendering |
| **Frustum Culling** | Discarding geometry outside the view frustum | Off-screen exclusion | Outside-view removal | Rendering performance | Coarse culling |
| **FXAA (Fast Approximate Anti-Aliasing)** | Screen-space post-process anti-aliasing | Edge-detect smoothing | Post-process anti-aliasing | Fast anti-aliasing | Fast but approximate |
| **Geometry Shader** | GPU stage generating additional primitives | Geometry generator | Extra geometry | Advanced rendering | Creates geometry on GPU |
| **GPU (Graphics Processing Unit)** | Specialized processor for massively parallel computation | Graphics processor | Parallel processor | Graphics, AI, simulation | Thousands of small cores |
| **IBO (Index Buffer Object)** | GPU buffer storing vertex indices | Index array on GPU | Index GPU store | Rendering | References vertices |
| **Instancing** | Rendering many copies of the same mesh efficiently | Batch-render identical objects | Same geometry, different data | Performance | Reduces draw calls drastically |
| **Lighting** | Simulating illumination in a scene | Light simulation | Illumination model | All 3D graphics | Critical for realism |
| **LOD (Level of Detail)** | Using simpler geometry for distant objects | Simplify distant objects | Distance-based simplification | Rendering performance | Distant objects need less detail |
| **Metal** | Apple's native low-level graphics API | Apple graphics API | Apple-native graphics | iOS, macOS | Best performance on Apple |
| **Motion Blur** | Trailing effect on fast-moving objects | Speed blur | Movement trail | Camera effect | Improves perceived smoothness |
| **MSAA (Multisample Anti-Aliasing)** | Anti-aliasing by taking multiple sub-pixel samples | Multi-sample smoothing | Subpixel sampling | Real-time anti-aliasing | GPU built-in; common choice |
| **Normal Map** | Texture encoding per-texel surface normals | Surface normal texture | Fake relief map | Lighting realism | Creates apparent detail without geometry |
| **Occlusion Culling** | Not rendering objects hidden behind other objects | Hidden-object skip | Blocked-object removal | Rendering performance | More precise than frustum culling |
| **OpenGL** | Open cross-platform graphics API | Cross-platform graphics API | Draw interface | Real-time graphics | Older but stable |
| **Parallax Mapping** | Enhanced normal mapping simulating surface depth | Depth illusion texture | Parallax depth effect | Advanced surface rendering | More realistic than normal maps |
| **Path Tracing** | Monte Carlo light simulation with full global illumination | Photorealistic light simulation | Global illumination | Film VFX, photorealistic | Very slow; offline rendering |
| **Point Light** | Light emitting equally in all directions from a position | Omnidirectional local light | Spreading rays | Interior lighting | Distance-based falloff |
| **Rasterization** | Converting 3D geometry to 2D pixel fragments | 3D to pixels | Pixel projection | Real-time graphics | Standard approach |
| **Ray Tracing** | Simulating individual light rays for realism | Realistic light simulation | Ray following | Realistic rendering | Computationally intensive |
| **Render Target** | Texture used as the destination for rendering | Output texture | Rendering destination | Post-processing effects | Alternative to screen |
| **Shader** | Program running on the GPU per vertex or fragment | GPU mini-program | Parallel GPU code | All real-time graphics | Vertex and fragment stages |
| **Shadow** | Region blocked from a light source | Light absence area | Dark area | Realism | Expensive to compute |
| **Shadow Mapping** | Rendering depth from the light's perspective | Depth-from-light | Light-view depth | Real-time shadows | Standard technique |
| **Specular Map** | Texture controlling per-texel shininess | Shininess control texture | Material shininess | Realistic surfaces | Per-texel specularity |
| **SSAA (Supersampling Anti-Aliasing)** | Rendering at higher resolution then downsampling | High-res downsample | Oversampling | Best quality anti-aliasing | Most expensive |
| **SVG (Scalable Vector Graphics)** | XML-based vector graphics format | Scalable vector art | Mathematical shapes | Web graphics, icons | Resolution independent |
| **Texture** | Image applied to a surface to add visual detail | Surface image | Pattern application | 3D models | Adds visual richness |
| **V-Sync (Vertical Synchronization)** | Synchronizing frame rendering to display refresh | Screen tear prevention | Refresh sync | Display quality | Caps frame rate to refresh rate |
| **VAO (Vertex Array Object)** | Stored configuration of vertex attribute bindings | Vertex format config | Binding state record | Modern OpenGL | Stores vertex format |
| **VBO (Vertex Buffer Object)** | GPU buffer storing vertex data | Vertex data on GPU | GPU vertex store | Rendering | Reduces per-frame upload |
| **Vertex Shader** | GPU program transforming vertex positions | Vertex position program | Per-vertex computation | Geometry transformation | Runs per vertex |
| **Vulkan** | Modern low-overhead explicit graphics API | Direct GPU control | Explicit resource management | High-performance graphics | Requires more code but more control |
| **WebGL** | JavaScript binding for GPU graphics in browser | Browser 3D graphics | Web GPU | Web 3D | OpenGL ES for the web |

---

## Data Engineering & Big Data

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Action** | Eager Spark operation that triggers computation | Result-triggering operation | Computation trigger | Spark | Computes and returns result |
| **Big Data** | Datasets too large for single-machine processing | Massive dataset processing | Petabyte-scale data | Analytics, ML | Requires distributed computing |
| **Block** | Fixed-size chunk of data in HDFS | File chunk | Fixed-size piece | HDFS | Typically 128-256 MB |
| **Cluster** | Multiple coordinated computers | Computer group | Distributed system | Big data | Coordinated nodes |
| **Data Lake** | Repository storing raw data in native format | Raw data storage | Unprocessed data pool | Big data | Schema-on-read |
| **Data Locality** | Processing data where it resides | Co-location of code and data | Moving code to data | Performance | Reduces network transfer |
| **Data Mart** | Focused analytical data subset for a department | Departmental data subset | Specialized mini-warehouse | Business units | Focused dataset |
| **Data Pipeline** | Sequence of automated data processing stages | Automated data flow | Data assembly line | ETL, streaming | Automated data movement |
| **Data Science** | Interdisciplinary field extracting insights from data using statistics, ML, and visualization | Using code and math to answer questions from data | Detective work with data as evidence | Product analytics, research, BI | Intersection of statistics, programming, domain expertise |
| **Data Sink** | Destination for processed data | Data destination | Data consumer | Pipelines | Database, cache, file |
| **Data Source** | Origin of raw data | Data provider | Data origin | Pipelines | Database, API, file system |
| **Data Warehouse** | Centralized repository for analytical queries | Historical analytical database | Analytical database | Business analytics | Optimized for queries |
| **DataFrame** | Spark tabular abstraction | Tabular data structure | Column-organized table | Spark | More optimizable than RDD |
| **DataNode** | HDFS worker storing data blocks | Data storage node | Block store | HDFS | Stores replicated blocks |
| **Dice** | Selecting a sub-cube across multiple dimensions | Multi-dimensional filter | Multi-axis selection | OLAP analysis | Select many dimensions |
| **Dimension Table** | Descriptive attribute table in a star schema | Categorization table | Context data | Analytics | Degenerate dimensions |
| **Dimensional Modeling** | Organizing data warehouse into facts and dimensions | Fact-dimension structure | Star or snowflake | Data warehouse | Business-oriented |
| **Drill Down** | Navigating to more detailed data | Going deeper | More specific | OLAP analysis | Slice operation |
| **ELT (Extract, Load, Transform)** | Loading raw data first then transforming in the warehouse | Load then transform | Modern pipeline | Cloud data warehouses | Newer approach |
| **ETL (Extract, Transform, Load)** | Extracting, transforming, then loading data | Data integration pipeline | Data ingestion | Data warehousing | Traditional approach |
| **Fact Table** | Table of numerical metrics with foreign keys to dimensions | Event/measurement table | Measurement record | Analytics | Foreign keys to dimensions |
| **Hadoop** | Open-source distributed processing framework | Big data framework | MapReduce framework | Large clusters | HDFS + MapReduce |
| **HDFS (Hadoop Distributed File System)** | Distributed file system for big data | Distributed file storage | Block-distributed store | Hadoop | Blocks + replication |
| **Job** | Complete distributed computation | Full computation | End-to-end operation | Distributed system | Multiple stages |
| **Lakehouse** | Architecture combining data lake and warehouse | Hybrid lake and warehouse | Best of both | Modern analytics | ACID + flexibility |
| **MapReduce** | Distributed computation framework using map and reduce | Map-then-reduce processing | Parallel map-aggregate | Big data | Hadoop implementation |
| **Master** | Coordination node in a cluster | Cluster coordinator | Control node | Cluster | Distributes work |
| **NameNode** | HDFS master tracking file system metadata | File system master | Directory master | HDFS | Single point of failure without HA |
| **Node** | Single machine in a cluster | Cluster member | Individual processor | Cluster | CPU, memory, disk |
| **OLAP (Online Analytical Processing)** | Analytical query processing on multi-dimensional data | Analysis-optimized queries | Multi-dimensional analysis | Business intelligence | Cube-based |
| **OLTP (Online Transaction Processing)** | Real-time transactional processing for operational data | Transaction-optimized database | Current operational data | Operational systems | Optimized for fast writes |
| **Partition** | Data division processed in parallel | Parallel chunk | Distributed unit | Spark, Kafka | Enables parallel processing |
| **Pivot** | Rotating dimensions for a new view | Dimension rotation | Axis reorganization | Excel, OLAP | Reorganizes cube axes |
| **Rack Awareness** | Placing replicas across racks for fault tolerance | Physical topology awareness | Hardware layout | HDFS, Hadoop | Optimizes replication placement |
| **Replication Factor** | Number of copies per data block | Data redundancy count | Copies | Fault tolerance | Default 3 in HDFS |
| **Resilient Distributed Dataset (RDD)** | Spark's immutable distributed collection | Distributed immutable collection | Fault-tolerant collection | Spark | Foundation of Spark |
| **Roll Up** | Aggregating to a higher level summary | Going higher | Less specific | OLAP analysis | Aggregate operation |
| **SCD Type 1** | Overwriting old dimension values on change | Overwrite history | Current value only | Historical loss | No history maintained |
| **SCD Type 2** | Adding new rows to track dimension history | New-row versioning | Versioned history | Full history | More storage required |
| **SCD Type 3** | Storing only previous and current values | Previous + current | Dual tracking | Limited history | Simple implementation |
| **Shuffle** | Redistributing data across partitions | Data redistribution | Network transfer | Performance bottleneck | Expensive; minimize |
| **Slice** | Selecting a subset of one dimension | Single-dimension filter | Plane cut | OLAP analysis | Remove one dimension |
| **Slowly Changing Dimension (SCD)** | Dimension whose attributes change over time | Time-varying attributes | Evolving category | Data warehouse | Multiple strategies |
| **Snowflake Schema** | Normalized form of star schema | Normalized star | Detailed structure | Dimensional model | Storage-efficient but more joins |
| **Spark** | General-purpose distributed computing engine | Fast big data engine | In-memory distributed | Data processing, ML | Much faster than MapReduce |
| **Stage** | Group of parallel tasks in a Spark job | Parallel work phase | Barrier stage | Spark | All tasks run in parallel |
| **Star Schema** | Central fact table surrounded by dimensions | Hub-and-spoke fact | Central fact pattern | Dimensional model | Efficient queries |
| **Task** | Unit of work executed on one node | Work unit | Parallel unit | Distributed computing | Smallest schedulable unit |
| **Transformation** | Lazy operation on a Spark RDD | Deferred operation | Lazy computation | Spark | Creates new RDD |
| **Worker** | Processing node executing tasks | Compute node | Task executor | Cluster | Executes assigned tasks |

---

## Business Intelligence & Analytics

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **A/B Testing** | Statistical comparison of two variants | Controlled variant test | Controlled comparison | Feature evaluation | Requires statistical significance |
| **Analytics** | Systematic analysis of data for insights | Data analysis | Pattern discovery | All domains | Descriptive to prescriptive |
| **Anomaly** | Unusual value significantly deviating from expected | Outlier | Exceptional event | Monitoring, fraud | Alert trigger |
| **Attribution** | Assigning credit to conversion sources | Credit assignment | Source tracking | Marketing | Multi-touch models |
| **Business Intelligence** | Using data to support business decisions | Data for decisions | Business insight engine | Enterprise | Competitive advantage |
| **CAC (Customer Acquisition Cost)** | Cost to acquire one customer | Per-customer acquisition cost | Acquisition expense | Economics | Must be less than LTV |
| **Causation** | Direct causal relationship between variables | Cause-effect relationship | Direct impact | Experiment analysis | Requires experimentation |
| **Churn** | Rate of customers leaving | User loss rate | Abandonment rate | Risk metric | Opposite of retention |
| **Cohort** | Group of users sharing a common characteristic | User group | Behavioral group | Analysis | Time-based grouping |
| **Cohort Analysis** | Analyzing behavior of groups over time | Group lifecycle analysis | Behavior by cohort | User analytics | Lifecycle tracking |
| **Confidence Interval** | Range likely containing the true value | Probability range | Statistical range | Estimation | Uncertainty quantification |
| **Confounding Variable** | Unmeasured variable affecting both variables | Hidden influence | Lurking variable | Causal analysis | Causes false causation |
| **Control Group** | Baseline group receiving no change | Reference group | No-change baseline | A/B testing | Measures absence of effect |
| **Correlation** | Statistical linear relationship between variables | Variable association | Co-movement | Analysis | Correlation is not causation |
| **Dashboard** | Visual real-time display of key metrics | Information display board | Live metric view | Monitoring, reporting | Comprehensive at-a-glance view |
| **Data Mining** | Discovering hidden patterns in large datasets | Pattern discovery | Hidden pattern finder | Exploration | Often unsupervised |
| **Descriptive Analytics** | Summarizing what happened | Historical analysis | What occurred | Reporting | Foundation of BI |
| **Diagnostic Analytics** | Explaining why something happened | Root cause analysis | Why it occurred | Investigation | Root cause analysis |
| **Experiment** | Controlled statistical test comparing variants | Statistical test | Hypothesis test | Validation | Must control for confounders |
| **Forecast** | Predicting future metric values | Future prediction | Extrapolation | Planning | Time-series based |
| **Funnel Analysis** | Tracking user progression through conversion steps | Step-by-step drop-off | Drop-off detection | Conversion analysis | Finds bottlenecks |
| **KPI (Key Performance Indicator)** | Important metric tracking business goals | Success measure | Progress indicator | Reporting | Tracks business objectives |
| **LTV (Lifetime Value)** | Total revenue expected from a customer | Customer total worth | Revenue per customer | Economics | LTV/CAC ratio matters |
| **Metric** | Quantifiable measure tracked over time | Numerical measure | Data point | Analytics | Tracked over time |
| **Null Hypothesis** | Default assumption of no effect | No-change assumption | Default assumption | Statistical testing | Must be rejected to claim effect |
| **OLAP (Online Analytical Processing)** | Multi-dimensional analytical query processing | Multi-dimensional analysis | Data cube exploration | Business analytics | Interactive exploration |
| **P-value** | Probability of observing result by chance | Random chance probability | Significance level | Statistical testing | Less than 0.05 typically significant |
| **Power** | Probability of detecting a true effect | Test sensitivity | True positive rate | Sample sizing | 80% is typical target |
| **Predictive Analytics** | Using models to predict future outcomes | Future prediction | Forecasting | Forecasting | ML-based |
| **Prescriptive Analytics** | Recommending actions based on predictions | Action recommendation | What to do | Decision support | AI-based recommendations |
| **Regression** | Fitting a model to predict continuous values | Equation fitting | Line fitting | Prediction | Mathematical modeling |
| **Report** | Formal summary of data and findings | Formal data presentation | Documented analysis | Reporting | Static or dynamic |
| **Retention** | Rate of users returning over time | User stickiness | Repeat usage | Product health | Leading indicator of LTV |
| **Sample Size** | Number of observations required for significance | Observation count | Data points needed | Testing | Must be sufficient |
| **Seasonality** | Repeating periodic pattern in data | Cyclical pattern | Seasonal cycle | Forecasting | Annual, weekly, daily |
| **Segment** | Distinct group of users with shared attributes | User category | Distinctive group | Segmentation | Attribute-based |
| **Statistical Significance** | Result unlikely due to random chance | Confidence level | Real vs noise | Testing | p less than 0.05 convention |
| **Time Series** | Sequence of data points indexed by time | Time-ordered data | Chronological sequence | Forecasting, monitoring | With trend and seasonality |
| **Treatment Group** | Group receiving the experimental change | Changed variant | Modified group | A/B testing | Compared to control |
| **Trend** | Long-term directional movement | Direction over time | Consistent movement | Analysis | Increasing or decreasing |

---

## Distributed Systems

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **ACID Model** | Atomicity, Consistency, Isolation, Durability | Traditional transactions | Strong guarantees | Databases | Consistency-focused |
| **Amdahl's Law** | Parallel speedup is limited by the serial fraction | Diminishing parallel returns | Serial fraction ceiling | Parallel computing | Diminishing returns |
| **Asynchronous Replication** | Primary acknowledges before replicas are updated | Non-blocking replication | Lag-allowed update | Performance | Risk of data loss |
| **Bandwidth** | Communication capacity between nodes | Message throughput | Transmission speed | Scaling | Limited resource |
| **BASE Model** | Basically Available, Soft state, Eventually consistent | Relaxed ACID | Availability focus | Distributed systems | Sacrifices strong consistency |
| **Bottleneck** | Slowest resource limiting system throughput | Performance choke point | Slowest part | Optimization | Fix the bottleneck first |
| **Byzantine Fault Tolerance** | Ability to function despite malicious or corrupted nodes | Adversarial-tolerant | Worst-case tolerance | Security-critical | Needs 2f+1 nodes |
| **Byzantine Generals** | Classic problem of agreement with possible traitors | Cooperation despite liars | Fault model | Theory | Foundational thought experiment |
| **CAP Theorem** | Consistency, Availability, Partition Tolerance - choose 2 | Fundamental trade-off | Three-way constraint | System design | Partition tolerance is usually mandatory |
| **Causal Consistency** | Causally related events seen in order | Dependency-ordering | Respects causality | Balance | Between weak and strong |
| **Consensus** | Getting all nodes to agree on a value | Coordinated agreement | Majority decision | Coordination | Fundamental distributed problem |
| **Distributed System** | Multiple computers coordinating as a system | Networked computers | Coordinated machines | All large-scale systems | Inherent complexity |
| **Eventually Consistent** | All replicas converge given enough time | Delayed convergence | Eventual agreement | Availability | AP of CAP |
| **Failure Detection** | Discovering that a node has crashed | Crash detection | Timeout-based | Reliability | Unreliable at its core |
| **Gossip Protocol** | Spreading information peer-to-peer like rumors | Rumor spreading | Viral propagation | Distributed discovery | Eventually consistent |
| **Health Check** | Periodic verification of service availability | Availability probe | Periodic ping | Service discovery | Marks unhealthy nodes |
| **Heartbeat** | Regular alive signal sent between nodes | Liveness check | Periodic pulse | Failure detection | Absence means dead |
| **Lamport Timestamp** | Logical clock for total event ordering | Sequential event numbering | Global counter | Ordering events | Simple mechanism |
| **Latency** | Communication delay between nodes | Message delay | Time to arrive | Performance | Can be significant |
| **Leader Election** | Selecting a coordinator among nodes | Choosing a leader | Consensus role | Coordination | Must be unique |
| **Lease** | Time-limited ownership of a resource | Expiring ownership | Expiring right | Coordination | Self-healing on expiry |
| **Load Balancer** | Distributing traffic across server instances | Traffic distributor | Request splitter | Scalability | Often a single point itself |
| **Logical Clock** | Device ordering events without wall-clock time | Event ordering | Relative order | Distributed ordering | Lamport timestamp |
| **Network** | Communication medium between nodes | Connection | Message passing | Inter-node communication | Unreliable by nature |
| **Network Partition** | Split where nodes cannot communicate | Communication failure | Isolated groups | Failure mode | Split brain |
| **Node** | Individual computer in a distributed system | Single participant | Distributed actor | System component | Independent process |
| **Partition Tolerance** | Functioning despite network partition | Network split tolerance | Isolated operation | Reliability | Must handle splits |
| **Paxos** | Classic consensus algorithm | Classic consensus | Multi-phase voting | Academic, ZooKeeper | Hard to understand; Raft is simpler |
| **Primary Replica** | Main copy that accepts writes | Write destination | Write master | Replication | Single writer |
| **Quorum** | Minimum nodes required to agree | Majority agreement | Voting threshold | Consensus | n/2 + 1 nodes |
| **Raft** | Modern consensus algorithm | Practical consensus | Leader-follower | Practical use | Simpler than Paxos |
| **Replication** | Copying data across multiple nodes | Data mirroring | Synchronized copies | Availability | Consistency trade-off |
| **Resource Contention** | Multiple nodes competing for a resource | Resource conflict | Bottleneck | Performance | Limits scalability |
| **Round Robin** | Cycling through servers in turn | Turn-based distribution | Rotation | Load balancing | Simple but fair |
| **Secondary Replica** | Read-only copy of primary data | Read replica | Backup copy | Replication | Failover candidate |
| **Service Discovery** | Dynamically finding available services | Service locator | Dynamic registry | Microservices | Replaces hardcoding |
| **Service Registry** | Centralized catalog of available services | Service directory | Central authority | Microservices | Health checks |
| **Session Consistency** | Consistency guaranteed within a client session | Per-client ordering | Client view | Practical | Per-client guarantee |
| **Shard Key** | Key determining which shard holds a record | Partition key | Distribution key | Sharding | Choose carefully |
| **Sharding** | Horizontal data partitioning across nodes | Data distribution | Split by key | Scalability | Complex cross-shard queries |
| **Split Brain** | Two cluster partitions each thinking they are primary | Two-leader disaster | Dual leaders | Consistency problem | Requires resolution |
| **Strong Consistency** | All replicas immediately agree after a write | Immediate consistency | Synchronized state | Correctness | CP of CAP |
| **Synchronous Replication** | All replicas updated before acknowledging writes | Blocking replication | Coordinated update | Consistency | Slower but durable |
| **Timeout** | Maximum wait before assuming failure | Decision deadline | Maximum wait | Failure detection | Hard to tune correctly |
| **Vector Clock** | Data structure tracking causality across nodes | Causality tracker | Per-node counter pair | Distributed ordering | Tracks dependencies |
| **Weak Consistency** | Relaxed consistency guarantee | Eventual agreement | Relaxed guarantee | Performance | Weaker than causal |

---

## Type Theory & Category Theory

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Ad Hoc Polymorphism** | Multiple implementations selected by type | Function overloading | Type-based dispatch | Method overloading | Compile-time dispatch |
| **Applicative** | Functor supporting function application inside the context | Wrapped-function applicator | Between functor and monad | Functional programming | More powerful than functor |
| **Category** | Mathematical structure of objects and morphisms | Objects with arrows | Object + transformation | Mathematics | Arrows between objects |
| **Category Theory** | Abstract mathematics of structures and transformations | Structure science | Mathematical abstraction | Advanced math, FP | Universal properties |
| **Contravariance** | Subtype relationship reversal in composition | Reversed subtype | Reverse substitution | Write operations | Safe for parameter types |
| **Covariance** | Subtype relationship preserved in composition | Preserved subtype | Safe substitution | Read operations | List of Dog as List of Animal |
| **Dependent Type** | Type whose definition depends on a runtime value | Value-dependent type | Computation inside types | Proof assistants | Enables machine-checked proofs |
| **Dynamic Typing** | Types checked at runtime | Runtime type checking | Late validation | Flexibility | Allows late decisions |
| **Functor** | Structure-preserving map between categories | Category mapping | Structure transformer | Mathematics | Preserves composition |
| **Functor (Programming)** | Mappable container type | Value wrapper | Mappable container | Haskell, C++ | Composable effects |
| **Generic Type** | Type parameterized by another type | Template type | Reusable type | Generics | Type variable |
| **Gradual Typing** | Mixing static and dynamic typing | Optional type annotations | Flexible typing | TypeScript, Python | Practical migration path |
| **Intersection Type** | Value satisfying multiple types simultaneously | Both-and type | Combined requirements | Structural typing | Composes types |
| **Invariance** | No subtype relationship in generic context | Strict equality | No substitution | Mutable generics | List of T strictly typed |
| **Method Overloading** | Multiple methods with same name, different signatures | Name reuse for types | Type-based selection | Polymorphism | Compile-time dispatch |
| **Method Overriding** | Subclass replacing superclass method implementation | Implementation replacement | Runtime dispatch | Inheritance | Virtual/dynamic dispatch |
| **Monad** | Abstraction for sequencing computations with effects | Chainable computation with context | Computation pipeline | Haskell, FP | M a to (a to M b) to M b |
| **Natural Transformation** | Structure-preserving map between functors | Functor-to-functor mapping | Higher-level mapping | Advanced math | Respects composition |
| **Nominal Typing** | Type compatibility by declared name | Name-based compatibility | Explicit declaration | Java, C++ | Declaration required |
| **Object** | Entity in a category | Category element | Atomic entity | Category theory | No internal structure |
| **Parametric Polymorphism** | Generic code parameterized over types | Generic type | Type template | Generics | Same code for all types |
| **Polymorphism** | Code that works with multiple types | Many-form code | Flexible code | Generality | Parametric or ad hoc |
| **Refined Type** | Type with an additional predicate constraint | Constrained type | Narrowed type | Verification | Narrows possibilities |
| **Reification** | Preserving type information at runtime | Runtime type info | Type reflection | Language design | Preferred over erasure |
| **Static Typing** | Types checked at compile time | Compile-time type checking | Pre-execution validation | Safety | Early error detection |
| **Strong Typing** | No implicit type conversion | Strict type rules | No coercion | Safety | Prevents surprises |
| **Structural Typing** | Type compatibility by structure, not name | Structure-based compatibility | Implicit compatibility | Go, TypeScript | Based on members |
| **Subtyping** | Type compatibility relation | Type substitutability | Substitution | Polymorphism | Liskov principle |
| **Type Bound** | Upper or lower limit on a type parameter | Type limit | Constraint | Generic bounds | extends, super |
| **Type Checker** | Tool verifying type correctness | Type verification | Compatibility checker | Compilation | Catches type errors |
| **Type Constraint** | Restriction placed on a type parameter | Bounded type | Type requirement | Generics | where T Comparable |
| **Type Erasure** | Removing generic type information at runtime | Compile-time-only generics | Runtime type loss | Java generics | Performance trade-off |
| **Type Inference** | Deducing types from context without annotations | Automatic typing | Smart deduction | Modern languages | Reduces annotations |
| **Type System** | Rules classifying values and checking usage | Type classification | Value categories | Programming | Prevents errors |
| **Type Theory** | Mathematical study of types | Type mathematics | Formal foundation | Formal verification, PLT | Dependent types |
| **Type Variable** | Placeholder type in a generic | Type placeholder | Parameterization | Generics | T in List of T |
| **Union Type** | Value being one of several types | Either-or type | Multiple possibilities | TypeScript, Rust | Sum type |
| **Variance** | How generic type relationships relate to base type | Parameter variance | Relationship rules | Generics | Covariance, contravariance |
| **Weak Typing** | Implicit automatic type conversion | Loose coercion | Automatic conversion | Flexibility | Error-prone |

---

## Robotics & Automation

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Actuator** | Device converting energy to mechanical motion | Motor | Movement controller | Robotics | Hydraulic, pneumatic, electric |
| **Autonomy Level** | Degree of automation (SAE L0-L5) | Automation degree | Independence level | Autonomous vehicles | L0 manual; L5 fully autonomous |
| **Behavior Tree** | Hierarchical task execution structure | Task hierarchy | Behavioral structure | Game AI, robotics | Reusable behaviors |
| **Camera** | Visual sensor capturing images or video | Image capture device | Vision input | Robotics, computer vision | RGB-D, stereo |
| **Control** | Executing planned actions via actuators | Physical action execution | Implementation stage | Robotics | Reactive |
| **Control Loop** | Closed feedback control cycle | Continuous adjustment loop | Closed-loop system | Robotics | Sensor-actuator-sensor |
| **Derivative Control** | Rate-of-change-based correction | Predictive correction | Future anticipation | PID control | D term |
| **Dynamics** | Motion analysis including forces | Force-based motion | Physics-of-motion | Robot control | More complex than kinematics |
| **Feature Detection** | Finding distinctive points in images | Landmark identification | Point finding | Computer vision | Corners, edges, blobs |
| **Forward Kinematics** | Computing end-effector position from joint angles | Angle to position | Direct calculation | Visualization | Straightforward |
| **Image Processing** | Manipulating images to extract information | Image transformation | Pixel operations | Computer vision | Filtering, segmentation |
| **Instance Segmentation** | Identifying and separating individual object instances | Object separation | Individual identification | Computer vision | Distinguishes instances |
| **Integral Control** | Cumulative-error-based correction | Error history correction | Steady-state fixer | PID control | I term |
| **Inverse Kinematics** | Computing joint angles for a desired position | Position to angles | Inverse problem | Motion planning | Hard; multiple solutions |
| **Kinematics** | Motion geometry without forces | Geometry of motion | Position and velocity | Robot control | Forward and inverse |
| **LIDAR (Light Detection and Ranging)** | 3D distance measurement using laser pulses | 3D laser scanner | Range sensing | Autonomous vehicles, mapping | Point cloud output |
| **Localization** | Determining the robot's position in an environment | Finding where you are | Position finding | Navigation | Relative or absolute |
| **Machine Vision** | Computer-based visual analysis | Image analysis system | Visual understanding | Quality control, robotics | Cameras + software |
| **Mapping** | Creating a model of the environment | Environment recording | Space representation | Robotics | 2D, 3D, topological |
| **Motor** | Converts electrical energy to motion | Moving actuator | Energy to motion | Robotics | DC, stepper, servo |
| **Navigation** | Moving from point A to B using planning and control | Autonomous movement | Goal-directed motion | Autonomy | Combines planning and control |
| **Object Detection** | Recognizing and localizing objects in images | Item identification | Object localization | Computer vision | Bounding box + class |
| **Obstacle Avoidance** | Planning paths that avoid collisions | Collision prevention | Reactive evasion | Autonomous systems | Real-time requirement |
| **Path Planning** | Finding a collision-free path from start to goal | Route finding | Navigation route | Autonomous systems | Complex in cluttered environments |
| **Perception** | Sensing and interpreting the environment | Understanding the world | Sensory input | Robotics | Vision, touch, hearing |
| **PID Control** | Proportional-integral-derivative feedback control | Three-term error correction | Balanced feedback | Standard control | P + I + D terms |
| **Planning** | Determining actions to achieve a goal | Deciding what to do | Goal achievement | Autonomy | Deliberative |
| **Pose Estimation** | Determining 3D position and orientation | Finding orientation in 3D | 3D placement | Computer vision | Human, object poses |
| **Proportional Control** | Error-proportional correction | Instantaneous response | Immediate fix | PID control | P term |
| **Robot** | Programmable machine performing physical tasks | Automated machine | Physical computer | Automation | Mechanical + electronic |
| **Robotics** | Science and engineering of robots | Robot technology | Automation science | Manufacturing, service | Interdisciplinary |
| **ROS (Robot Operating System)** | Open-source middleware for robots | Robot framework | Standardized robot platform | Research, development | Industry standard |
| **Semantic Segmentation** | Classifying each pixel by object class | Pixel categorization | Scene understanding | Computer vision | Per-pixel labels |
| **Sensor** | Device detecting physical properties | Measurement device | Data gatherer | Robotics | Camera, LIDAR, ultrasonic |
| **Servo** | Controlled actuator with position feedback | Feedback motor | Precision positioner | Precision robotics | Proportional control |
| **SLAM (Simultaneous Localization and Mapping)** | Building a map while estimating position | Self-mapping navigation | Chicken-and-egg problem | Autonomous robots | Fundamental robotics problem |
| **State Machine** | Discrete-state transition system | Mode switcher | State-based behavior | Automation, robotics | Finite states |
| **Trajectory Planning** | Planning motion with velocity and acceleration | Timed path planning | Smooth motion profile | Robot control | Includes velocity constraints |
| **Ultrasonic Sensor** | Distance measurement using sound | Sound-based ranging | Proximity detection | Robotics | Cheap; limited range |

---

## Quantitative Finance & Trading

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Algorithmic Trading** | Computer-executed trading strategies | Automated trading | Algorithm-based decisions | High-frequency, systematic | Speed-critical |
| **Alpha** | Excess return above a benchmark | Outperformance | Edge over market | Performance | Manager skill measure |
| **Arbitrage** | Profiting from identical assets priced differently | Risk-free price-gap profit | Price gap exploitation | Multiple markets | Opportunities vanish fast |
| **Asset Allocation** | Distributing investments across asset classes | Investment diversification | Diversification | Risk management | Strategic decision |
| **Backtesting** | Simulating strategy on historical data | Historical test | Past-performance simulation | Validation | Can overfit to history |
| **Beta** | Sensitivity of asset return to market return | Market correlation | Market linkage | Risk | 1.0 means moves with market |
| **Binomial Model** | Tree-based option pricing via state enumeration | Discrete option pricing | State tree enumeration | Options | More flexible than Black-Scholes |
| **Black-Scholes Model** | Continuous-time option pricing formula | Mathematical option valuation | Pricing equation | Options | Revolutionary; many assumptions |
| **Brownian Motion** | Continuous-time random walk process | Random wandering | Continuous randomness | Finance modeling | Foundation of stochastic finance |
| **Call Option** | Right to buy at the strike price | Buy right | Upside capture | Bullish speculation | Profit if price rises above strike |
| **Delta** | Rate of change of option price with respect to underlying | Price sensitivity | First derivative | Greeks | 0 to 1 range |
| **Drift** | Deterministic expected return component | Trend component | Direction bias | Stochastic processes | Deterministic part |
| **Expiration** | Date an option contract expires | Contract deadline | Time limit | Options | Time value decays to zero |
| **Forward** | Custom bilateral future contract | Bilateral agreement | Custom settlement | Derivatives | Not standardized |
| **Forward Testing** | Testing strategy on new out-of-sample data | Out-of-sample test | Real-world test | Validation | Better indicator than backtest |
| **Futures** | Obligatory standardized forward contract | Binding forward | Exchange-traded obligation | Derivatives, hedging | Standardized exchange-traded |
| **Gamma** | Rate of change of delta with respect to underlying | Delta sensitivity | Curvature | Greeks | Convexity |
| **Hedge** | Offsetting position to reduce risk | Risk protection | Offsetting position | Risk management | Reduces risk exposure |
| **Hedging Strategy** | Plan for reducing risk exposure | Protection plan | Risk reduction | Risk management | Dynamic or static |
| **High-Frequency Trading (HFT)** | Ultra-low-latency algorithmic trading | Microsecond trading | Speed-based edge | Market making, arbitrage | Co-location critical |
| **Leverage** | Using borrowed capital to amplify exposure | Magnified exposure | Amplified risk | Advanced trading | Can lose more than invested |
| **Long Position** | Owning a security expecting it to rise | Bullish bet | Buy and hold | Basic investment | Profit if price rises |
| **Margin** | Borrowing from a broker to trade | Broker credit | Collateralized loan | Leveraged trading | Interest cost applies |
| **Margin Call** | Broker demanding more collateral | Collateral demand | Forced safety | Risk | Triggers forced selling |
| **Market Making** | Providing liquidity by quoting bid and ask | Setting buy and sell prices | Spread-based liquidity | Exchanges | Requires risk management |
| **Options** | Right but not obligation to buy or sell at strike price | Choice contract | Right without obligation | Hedging, speculation | Call or put |
| **Overfitting** | Fitting strategy to noise rather than signal | Curve fitting | Memorizing data | Problem | Validation prevents |
| **Portfolio** | Collection of investments | Investment mix | Diversified holdings | Wealth management | Risk-return balance |
| **Premium** | Price paid to purchase an option | Option cost | Upfront payment | Options | Paid to seller |
| **Put Option** | Right to sell at the strike price | Sell right | Downside protection | Bearish speculation | Profit if price falls below strike |
| **Quantitative Finance** | Applying mathematical models to finance | Mathematical finance | Formula-based finance | Algorithmic trading | Physics and math to finance |
| **Rho** | Option sensitivity to interest rate changes | Rate sensitivity | Duration effect | Greeks | Less critical than others |
| **Risk Management** | Identifying, measuring, and mitigating risk | Controlling losses | Loss prevention | All finance | VaR, stress testing |
| **Sharpe Ratio** | Risk-adjusted return measure | Return per unit of risk | Efficiency ratio | Performance evaluation | Higher is better |
| **Short Position** | Borrowed and sold security expecting price to fall | Bearish bet | Borrow and sell | Advanced | Profit if price falls |
| **Short Selling** | Selling borrowed securities | Going short | Borrowed sale | Advanced strategy | Risky; unlimited loss |
| **Stochastic Process** | Random process evolving over time | Randomness model | Probabilistic evolution | Finance modeling | Brownian motion |
| **Strike Price** | Price at which an option can be exercised | Exercise price | Target price | Options | Fixed in contract |
| **Swap** | Contract exchanging cash flows | Cash flow exchange | Flow exchange | Interest/currency derivatives | Custom terms |
| **Theta** | Rate of option value decay over time | Time decay | Daily decay | Greeks | Negative for buyers |
| **Trading** | Buying and selling financial securities | Market transactions | Buy-sell activity | Finance | Seeks profit |
| **VaR (Value at Risk)** | Maximum expected loss at a confidence level | Worst expected loss | Risk quantification | Risk management | 95% or 99% confidence |
| **Vega** | Option sensitivity to implied volatility | Volatility sensitivity | Vol impact | Greeks | Positive for buyers |
| **Volatility** | Magnitude of random fluctuation | Randomness magnitude | Uncertainty | Processes | Diffusion term |

---

## Specialized & Emerging Technologies

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **3D Modeling** | Creating 3D digital models | Digital sculpting | Geometric modeling | Design, games, VFX | Mesh or parametric |
| **5G** | Fifth-generation wireless mobile standard | Next-gen mobile network | Faster lower-latency wireless | Mobile networks | 10 Gbps+ speeds |
| **Agent-Based Modeling** | Simulating autonomous agents to study emergent behavior | Individual actor simulation | Bottom-up emergence | Social, biological, logistics | Bottom-up simulation |
| **Augmented Reality (AR)** | Overlaying digital content on the physical world | Digital overlay on reality | Real + virtual | Mobile apps, industrial | See-through display |
| **Autonomous Vehicles** | Vehicles navigating without human input using sensors, AI, and control systems | Cars or robots that drive themselves using cameras, LIDAR, and AI | Robot driver behind the wheel | Robotaxis, trucking, agriculture, warehouse logistics | SAE levels L0-L5; full autonomy (L5) remains unsolved as of 2025 |
| **Bitcoin** | Peer-to-peer cryptocurrency using Proof-of-Work blockchain | Digital peer-to-peer money | First blockchain | Store of value, transactions | First blockchain |
| **Blockchain** | Distributed append-only ledger using cryptographic links | Distributed tamper-resistant ledger | Shared immutable record | Cryptocurrency, supply chain | Immutable record |
| **CAD (Computer-Aided Design)** | Software for precision design | Design software | Digital blueprint | Engineering, architecture | 2D and 3D modeling |
| **Collaborative Filtering** | Recommending items based on user similarity | User-based suggestions | Similarity matching | Recommendation systems | User-item matrix |
| **Computer Vision** | AI-based image and video understanding | Machine sight | Visual AI | Robotics, autonomous vehicles | Deep learning-based |
| **Consensus Mechanism** | Protocol for distributed blockchain nodes to agree on valid state | The voting system a blockchain uses so all participants agree | Democratic ledger agreement | Blockchain integrity, double-spend prevention | Main variants: PoW energy-heavy and PoS stake-based |
| **Content-Based Filtering** | Recommending items based on item attributes | Attribute-based suggestions | Feature matching | Recommendation systems | Item-item similarity |
| **DALL-E** | OpenAI text-to-image generation model | Creative AI image maker | Text to picture | Image synthesis | Diffusion-based |
| **DeFi (Decentralized Finance)** | Financial services built on blockchain without intermediaries | Crypto-native financial services | Trustless trading | Financial innovation | Smart-contract based |
| **Digital Twin** | Virtual real-time replica of a physical system | Virtual copy of reality | Real-time reflection | Manufacturing, cities, infrastructure | Simulation and monitoring |
| **Edge Computing** | Processing data at or near the data source | Near-user processing | Distributed edge | Real-time IoT, low latency | Reduced round-trip latency |
| **Entanglement** | Correlated quantum states acting non-locally | Quantum correlation | Linked qubits | Quantum advantage | Non-local correlation |
| **Ethereum** | Blockchain with Turing-complete smart contract capability | Programmable blockchain | Turing-complete ledger | Smart contracts, DeFi, NFTs | Turing-complete |
| **Few-Shot Learning** | Learning from only a few labeled examples | Rapid learning from few examples | Adaptation from examples | LLMs, low-data regimes | In-context learning |
| **Fog Computing** | Intermediate computing layer between edge and cloud | Hierarchical computing layer | Between edge and cloud | IoT, latency-sensitive | Optimization layer |
| **Generative AI** | AI creating novel content from learned distributions | Creative AI | Content generator | Images, text, code | Transformer or diffusion-based |
| **GPU Computing (GPGPU)** | Using graphics processors for general-purpose parallel computation | Running scientific calculations on a GPU | Massively parallel number cruncher | AI/ML training, simulation, encoding, cryptomining | Enabled the deep learning revolution; CUDA is the dominant platform |
| **High-Performance Computing (HPC)** | Large-scale parallel supercomputer systems for demanding scientific workloads | Supercomputers for science | Industrial-grade computing cluster | Climate modeling, genomics, aerospace CFD | Petaflop+ scale; MPI for inter-node communication |
| **Internet of Things (IoT)** | Network of connected physical devices | Connected smart devices | Ubiquitous computing | Smart homes, industrial | Billions of devices |
| **Mixed Reality (MR)** | Blending real and virtual interactive environments | Interactive hybrid reality | Real + virtual interaction | AR + VR spectrum | Advanced interaction |
| **Natural Language Processing** | AI for understanding and generating human language | Language AI | Text and speech understanding | Chatbots, translation, search | Transformer-based |
| **Neural Rendering** | AI-based rendering using learned representations | Learning-based rendering | Neural graphics | VFX, novel view synthesis | Emerging field |
| **NFT (Non-Fungible Token)** | Unique cryptographic token representing digital ownership | Unique digital asset certificate | Unique digital ownership | Art, collectibles | Blockchain-based |
| **Prompt Engineering** | Designing inputs to elicit desired LLM outputs | Query optimization for AI | Instruction design | LLM usage | Part art, part science |
| **Proof-of-Stake (PoS)** | Blockchain consensus selecting validators proportional to staked cryptocurrency | Earn the right to validate by locking up coins as collateral | Economic skin-in-the-game voting | Ethereum 2.0, Cardano, Solana | Far more energy-efficient than PoW |
| **Proof-of-Work (PoW)** | Blockchain consensus requiring miners to find a hash below a difficulty target | Miners race to solve a puzzle; winner adds the block | Computational lottery for block rights | Bitcoin, Litecoin | Energy-intensive by design |
| **Quantum Algorithm** | Algorithm designed for quantum computers | Quantum computation | Parallel quantum paths | Factoring, search | Shor's, Grover's |
| **Quantum Computing** | Computing using quantum mechanical phenomena | Quantum processing | Probabilistic quantum bits | Future computing, cryptography | Fundamentally different paradigm |
| **Qubit** | Quantum bit | Quantum unit of information | Superposition | Quantum computation | Can be 0, 1, or both |
| **Recommendation System** | System suggesting relevant items to users | Item suggestion engine | Personalization engine | Netflix, Amazon, Spotify | Collaborative or content-based |
| **Simulation** | Modeling complex systems to predict behavior | Virtual experimentation | System emulation | Science, engineering, gaming | Predicts outcomes |
| **Smart Contract** | Self-executing code deployed on a blockchain | Blockchain code that runs automatically | Automatic contract | DeFi, agreements | Immutable once deployed |
| **Spatial Computing** | Computing systems aware of physical 3D space | Location-aware computing | Space-aware interaction | AR/VR, robotics | Emerging field |
| **Stable Diffusion** | Open-source text-to-image diffusion model | Open-source image generator | Denoising diffusion | Image generation | Diffusion model |
| **Superposition** | Qubit existing in multiple states simultaneously | Quantum multiple states | Multiple states at once | Quantum advantage | Collapses on measurement |
| **Virtual Reality (VR)** | Fully immersive simulated 3D environment | Total immersion simulation | Complete virtual immersion | Gaming, training, therapy | Total immersion |

---

## Geospatial Information Systems (GIS)

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **ArcGIS** | Esri's proprietary professional GIS platform | Industry-standard professional GIS | Enterprise GIS | Enterprise GIS | Proprietary; widely used |
| **Aspect** | Direction a slope faces | Slope facing direction | Downslope direction | Topographic analysis | North-facing vs south-facing |
| **Buffer** | Creating a zone of specified distance around a feature | Distance expansion zone | Zone creation | Proximity analysis | Fixed or variable width |
| **Clip** | Cutting features to a boundary extent | Feature trimming | Boundary constraint | Analysis | Output within bounds |
| **Cold Spot** | Area with a statistically significant cluster of low values | Low-value cluster | Sparse area | Spatial analysis | Opposite of hotspot |
| **Contour Line** | Line connecting points of equal elevation | Height contour | Equal-height line | Topographic maps | Spacing indicates steepness |
| **Coordinate System** | Mathematical framework for defining positions | Position reference system | Geometry reference | Mapping, navigation | UTM, WGS84, state plane |
| **Delaunay Triangulation** | Triangulation maximizing minimum angles of triangles | Optimal triangle mesh | Quality triangle mesh | Analysis, visualization | Dual of Voronoi |
| **Digital Elevation Model (DEM)** | Raster grid of terrain elevation values | Height map | Elevation grid | Topography, hydrology | Raster format |
| **Dissolve** | Merging adjacent features sharing an attribute | Boundary removal | Feature aggregator | Simplification | Creates aggregated regions |
| **Geocoding** | Converting addresses to geographic coordinates | Address to location | Address-to-point | Maps, routing | Accuracy varies |
| **Geodatabase** | Relational database for spatial data | Spatial relational database | Integrated spatial storage | Enterprise GIS | Supports complex relationships |
| **GeoJSON** | JSON-based format for geographic features | Web-friendly map format | JSON-based features | Web GIS | Modern open standard |
| **GIS (Geographical Information System)** | System for capturing, storing, and analyzing spatial data | Map analysis tool | Location-based analysis platform | Urban planning, mapping | Combines maps and data |
| **Hillshade** | Raster showing terrain illumination from a sun angle | Shaded relief map | Sun-lighting simulation | Visualization | Creates 3D appearance |
| **Hotspot** | Area with statistically significant cluster of high values | High-value cluster | Concentration area | Crime, disease, retail analysis | Statistically significant |
| **Interpolation** | Estimating values at unmeasured locations | Value estimation | Gap filling | Analysis | Various methods |
| **Intersect** | Finding overlapping areas between features | Overlap detection | Common regions | Analysis | Creates intersection features |
| **Isoline** | Line connecting points of equal value | Equal-value line | Contour concept | Visualization | Temperature, pressure |
| **Kriging** | Geostatistical spatial interpolation | Statistical interpolation | Optimal value estimation | Geostatistics | Kriging variance |
| **Local Indicators of Spatial Association (LISA)** | Per-location spatial clustering statistics | Local cluster measure | Per-location statistic | Hotspot detection | Getis-Ord Gi* |
| **Mercator Projection** | Conformal cylindrical map projection | Classic world map | Familiar but distorted at poles | Navigation, web maps | Distorts polar regions |
| **Moran's I** | Global spatial autocorrelation statistic | Clustering measure | Spatial pattern metric | Spatial analysis | Global measure |
| **Network Analysis** | Analyzing connected feature networks | Route and flow analysis | Graph-based spatial | Routing, utilities | Shortest path, allocation |
| **OpenStreetMap** | Crowd-sourced open map database | Community-built maps | Volunteer-created map | Free mapping | Open license |
| **Overlay** | Combining multiple spatial layers | Layer combination | Layer stacking | Analysis | Creates new features |
| **Projection** | Mathematical transformation from 3D earth to 2D map | Globe flattening | Globe to flat map | Cartography | Distortion inevitable |
| **Proximity Analysis** | Finding features within distance of other features | Nearness analysis | Distance calculation | Analysis | Nearest neighbor |
| **QGIS** | Open-source desktop GIS software | Free GIS software | Desktop GIS | Analysis, visualization | Free alternative to ArcGIS |
| **Quadtree** | Recursive 2D spatial partitioning structure | 2D recursive partitioner | Hierarchical 2D division | Spatial indexing | Balanced tree |
| **R-tree** | Spatial index for multi-dimensional bounding boxes | N-dimensional spatial index | Overlapping regions | Spatial databases | Common GIS spatial index |
| **Raster Data** | Grid-based pixel data representing continuous phenomena | Pixel grid | Continuous coverage | Satellite imagery, elevation | DEM, orthoimagery |
| **Reverse Geocoding** | Converting coordinates to an address | Location to address | Coordinates-to-address | Maps, location services | Finding nearest address |
| **Routing** | Finding an optimal path through a network | Best-path finding | Route optimization | Navigation, logistics | Time or distance cost |
| **Service Area** | Area reachable within time or distance from a location | Coverage zone | Reachable area | Accessibility, planning | Allocation analysis |
| **Shapefile** | Esri proprietary multi-file GIS vector format (.shp, .dbf, .prj, .shx) | The dominant file format for storing map features like roads, buildings, and regions | Multi-file map feature container | GIS data exchange, legacy systems | Industry-standard despite age; all component files must stay together |
| **Slope** | Measure of surface steepness | Incline angle | Gradient | Terrain analysis | Percent or degrees |
| **Spatial Autocorrelation** | Tendency for nearby values to be similar | Geographic dependency | Clustering tendency | Spatial analysis | Tobler's first law of geography |
| **Spatial Data** | Data with a geographic location component | Location-tagged data | Coordinates + attributes | GIS, mapping | Latitude, longitude |
| **Spatial Index** | Index accelerating geographic feature queries | Location accelerator | Fast spatial search | Database queries | Quadtree, R-tree |
| **Spatial Join** | Combining tables based on spatial relationship | Location-based table join | Position-based link | Analysis | Rather than key match |
| **Spatial Query** | Query filtering or analyzing based on geometry | Location-based search | Geometry query | GIS analysis | Within, intersects, contains |
| **Topology** | Rules defining spatial relationships between features | Spatial relationship rules | Adjacency and connectivity | Data quality | Enforces spatial consistency |
| **Union** | Combining all features from multiple layers | Feature merger | Complete coverage | Analysis | All boundaries preserved |
| **Vector Data** | Geometric representation as points, lines, polygons | Geometric shape data | Discrete objects | Feature representation | Roads, buildings, regions |
| **Voronoi Diagram** | Partitioning space into regions nearest to each point | Territory partition | Nearest-point zones | Analysis | Equal distance zones |

---

## Bioinformatics & Computational Biology

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Alignment** | Comparing sequences by matching similar regions | Sequence comparison | Pattern matching | Homology, variation | Multiple or pairwise |
| **Assembly** | Reconstructing genome from short sequencing reads | Genome puzzle solving | Fragment assembly | Genomics | De novo or reference-guided |
| **BAM (Binary Alignment/Map)** | Compressed binary format for sequence alignments | Alignment storage format | Mapped reads | Analysis | Indexed format |
| **Bioinformatics** | Applying computational methods to biological data | Computational biology | Algorithm biology | Genomics, proteomics | Interdisciplinary field |
| **BLAST** | Basic Local Alignment Search Tool for sequence similarity | Sequence similarity search | Database search | Homology finding | Heuristic algorithm |
| **Codon** | Three-nucleotide amino acid code | Triplet genetic code | Protein instruction | Translation | 64 possible codons |
| **Computational Biology** | Modeling biological systems computationally | Biology simulation | System modeling | Drug discovery, evolution | Pattern discovery |
| **Cryo-EM** | Cryo-electron microscopy for structure determination | Frozen-sample imaging | Molecular imaging | Large structure determination | Near-atomic resolution |
| **DNA Sequence** | Sequence of nucleotide bases (ACGT) | Genetic text | ACGT letters | All genomics | Information storage |
| **FASTA** | Sequence comparison and alignment algorithm | Alignment algorithm | Pattern matching | Sequence analysis | Faster than BLAST |
| **FASTQ Format** | Text format storing sequence reads with quality scores | Sequencing output | Read + quality | Raw sequencing data | Denotes base-call confidence |
| **Gene** | DNA segment encoding a functional product | Functional genetic unit | Protein code | Gene expression | Exons + introns |
| **Gene Expression** | Production of protein or RNA from a gene | Gene activation | Transcription + translation | Cell function | Regulated process |
| **Gene Ontology (GO)** | Standardized vocabulary for gene function | Function classification terms | Hierarchical annotation | Analysis, annotation | Controlled vocabulary |
| **Genome** | Complete DNA sequence of an organism | Genetic blueprint | Life code | Human genome | 3 billion base pairs |
| **GFF (General Feature Format)** | Standard format for genomic feature annotation | Genomic annotation format | Feature location | Annotation | Standardized format |
| **GTF (Gene Transfer Format)** | Gene annotation format with exon structure | Gene structure format | Exon-intron model | Gene annotation | Gene-based format |
| **KEGG Pathway** | Database of metabolic and signaling pathways | Pathway map | Biological network | Systems biology | Molecular interaction maps |
| **Microarray** | Technology for simultaneous gene expression measurement | Expression profiling chip | Thousands of genes at once | Cancer, disease | Fluorescence-based |
| **Molecular Docking** | Computationally predicting molecule-receptor binding | Molecule fit simulation | Lock-and-key fitting | Drug design | Computational prediction |
| **Multiple Sequence Alignment (MSA)** | Aligning three or more sequences simultaneously | Multi-sequence comparison | Conservation map | Functional site discovery | Gap insertion needed |
| **Mutation** | Change in a DNA sequence | Genetic change | Error or variation | Evolution, disease | Beneficial or harmful |
| **NCBI** | US national center for biotechnology information | Sequence repository | Multiple databases | Research, reference | Free public resource |
| **Next-Generation Sequencing (NGS)** | High-throughput massively parallel sequencing | Massive parallel sequencing | Billions of reads per run | Research, diagnostics | Faster, cheaper |
| **PDB (Protein Data Bank)** | Public repository of protein 3D structures | Structure repository | 3D coordinate database | Structure research | Free public database |
| **Phylogenetic Tree** | Tree depicting evolutionary relationships | Evolutionary family tree | Branching pattern | Evolution | Rooted or unrooted |
| **Phylogenetics** | Building evolutionary trees from sequence data | Evolutionary history | Tree of life | Evolution | Ancestor reconstruction |
| **Protein** | Functional molecule assembled from amino acids | Molecular machine | Amino acid chain | All cellular function | 3D structure determines function |
| **Protein Structure** | Three-dimensional folding of a protein | Molecular 3D shape | Folding pattern | Function, drug design | Critical for activity |
| **RNA Sequence** | Sequence of RNA nucleotides transcribed from DNA | RNA copy | Single-stranded RNA | Gene expression | Messenger molecule |
| **RNA-seq** | Sequencing-based gene expression measurement | Expression by sequencing | Deep expression profiling | Gene discovery | Single-cell capable |
| **Sanger Sequencing** | Chain-termination DNA sequencing | Traditional sequencing | Fragment ladder reading | Validation, targeted | Accurate but slow |
| **Sequence Alignment** | Arranging sequences to identify regions of similarity | Similarity mapping | Conservation map | Homology, variation | Pairwise or multiple |
| **Sequencing** | Determining the order of nucleotides in DNA | Reading genetics | Chemical decoding | Genomics | NGS, Sanger |
| **Single-Cell RNA-seq** | RNA sequencing at individual cell resolution | Per-cell gene expression | Cell-level profiling | Cell types, heterogeneity | Cell heterogeneity |
| **SNP (Single Nucleotide Polymorphism)** | Single base position variant | Genetic variant | One-base difference | Genetics, GWAS | Common genetic variation |
| **Transcription** | Copying DNA to RNA | Gene reading | DNA to RNA | Gene expression | RNA polymerase-driven |
| **Translation** | Converting RNA sequence to protein | Genetic decoding | Ribosome reading | Gene expression | tRNA-mediated |
| **UniProt** | Comprehensive protein sequence and annotation database | Protein knowledge base | Annotated protein | Protein research | Comprehensive coverage |
| **VCF (Variant Call Format)** | Standard format for genetic variants | Variant representation | SNP and indel format | Variant analysis | Standard bioinformatics format |
| **X-ray Crystallography** | Structure determination via crystal diffraction | Crystal imaging | Atomic position | Structure determination | High resolution |

---

## Systems Administration & IT Operations

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Access Control List (ACL)** | Fine-grained permission rules | Permission specification | Who-can-what list | Security | Granular control |
| **Alert Fatigue** | Desensitization from too many alerts | Alert overload | Notification noise | Problem | Reduces effectiveness |
| **Ansible** | Agentless configuration management tool | Agentless automation | YAML automation | Server configuration | Push-based |
| **APT (Advanced Package Tool)** | Debian-based package manager | Linux package manager | Dependency resolution | Debian/Ubuntu | sudo apt install |
| **Audit** | Reviewing systems and records for compliance | Assessment review | Verification check | Compliance | Internal or external |
| **Backup** | Copy of data for recovery | Safety copy | Emergency recovery | Data protection | Regular backups essential |
| **Business Continuity** | Maintaining operations during disruption | Service continuation | Ongoing operation | Resilience | Critical for enterprise |
| **Certificate** | Digital identity proof | Digital ID | Encryption key proof | Authentication | Trusted by CA |
| **Change Advisory Board (CAB)** | Group reviewing proposed system changes | Change approval | Decision authority | Governance | Change coordination |
| **Change Management** | Formal process for controlling system changes | Change control | Approval process | Stability | Reduces incidents |
| **Compliance** | Meeting regulatory standards | Standard adherence | Requirement meeting | Legal | GDPR, HIPAA, PCI-DSS |
| **Configuration Drift** | Unplanned changes diverging from baseline | Config divergence | System divergence | Problem | Causes inconsistency |
| **Configuration Management** | Managing and tracking system configuration | Config tracking | Version-controlled configs | Infrastructure | Terraform, Ansible |
| **Cron** | Unix task scheduler | Scheduled automation | Time-based execution | Periodic tasks | Crontab specification |
| **Crontab** | Cron job configuration file | Schedule configuration | Task schedule | Scheduling | User and system crontabs |
| **Daemon** | Background service process | Always-running background service | Persistent service | System services | Unix system services |
| **Default Gateway** | Router handling traffic to other networks | Network exit | Inter-network router | Routing | Default route |
| **DHCP Lease** | Temporary IP address assignment | Temporary IP | Time-limited IP | Networking | Renewal needed |
| **DHCP Server** | Server automatically assigning IP addresses | Automatic IP assigner | Dynamic IP allocator | Networking | Lease-based |
| **Differential Backup** | Backup of all changes since last full backup | Since-full-backup | Accumulating changes | Efficiency | Moderate size |
| **Disaster Recovery Plan** | Documented procedure for recovering from failures | Emergency recovery procedure | Crisis response | Business continuity | Documented and tested |
| **DNS Server** | Server resolving domain names to addresses | Name resolver | Address lookup service | Naming | Translation service |
| **Downtime** | Period during which a system is unavailable | Offline time | Service interruption | SLA | Expensive; avoided |
| **Escalation** | Increasing urgency or responsibility level | Priority increase | Urgency elevation | Incident | If not resolved in time |
| **Failover** | Automatic switching to backup on failure | Automatic backup activation | Redundant switch | Reliability | Seamless transition |
| **Firewall** | Network traffic filtering system | Traffic gatekeeper | Access control | Security | Inbound/outbound rules |
| **Full Backup** | Complete copy of all data | Everything backed up | Complete copy | Safety | Large and slow |
| **Group** | Collection of user accounts | User category | Permission group | Access control | Easier management |
| **High Availability** | System designed to remain operational | Continuous operation | Uptime design | SLA | Requires redundancy |
| **Homebrew** | macOS package manager | Mac software installer | Easy installation | macOS | Community-maintained |
| **Idempotent** | Operation producing same result if run multiple times | Safe repeated execution | Same-result-always | Automation | Essential for reliability |
| **Incident Commander** | Person leading incident response | Response leader | Decision maker | Incident response | Coordinates response |
| **Incident Management** | Structured process for handling system failures | Crisis management | Problem response | Operations | Defined procedures |
| **Incremental Backup** | Backup of only changed data since last backup | Changed-data-only backup | Partial backup | Efficiency | Reduces backup time |
| **Intrusion Detection System (IDS)** | Monitoring for attack patterns | Attack detector | Threat monitor | Security | Alerts on suspicious |
| **Intrusion Prevention System (IPS)** | Actively blocking detected attacks | Attack blocker | Active defense | Security | Blocks automatically |
| **IP Address** | Network identifier | Device address | Network location | Networking | Routing target |
| **Journal** | Systemd binary logging system | Modern system log | Binary log format | Logging | journalctl to read |
| **Load Balancer** | Distributing traffic across servers | Traffic distributor | Request splitter | Scalability | Removes single point |
| **Log File** | File recording system events | Event log | System history | Debugging, audit | /var/log/ location |
| **Log Rotation** | Managing log file size via archival | Log management | Archiving old logs | Maintenance | Prevents disk full |
| **Monitoring** | Continuous watching of system health | System watching | Health checking | Operations | Alerts on problems |
| **MTBF (Mean Time Between Failures)** | Average time between failures | Failure frequency | Reliability metric | Performance | Higher is better |
| **MTTR (Mean Time to Repair)** | Average time to restore after failure | Repair speed | Downtime duration | Performance | Lower is better |
| **Network Interface** | Physical or virtual connection to a network | Network adapter | Data link | Networking | Ethernet, WiFi |
| **NTP (Network Time Protocol)** | Synchronizing clocks over a network | Clock sync | Time alignment | Synchronization | Essential for logs and auth |
| **On-Call** | Being available for emergencies | Emergency availability | Duty rotation | Operations | Pager or phone |
| **Package Manager** | Tool for installing and managing software | Software installer | Automated installation | Linux, macOS | apt, yum, brew |
| **Patch** | Security or bug fix update | Fix update | Vulnerability closing | Maintenance | Regular patching |
| **Penetration Testing** | Authorized ethical hacking | Security assessment | Simulated attack | Validation | Professional testing |
| **Permissions** | Access rights to resources | Authorization | What you can do | Security | File, directory, service |
| **Playbook** | Documented procedures for responding to incidents | Response manual | Crisis procedures | Incident response | Faster resolution |
| **Recovery Point Objective (RPO)** | Maximum acceptable data loss | Data loss tolerance | Backup frequency | SLA | Business decision |
| **Recovery Time Objective (RTO)** | Maximum acceptable downtime | Restoration speed goal | Downtime allowance | SLA | Business decision |
| **Redundancy** | Duplicate components preventing single point of failure | Backup systems | Failover components | Reliability | Eliminates single point |
| **Repository (Repo)** | Package source location | Software source | Package location | Package management | Multiple repos possible |
| **Restoration** | Recovering data from backup | Data recovery | Emergency return | Recovery | Time-critical |
| **Role-Based Access Control (RBAC)** | Assigning permissions via roles | Role-based permissions | Group permissions | Enterprise | Easier management |
| **Runbook** | Step-by-step operational procedure | Operations manual | Procedure guide | Training, response | For common tasks |
| **Severity Level** | Classification of incident impact | Impact classification | Crisis urgency | Prioritization | 1-5 or Critical-Low |
| **SLA (Service Level Agreement)** | Contractual service guarantee | Service promise | Legal commitment | Accountability | Penalties for breach |
| **SSH (Secure Shell)** | Encrypted remote terminal protocol | Secure remote login | Encrypted terminal | Administration | Industry standard; port 22 |
| **SSL/TLS** | Encryption protocol | Encryption standard | Secure communication | Web, general | TLS replaced SSL |
| **Sudo** | Executing commands as superuser | Privilege elevation | Elevated command | Linux/Unix | Administrator access |
| **Superuser (Root)** | Unrestricted system access account | System administrator | Full access | Systems | Powerful and dangerous |
| **Syslog** | Standard system logging protocol | System event logging | Standardized log format | Logging | Centralized possible |
| **System Administrator** | Professional managing IT systems | IT professional | Computer caretaker | IT operations | Jack of all trades |
| **System Update** | Updating the operating system | OS update | Patches and features | Maintenance | Regular necessity |
| **Systems Administration** | Managing IT infrastructure | IT system management | IT operations | Enterprise, servers | Critical infrastructure |
| **Upgrade** | Moving to a newer software version | Version update | Major version change | Maintenance | May break compatibility |
| **Uptime** | Percentage of time a system is operational | Running percentage | Availability | SLA | 99.999% is five nines |
| **User Account** | Identity for system access | Login identity | User identity | Authentication | Permissions attached |
| **VPN (Virtual Private Network)** | Encrypted tunnel over public network | Secure tunnel | Encrypted connection | Remote access | Secures traffic |
| **Vulnerability Scan** | Automated discovery of security weaknesses | Security scan | Weakness detection | Security testing | Automated scanning |
| **YUM (Yellowdog Updater Modified)** | RPM-based package manager | Linux package manager | Dependency resolution | RedHat/CentOS | sudo yum install |

---

## Hardware & Computer Architecture

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **BIOS (Basic Input/Output System)** | Legacy firmware for initializing hardware | Boot software | Startup firmware | Older systems | Replaced by UEFI |
| **Bluetooth** | Short-range wireless personal area network | Wireless pairing | Personal wireless | Personal devices | IEEE 802.15.1 |
| **Bus** | Communication pathway between components | Data highway | Interconnect | Architecture | FSB, PCIe |
| **Cache (CPU)** | Fast on-chip memory hierarchy | Ultra-fast memory | Speed buffer | All modern CPUs | L1, L2, L3 levels |
| **Clock Speed** | Number of instruction cycles per second | Processor speed | Cycles per second | Performance | GHz typical |
| **Cooling Solution** | System for removing heat | Heat removal | Temperature control | Thermal management | Air or water |
| **Core** | Independent execution unit in a processor | Single CPU unit | Parallel unit | Multi-core | Simultaneous execution |
| **CPU (Central Processing Unit)** | Main processor executing instructions | Computer brain | Instruction executor | All computing | Executes programs |
| **DRAM (Dynamic RAM)** | Capacitor-based volatile memory | Main system memory type | Refreshed storage | System RAM | Must be refreshed periodically |
| **Ethernet** | Wired network standard | Wired internet | Network connection | Networking | RJ45 connector |
| **Fan** | Active cooling via forced airflow | Cooling fan | Forced air | Temperature control | Dust accumulation risk |
| **HDD (Hard Disk Drive)** | Mechanical rotating magnetic storage | Spinning disk drive | Rotational storage | Capacity storage | Slower, cheaper than SSD |
| **HDMI (High-Definition Multimedia Interface)** | Video and audio transmission interface | Display connector | Content transmission | Video output | High bandwidth |
| **Heat Sink** | Passive metal cooling radiator | Metal heat dissipator | Surface expansion | Passive cooling | Passive heat removal |
| **Instruction Set** | Complete set of CPU operations | Instruction vocabulary | Available operations | Architecture | Defines what CPU can do |
| **IOPS (Input/Output Operations Per Second)** | Rate of discrete storage operations per second | How many storage operations per second | Storage responsiveness gauge | Performance | Random access metric |
| **ISA (Instruction Set Architecture)** | Specification of CPU instructions | Architecture specification | Operation vocabulary | CPU design | x86, ARM, RISC-V |
| **Latency** | Access delay | Response delay | First-byte time | Performance | Milliseconds |
| **Liquid Cooling** | Water-based heat removal system | Water cooling | Advanced heat removal | High-performance | Better than air cooling |
| **Motherboard** | Main circuit board connecting all components | Computer backplane | Component connector | Assembly | Holds CPU, RAM, etc |
| **NVMe (Non-Volatile Memory Express)** | PCIe-attached SSD protocol | Fast SSD protocol | Direct PCIe storage | High performance | Faster than SATA |
| **Overclocking** | Running components above rated specifications | Pushing harder | Frequency overclock | Performance | Stability and heat risk |
| **PCIe (PCI Express)** | High-speed component interconnect | Peripheral connection | Device slot | Hardware | Multiple speed generations |
| **Peripheral** | External or attached device | Attached device | Connected hardware | I/O | Mouse, keyboard, printer |
| **Power Supply** | Converting AC power to regulated DC | Electricity supply | Power converter | All systems | Watts specification |
| **Processor** | Computing engine | Compute chip | Instruction engine | All computing | CPU or GPU |
| **RAID (Redundant Array of Independent Disks)** | Multi-disk configuration for performance or redundancy | Multi-disk strategy | Fault-tolerance configuration | Reliability, performance | Various RAID levels |
| **RAID 0 (Striping)** | Data distributed across disks for speed | No redundancy striping | Speed-only | High-speed storage | One failure loses all |
| **RAID 1 (Mirroring)** | Data duplicated on each disk | Perfect mirror | Exact duplicate | Safety | 50% capacity overhead |
| **RAID 5 (Striping with Parity)** | Data + distributed parity striped across disks | Distributed safety | Recovery possible | Balance | Can survive 1 disk failure |
| **RAID 6** | Data + dual parity striped across disks | Extra safety | 2-disk failure safe | High reliability | Can survive 2 disk failures |
| **RAM (Random Access Memory)** | Volatile working memory | Working memory | Temporary workspace | All computing | Loses data on power off |
| **ROM (Read-Only Memory)** | Non-volatile firmware storage | Permanent instructions | Firmware store | Startup, embedded | Cannot be written normally |
| **SRAM (Static RAM)** | Flip-flop-based volatile memory | Faster expensive RAM | Stable cell | CPU cache | No refresh needed |
| **SSD (Solid State Drive)** | Flash-based storage device | Semiconductor storage | No moving parts | Modern systems | Fast, durable |
| **Thermal Design Power (TDP)** | Maximum heat a chip dissipates at rated speed | Heat output | Watts dissipated | Cooling design | CPU specification |
| **Thermal Paste** | Heat-conductive compound between CPU and heatsink | Thermal interface material | Conductor | Cooling | Reduces thermal resistance |
| **Thread (CPU)** | Hardware execution flow | Parallel execution path | Execution unit | CPU | Hardware threads per core |
| **Throughput** | Data transfer rate | Transfer speed | Bandwidth | Performance | Sequential speed |
| **UEFI (Unified Extensible Firmware Interface)** | Modern firmware replacing BIOS | Modern startup firmware | Advanced initialization | Modern systems | BIOS replacement |
| **Underclocking** | Running below rated specifications | Reducing frequency | Frequency reduction | Power saving | Lower performance |
| **USB (Universal Serial Bus)** | Standard data and power connection | Universal connector | Plug standard | All devices | Multiple versions |
| **Voltage (V)** | Electrical potential | Electrical pressure | Supply level | Systems | Typical 12V CPU |
| **Watts (W)** | Unit of power consumption | Electrical power | Energy rate | Performance | System specification |
| **WiFi** | Wireless local area network | Wireless internet | Radio waves | Connectivity | IEEE 802.11 standard |

---

## Network Protocols

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **A Record** | DNS record mapping hostname to IPv4 address | IPv4 mapping | Domain to IP | DNS | Most common DNS record |
| **AAAA Record** | DNS record mapping hostname to IPv6 address | IPv6 mapping | Domain to IPv6 | DNS | IPv6 support |
| **CNAME Record** | DNS alias pointing to another hostname | Domain alias | Name to name | DNS | Cannot coexist with other records |
| **DHCP (Dynamic Host Configuration Protocol)** | Automatically assigning IP addresses to devices | Automatic IP assignment | Dynamic IP allocator | Network | Lease-based |
| **DKIM (DomainKeys Identified Mail)** | Cryptographic email signing | Email signature | Message authentication | Email security | Proves authenticity |
| **DMARC (Domain-Based Message Authentication)** | Email authentication policy framework | Email authentication policy | Alignment + policy | Email security | Report collection |
| **DNS (Domain Name System)** | Hierarchical name resolution protocol | Internet phone book | Name-to-address | Web browsing | 53 UDP/TCP |
| **DNSSEC** | Cryptographic signing of DNS records | Authenticated DNS | DNS signature | DNS security | Prevents DNS spoofing |
| **FTP (File Transfer Protocol)** | File transfer protocol | File download/upload | File transmission | File sharing | Insecure; prefer SFTP |
| **HTTP (HyperText Transfer Protocol)** | Web communication protocol | Web protocol | Request-response | Web browsing | Stateless; port 80 |
| **HTTP/2** | Multiplexed binary HTTP | HTTP multiplexing | Multiple streams | Performance | Binary framing |
| **HTTP/3** | UDP-based HTTP using QUIC | Faster UDP-based HTTP | QUIC protocol | Modern web | Reduced head-of-line blocking |
| **HTTPS** | HTTP over TLS | Encrypted HTTP | Secure HTTP | Web security | Port 443 |
| **ICMP (Internet Control Message Protocol)** | Diagnostic and error protocol | Network diagnostic | Error reporter | Ping, traceroute | No port numbers |
| **IMAP (Internet Message Access Protocol)** | Email access keeping messages on server | Email access protocol | Server-side email | Email | More capable than POP3 |
| **IP (Internet Protocol)** | Routing and addressing protocol | Network address | Destination delivery | Internet | Connectionless |
| **MX Record** | DNS record specifying mail server | Email routing | Mail server | Email routing | Priority-based |
| **NTP (Network Time Protocol)** | Synchronizing clocks over a network | Clock sync | Time alignment | Synchronization | Essential |
| **POP3 (Post Office Protocol 3)** | Email download deleting from server | Email download | Server deletion | Email | Simple retrieval |
| **Protocol** | Communication standard and rules | Communication rules | Format agreement | All networking | Defines format and sequence |
| **QUIC** | UDP-based low-latency transport protocol | UDP-based fast transport | Modern transport | Performance | Reduced latency |
| **SCP (Secure Copy Protocol)** | Secure file copy over SSH | SSH file copy | Encrypted transfer | File copy | Uses SSH |
| **SFTP (SSH File Transfer Protocol)** | Secure file transfer via SSH | Encrypted file transfer | SSH-tunneled file | Secure file sharing | Secure FTP replacement |
| **SMTP (Simple Mail Transfer Protocol)** | Email transmission protocol | Email sending | Message submission | Email | Outgoing mail; port 25/587 |
| **SNMP (Simple Network Management Protocol)** | Network device monitoring protocol | Device management | Status monitor | Network monitoring | Lightweight |
| **SNMPv1/v2c** | Earlier SNMP with community-string auth | Community-based SNMP | Shared secret | Monitoring | Limited security |
| **SNMPv3** | Secure SNMP with user-based auth | Secure SNMP | Encrypted monitoring | Monitoring | Strong security |
| **SPF (Sender Policy Framework)** | DNS-based list of authorized sending IPs | Authorized sender list | Approved servers | Email security | TXT record |
| **SSH (Secure Shell)** | Encrypted remote access protocol | Secure remote login | Encrypted terminal | Administration | Industry standard; port 22 |
| **TCP (Transmission Control Protocol)** | Reliable connection-oriented transport | Guaranteed delivery | Handshake then deliver | Web, email | Ordered, reliable |
| **TCP/IP** | Internet protocol suite | Network foundation | Packet internet | Internet | Layer 3-4 |
| **Telnet** | Unencrypted remote terminal | Unencrypted terminal | Plain-text login | Legacy only | Insecure; replaced by SSH |
| **TXT Record** | DNS record storing arbitrary text | Text DNS record | Arbitrary data | SPF, DKIM, verification | Verification |
| **UDP (User Datagram Protocol)** | Connectionless unreliable transport | Fast unreliable delivery | Best-effort delivery | Streaming, gaming, DNS | No handshake |

---

## Storage & Persistence

| Term | Technical Description | Non-Technical Explanation | Mental Model | Applications | Important Notes |
|------|----------------------|--------------------------|--------------|--------------|-----------------|
| **Archive** | Long-term infrequently-accessed storage | Deep storage | Slow but cheap | Data warehousing | Cost-optimized |
| **Asynchronous Replication** | Primary acknowledges before replicas update | Non-blocking replication | Lag-allowed update | Performance | Risk of data loss |
| **Backup** | Periodic copy of data for recovery | Safety copy | Emergency copy | Protection | Regular backups essential |
| **Block Storage** | Storage organized into fixed-size blocks | Block-based storage | 4 KB blocks | Physical disk | SAN-style |
| **Bucket** | S3 top-level container | Storage container | Top-level namespace | AWS S3 | Globally unique name |
| **Cache** | Fast intermediate storage holding recent data | Speed layer | Fast lane | Performance | Eviction policy |
| **Capacity** | Total available storage | Storage size | Total gigabytes | Specification | GB, TB, PB |
| **Compression** | Reducing data size | Data shrinking | Smaller files | Storage efficiency | CPU cost for space saving |
| **Database** | Structured persistent data system | Organized data store | Structured storage | Applications | SQL or NoSQL |
| **Deduplication** | Storing unique data once | Duplicate removal | Identical elimination | Storage efficiency | Significant space savings |
| **Encryption** | Encoding data for security | Data protection | Scrambling | Security | Transparent in most systems |
| **File System** | OS-level abstraction organizing storage into a hierarchy of directories, files, and metadata | How the OS organizes data on a disk into folders and files | Hierarchical directory tree | All persistent storage | FAT32, NTFS (Windows), ext4 (Linux), APFS (macOS) |
| **Glacier** | AWS extremely low-cost archival storage | Very cold storage | Slow but cheap | Long-term archival | Hours to retrieve |
| **HDD (Hard Disk Drive)** | Mechanical rotating magnetic storage | Spinning disk drive | Rotational storage | Capacity storage | Slower, cheaper |
| **Hot Spare** | Pre-installed standby replacement drive | Standby replacement | Automatic failover | Reliability | Automatic rebuild |
| **Hot Swap** | Replacing a component while system is running | Live replacement | No-downtime swap | Serviceability | Supported by specific drives |
| **IOPS (Input/Output Operations Per Second)** | Rate of discrete read/write operations a storage device executes per second | How many separate storage operations happen each second | Storage responsiveness gauge | Performance | Random access metric |
| **Key** | S3 object identifier | Object path | Full object path | AWS S3 | Hierarchical-like structure |
| **Latency** | Storage access delay | Wait time | First-byte delay | Performance | Milliseconds, microseconds |
| **Non-Volatile Storage** | Storage retaining data without power | Permanent storage | Disk-like | Persistent data | Slower but persistent |
| **NVMe (Non-Volatile Memory Express)** | PCIe-attached SSD protocol | Fast SSD | Direct PCIe | High performance | Faster than SATA |
| **Object Storage** | Flat namespace storage of unstructured data | File-like blob storage | Flat namespace | Cloud, archives | S3-style |
| **RAID (Redundant Array of Independent Disks)** | Multi-disk configuration for performance or redundancy | Multi-disk strategy | Fault-tolerance configuration | Reliability, performance | Various levels |
| **RAID Controller** | Hardware managing RAID operations | RAID processor | Control logic | Performance | On-board or separate |
| **Replication** | Copying data across systems | Data duplication | Synchronized copies | HA, DR | Synchronous or async |
| **Rotational Latency** | Time waiting for disk sector to rotate under head | Platter rotation wait | Sector arrival | HDD | Half rotation average |
| **RPO (Recovery Point Objective)** | Maximum acceptable data loss | Data loss tolerance | Backup frequency | Disaster recovery | Business decision |
| **RTO (Recovery Time Objective)** | Maximum acceptable downtime | Restoration time | Recovery goal | SLA | Business decision |
| **S3 (Simple Storage Service)** | AWS object storage | Amazon object store | Key-value blob | Cloud storage | De facto standard interface |
| **Seek Time** | Time for HDD head to position over track | Head movement time | Mechanical delay | HDD | Not applicable to SSD |
| **Snapshot** | Point-in-time copy of storage state | Instant copy | Frozen state | Recovery, backups | Quick backup |
| **SSD (Solid State Drive)** | Flash-based storage | Semiconductor storage | No moving parts | Modern systems | Fast, durable |
| **Storage** | System for persisting data | Data saving | Long-term storage | All systems | Various technologies |
| **Synchronous Replication** | Writes complete only after all replicas acknowledge | Blocking replication | Coordinated update | Strong consistency | Slower but durable |
| **Throughput** | Data transfer rate achieved | Transfer speed | Bytes per second | Performance | MB/s, GB/s |
| **Tiering** | Using multiple storage classes by access frequency | Multi-level storage | Hot-warm-cold | Optimization | Cost vs speed |
| **Transfer Rate** | Sustained sequential data speed | Sustained speed | Steady-state bandwidth | Performance | After seek and rotate |
| **Volatile Storage** | Storage losing data on power loss | Temporary storage | RAM-like | Execution | Fast, temporary |

---

---

## Reference Summary

This document is a comprehensive technical reference covering **1332+ terms** across **31 categories** of computer science, software engineering, and adjacent technical disciplines. It is designed for both rapid lookup and systematic study.


### How to Use This Reference

**For learners:** Begin with **Fundamentals → Data Structures → Algorithms** for the core CS foundation. Progress through **ML & AI**, **Security**, and **Cloud & DevOps** for applied engineering depth.

**For practitioners:** Navigate via the Table of Contents. Each entry provides six dimensions: a precise technical definition, an intuitive explanation, a mental model for retention, real-world applications, and key caveats.

**For interview preparation:** Focus on **Data Structures**, **Algorithms**, **Databases**, **Architecture** (including Distributed Systems), and **OS & Systems**.

**For specialists:** Consult **Formal Methods**, **Compilers**, **Type Theory**, **Bioinformatics**, **Quant Finance**, **GIS**, or **Robotics** for domain depth.

### Key Cross-Section Relationships

- **Fundamentals → Data Structures → Algorithms** — Core CS foundation chain.
- **Web Frontend → Databases → Cloud & DevOps → SRE** — Modern full-stack production pipeline.
- **ML & AI → Data Engineering → BI & Analytics** — The data science value chain.
- **Security → Networking → Network Protocols** — Layered network security model.
- **OS & Systems → Hardware → Performance** — The systems programming stack.
- **Formal Methods → Compilers → Type Theory** — Theoretical foundations of programming languages.
- **Distributed Systems → Cloud & DevOps → SRE** — Large-scale reliability engineering.

### Structural Notes

- All entries sorted **alphabetically** within each section for fast lookup.
- Every entry has six fields: **Term**, **Technical Description**, **Non-Technical Explanation**, **Mental Model**, **Applications**, **Important Notes**.
- Cross-section duplication has been minimised; terms appear in their most natural home. Where the same concept genuinely differs by context (e.g., *Stack* as a data structure vs the OS call stack, *Heap* as a data structure vs dynamic memory), separate entries are retained.
- The original **Additional Advanced Topics** miscellany section has been dissolved; all unique terms have been redistributed to their correct dedicated sections.
- A **Web Development — Backend** section was referenced in the original Table of Contents but did not exist in the document; backend concepts are covered across **Databases**, **Architecture**, **Cloud & DevOps**, **Networking**, and **Security**.

