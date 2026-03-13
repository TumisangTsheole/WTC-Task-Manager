# Exercises Documentation

---

## Table of Contents

1. [Algorithm Deconstruction Challenge](#algorithm-deconstruction-challenge)
2. [Exercise — Knowing Where To Start](#exercise--knowing-where-to-start)
3. [CodeBase Exploration Challenge](#codebase-exploration-challenge)
4. [Code Documentation](#code-documentation)
5. [API Documentation](#api-documentation)
6. [README and User Guide Documentation](#readme-and-user-guide-documentation)

---

## Algorithm Deconstruction Challenge

### TaskPriorityManager — Complete Breakdown

---

### 1. Algorithm Sections and Their Purposes

The `calculateTaskScore()` method is a weighted scoring algorithm. It takes a single Task and produces a single integer that represents how urgently that task deserves attention. The higher the number, the more attention it needs.

The method is divided into 5 independent scoring sections. Each section looks at one dimension of the task and either adds or subtracts points. The sections never interact with each other — they just accumulate into a running total.

---

#### Section 1: Base Priority Score (lines 1–4 of the method)

```java
Map<TaskPriority, Integer> priorityWeights = Map.of(
    TaskPriority.LOW, 1,
    TaskPriority.MEDIUM, 2,
    TaskPriority.HIGH, 3,
    TaskPriority.URGENT, 4
);
int score = priorityWeights.getOrDefault(task.getPriority(), 0) * 10;
```

**Purpose:** Establishes the floor score based on how the user rated the task.

**What it does:** Maps each priority level to a weight (1–4), then multiplies by 10 to give the score room to breathe. The `*10` multiplier means priority differences are large enough that urgency bonuses and penalties can adjust the final rank without completely overriding priority.

**Output range:** 10 (LOW) to 40 (URGENT)

**Why `*10` and not `*1`:** If the base score were just 1–4, then an overdue LOW priority task (+30) would score 31 — higher than an URGENT task with no due date (4). Priority would be meaningless. The `*10` scale ensures priority remains the dominant factor unless a task is severely overdue.

---

#### Section 2: Due Date Urgency Bonus

```java
if (task.getDueDate() != null) {
    long daysUntilDue = ChronoUnit.DAYS.between(LocalDateTime.now(), task.getDueDate());
    if (daysUntilDue < 0)       score += 30;  // Overdue
    else if (daysUntilDue == 0) score += 20;  // Due today
    else if (daysUntilDue <= 2) score += 15;  // Due in 2 days
    else if (daysUntilDue <= 7) score += 10;  // Due this week
}
```

**Purpose:** Adds urgency based on time pressure. A task's importance grows as its deadline approaches and peaks when it is overdue.

**Output range:** 0 (no due date or far future) to +30 (overdue)

The step structure is a deliberate business decision — it says "overdue is worse than due today, which is worse than due soon" rather than a smooth curve.

---

#### Section 3: Completion Status Penalty

```java
if (task.getStatus() == TaskStatus.DONE) {
    score -= 50;
} else if (task.getStatus() == TaskStatus.REVIEW) {
    score -= 15;
}
```

**Purpose:** Pushes finished and nearly-finished tasks to the bottom of the list so active work surfaces at the top.

**Why -50 for DONE:** The maximum possible score before penalties is 40 + 30 + 8 + 5 = 83. A -50 penalty means even a maxed-out DONE task scores at most 33, which is lower than a plain URGENT task with no other bonuses (40). DONE tasks will always rank below active URGENT tasks.

**Why -15 for REVIEW:** Large enough to push REVIEW tasks below active tasks of equal priority, but small enough that a REVIEW task with a close deadline still ranks reasonably.

---

#### Section 4: Special Tag Boost

```java
if (task.getTags().stream().anyMatch(tag ->
        List.of("blocker", "critical", "urgent").contains(tag))) {
    score += 8;
}
```

**Purpose:** Allows users to signal extra urgency through tagging, independent of the formal priority field.

**Why only +8:** Small enough that it cannot change a task's rank on its own, but large enough to break ties between tasks with identical priority and dates. It is a tiebreaker, not a primary factor.

---

#### Section 5: Recent Activity Boost

```java
long daysSinceUpdate = ChronoUnit.DAYS.between(task.getUpdatedAt(), LocalDateTime.now());
if (daysSinceUpdate < 1) {
    score += 5;
}
```

**Purpose:** Surfaces tasks that someone recently touched, on the assumption that recently active tasks are currently being worked on and deserve visibility.

**Why +5:** The smallest bonus in the algorithm — purely a tiebreaker for tasks that are otherwise identical in priority, due date, and tags.

---

### 2. Concrete Example Walkthrough

**TASK A: "Fix login bug"**
- priority = HIGH (3), dueDate = yesterday, status = IN_PROGRESS, tags = ["backend", "blocker"], updatedAt = 2 days ago

**TASK B: "Write release notes"**
- priority = URGENT (4), dueDate = in 5 days, status = IN_PROGRESS, tags = ["docs"], updatedAt = 30 minutes ago

**Scoring Task A:**

| Section | Calculation | Score |
|---|---|---|
| Base priority | HIGH = 3 × 10 | 30 |
| Due date | -1 day (overdue) → +30 | 60 |
| Status | IN_PROGRESS, no penalty | 60 |
| Tag boost | "blocker" matches → +8 | 68 |
| Recency | 2 days ago, not < 1 | **68** |

**Scoring Task B:**

| Section | Calculation | Score |
|---|---|---|
| Base priority | URGENT = 4 × 10 | 40 |
| Due date | 5 days → +10 | 50 |
| Status | IN_PROGRESS, no penalty | 50 |
| Tag boost | "docs" doesn't match | 50 |
| Recency | 30 min ago → +5 | **55** |

**Result:** Task A ranks higher (68 vs 55) despite being lower priority, because being overdue with a blocker tag outweighs raw urgency with no time pressure.

---

### 3. Core Technique and Pattern

The pattern used here is a **Weighted Multi-Factor Scoring Algorithm**. The core idea:
- You cannot rank items on a single dimension alone
- You identify multiple independent factors that contribute to importance
- You assign each factor a weight
- You sum all weighted contributions into a single comparable number
- You sort by that number

Each factor answers a different question:

| Factor | Question |
|---|---|
| priority | How important did the user say this is? |
| due date | How much time is left? |
| status | Is this already handled? |
| tags | Did the user flag this as critical? |
| recency | Is someone actively working on this? |

---

### 4. Non-Obvious Details Worth Noting

**The `*10` multiplier is a design constraint, not an accident.** The hierarchy of influence in the final score:
1. Completion status penalty (-50 DONE, -15 REVIEW) — biggest swing
2. Base priority (10 to 40) — dominant for active tasks
3. Overdue bonus (+30) — can elevate a lower priority task above a higher one
4. Due today bonus (+20)
5. Due soon bonuses (+15, +10)
6. Tag boost (+8) — tiebreaker
7. Recency boost (+5) — smallest tiebreaker

**`ChronoUnit.DAYS.between()` truncates, it does not round.** A task due in 23 hours returns `daysUntilDue = 0`. A task due in 25 hours returns `daysUntilDue = 1`. The boundary between "due today" and "overdue" is midnight, not a rolling 24-hour window.

**`anyMatch()` stops at the first match.** The boost is binary — having two matching tags gives the same +8 as having one.

**The scoring algorithm is stateless and pure.** `calculateTaskScore()` takes a Task and returns an int with no side effects. The one impurity is `LocalDateTime.now()`, which makes the score of a given task change over time without any code change.

**`sortTasksByImportance()` and `getTopPriorityTasks()` are thin wrappers.** All the intelligence lives in `calculateTaskScore()`. This is the Single Responsibility Principle in action.

---

## Exercise — Knowing Where To Start

### Part 1 — Initial Understanding

**Overall Summary:** This is a repository intended to be replicated across 3 programming languages (JavaScript, Java, and Python). The Java version is a CLI task manager application.

**Source Folder:** The `main/` folder contains the actual source code; `test/` contains unit tests.

**Test Folder:** Contains `app/` (with `TaskManagerTest.java`) and `util/` (with 3 test files for utility/service classes).

**Main Folder — 5 folders:**
- `app/` — the application's entry point / main class
- `cli/` — code responsible for CLI display and interactivity
- `model/` — representation of a `Task`, along with `TaskPriority.java` and `TaskStatus.java`
- `storage/` — data structures for storing Tasks; appears to use file storage
- `util/` — utilities and services (task merger, priority manager, text parser)

---

**Post AI Analysis — Folder-by-Folder Breakdown:**

**`cli/` — True Application Entry Point**
`TaskManagerCli.java` contains the `main()` method. It uses Apache Commons CLI to parse command-line arguments and dispatches to handlers for 10 commands: `create`, `list`, `status`, `priority`, `due`, `tag`, `untag`, `show`, `delete`, and `stats`. It also owns all display formatting.

**`app/` — Business Logic / Service Layer**
`TaskManager.java` is the orchestration layer between CLI and storage. It handles date parsing, priority/status resolution from raw values, and statistics aggregation.

**`model/` — Domain Model**
Three files define the data. `Task.java` is a rich object with 9 fields and real business behaviour: `markAsDone()`, `isOverdue()`, `update()`. `TaskPriority` is a numeric enum (LOW=1 through URGENT=4). `TaskStatus` is a string enum (todo, in_progress, review, done).

**`storage/` — Persistence Layer**
`TaskStorage.java` keeps tasks in a `HashMap<String, Task>` in memory and flushes to `tasks.json` on every write. It uses Google Gson with custom `LocalDateTimeSerializer` and `LocalDateTimeDeserializer` inner classes.

**`util/` — The Three Services:**
- **TaskMergeService** — Reconciles two task lists ("local" and "remote") with conflict resolution rules: newest `updatedAt` wins; DONE status always wins regardless of timestamp; tags are merged as a union.
- **TaskPriorityManager** — A scoring engine calculating a composite "importance score" for a task.
- **TaskTextParser** — A natural language parser using shorthand syntax: `@tag`, `!3` or `!high` for priority, `#tomorrow/#friday/#next_week/#2026-03-15` for due dates.

**Technology Stack:**

| Technology | Where Used | Purpose |
|---|---|---|
| Java (stdlib) | Everywhere | Core language |
| Gradle (Kotlin DSL) | build.gradle.kts | Build tool |
| Apache Commons CLI | TaskManagerCli | CLI argument parsing |
| Google Gson 2.11.0 | TaskStorage | JSON serialization |
| JUnit Jupiter 5.10.0 | All test files | Unit testing |
| Mockito 5.8.0 | TaskManagerTest | Mocking |
| AssertJ 3.24.2 | Test files | Fluent assertions |
| java.time | Task, TaskManager, etc. | Date/time handling |
| java.util.regex | TaskTextParser | Pattern matching |
| java.util.UUID | Task | Unique task IDs |

**Entry Point:** `main()` in `TaskManagerCli.java`. Run with:
```
./gradlew run --args="create 'Fix bug' 'Details here' 3 2026-03-15 bugs"
./gradlew test
```

---

### Part 2 — Initial Search and Hypothesis

Searched the codebase for "export" — no results. Searched for "file" — ~20+ results pointing to `FileWriter` and `FileReader` in `TaskStorage.java`.

**Where to implement a CSV export feature:**
- `storage/TaskStorage.java` — most relevant; already owns file I/O. A CSV export method fits naturally alongside `save()` and `load()`.
- `model/Task.java` — needed to know what fields to export (id, title, description, priority, status, dates, tags).
- `app/TaskManager.java` — add the public-facing `exportToCSV(String filePath)` method the CLI can call.
- `cli/TaskManagerCli.java` — add an `export` case to the switch in `executeCommand()`, consistent with how `handleStatsCommand()` works.
- `util/` — not needed for basic export, but `TaskPriorityManager.sortTasksByImportance()` is available if sorted output is needed.

---

### Part 3 — Domain Model Understanding

`Task` is the atomic unit of work. It carries not just what needs doing (title, description) but the full lifecycle history: when created, when last touched, when completed, and whether it's overdue.

`TaskStatus` represents the workflow state (TODO → IN_PROGRESS → REVIEW → DONE). The code doesn't strictly enforce forward-only movement — a business decision.

`TaskPriority` represents urgency on a 1–4 scale (LOW → MEDIUM → HIGH → URGENT), influencing how the system surfaces tasks via `TaskPriorityManager`.

`Tags` are a user-defined classification system — a flexible layer on top of structured fields. The values "blocker", "critical", and "urgent" carry special mechanical weight in the scoring algorithm.

```
+------------------+
|      TASK        |
|------------------|
| id (UUID)        |
| title            |        uses        +-----------------+
| description      |  ----------------> |  TaskPriority   |
| dueDate          |                    |-----------------|
| createdAt        |                    | LOW  (1)        |
| updatedAt        |        uses        | MEDIUM (2)      |
| completedAt      |  ----------------> | HIGH (3)        |
|                  |                    | URGENT (4)      |
| tags [ ]  -------+---> (free text,    +-----------------+
|                  |      many values)
+------------------+        uses        +-----------------+
                       ----------------> |   TaskStatus    |
                                        |-----------------|
                                        | TODO            |
                                        | IN_PROGRESS     |
                                        | REVIEW          |
                                        | DONE *          |
                                        +-----------------+
                                        * sets completedAt
```

---

### Part 4 — Implementing the ABANDONED Status

**Files to Modify:**
- `model/TaskStatus.java` — add `ABANDONED("abandoned")` alongside existing statuses
- `model/Task.java` — add `shouldBeAbandoned()` method encapsulating the rule logic
- `app/TaskManager.java` — add `processAbandonedTasks()` method
- `cli/TaskManagerCli.java` — add a new command or startup trigger
- Test files — new test cases in `TaskManagerTest.java`

**Outline of Changes:**

Step 1 — Add the new status in `TaskStatus.java`. Ripple effects touch: `formatTask()` in the CLI (needs a new symbol), and `getStatistics()` in TaskManager (initialises counts for every status value).

---

## CodeBase Exploration Challenge

*(See Part 1 and Part 2 of the Exercise — Knowing Where To Start section above, which covers the same codebase exploration in detail.)*

---

## Code Documentation

### Task Creation and Status Updates — Complete Analysis

Task creation and status updates are the two most fundamental operations in the system.

**Task creation:** Takes raw user input and produces a fully-formed Task object with a unique ID, timestamps, and a default status, then persists it to disk.

**Status updates:** Move a task through its lifecycle. The DONE transition is special — it's the only one that triggers a side effect, recording the exact moment the task was completed.

---

### Execution Flow

#### Task Creation: `create "Fix login bug" "Affects all users" 3 2026-03-20 backend`

```
User types command
        |
        v
TaskManagerCli.main()
  - Apache Commons CLI parses args
  - args[0] = "create" → handleCreateCommand()
        |
        v
TaskManagerCli.handleCreateCommand()
  - Extracts positional args (title, description, priority, dueDate, tags)
  - Calls taskManager.createTask(...)
        |
        v
TaskManager.createTask()
  - int 3 → TaskPriority.HIGH via TaskPriority.fromValue(3)
  - "2026-03-20" → LocalDateTime via DateTimeFormatter.ISO_DATE
  - Constructs new Task(title, description, TaskPriority.HIGH, dueDate, tags)
        |
        v
Task constructor
  - Generates UUID → this.id
  - Sets this.status = TaskStatus.TODO
  - Sets this.createdAt = LocalDateTime.now()
  - Defensive copy of tags
        |
        v
TaskStorage.addTask(task)
  - tasks.put(task.getId(), task)
  - Calls save()
        |
        v
TaskStorage.save()
  - Gson serialises HashMap to JSON
  - FileWriter writes to tasks.json
        |
        v
TaskManagerCli
  - Prints "Created task with ID: <first 8 chars of UUID>"
```

#### Status Update: `status <taskId> done`

```
TaskManagerCli → handleStatusCommand()
  - taskId = args[0], newStatus = "done"
  - Calls taskManager.updateTaskStatus(taskId, "done")
        |
        v
TaskManager.updateTaskStatus()
  - "done" → TaskStatus.DONE

  ---- BRANCH POINT ----

  If DONE:
    - Fetches task from storage
    - Calls task.markAsDone()
    - Calls storage.save()

  If not DONE:
    - Creates dummy Task("tempTitle") as patch carrier
    - Sets only the status field
    - Calls storage.updateTask(taskId, patchTask)
        |
        v
    TaskStorage.updateTask()
      - Fetches existing task from HashMap
      - Calls existingTask.update(patchTask)
          → only overwrites non-null fields
          → sets updatedAt = LocalDateTime.now()
      - Calls save()
```

---

### How These Files Interact

The four files form a strict one-way dependency chain:

| Layer | Knows About |
|---|---|
| TaskManagerCli | TaskManager only |
| TaskManager | TaskStorage and model classes |
| TaskStorage | Task, TaskPriority, TaskStatus |
| Task / TaskPriority / TaskStatus | Nothing else |

---

### External Dependencies

**Apache Commons CLI** — used exclusively in `TaskManagerCli` for flag parsing.

**Google Gson** — used exclusively in `TaskStorage`. Gson doesn't natively support `java.time.LocalDateTime`, so two custom inner classes (`LocalDateTimeSerializer` / `LocalDateTimeDeserializer`) bridge the gap.

**tasks.json** — the only persistence mechanism. No database, no network. Every write operation rewrites the entire file from scratch.

**java.util.UUID** — used in Task to generate unique IDs. Part of the Java standard library.

---

### Complex Code Blocks Explained

**The partial update pattern in `Task.update()`:**
```java
public void update(Task updates) {
    if (updates.getTitle() != null) {
        this.title = updates.getTitle();
    }
    // ... same for other fields
    this.updatedAt = LocalDateTime.now();
}
```
Solves how to update only one field without caring about the others. Pass in a "patch" Task where only the fields you want changed are set. The downside is the caller must construct a dummy `Task("tempTitle")` first — the string is not meaningful, just satisfying the constructor signature.

**The DONE branch split in `TaskManager.updateTaskStatus()`:**
DONE is handled separately because `markAsDone()` needs to set `completedAt` atomically alongside the status change. The generic `update()` patch path would never set `completedAt` — it only applies non-null fields, and the patch object has none.

**Gson's custom `LocalDateTime` adapters:**
The custom serializer tells Gson "when you see a LocalDateTime, write it as an ISO string." The deserializer does the reverse. This is why dates in `tasks.json` look clean and human-readable.

---

### Data Flow Analysis

#### Write Flow (create / update / delete)

| Layer | Input Type | Output Type | Transformation |
|---|---|---|---|
| CLI (parse) | String[] args | Named Java primitives | Raw strings → typed variables |
| CLI (format) | Task object | String | Domain object → readable text |
| TaskManager | Raw primitives | Task / results | Validation, type conversion |
| TaskPriority enum | int (1-4) | TaskPriority constant | Numeric → domain concept |
| TaskStatus enum | String | TaskStatus constant | String token → domain concept |
| Task constructor | Validated values | Task object | Loose data → coherent entity |
| TaskStorage.save | HashMap<String, Task> | JSON on disk | Live objects → serialised |
| TaskStorage.load | JSON from disk | HashMap<String, Task> | Serialised → live objects |
| LocalDateTime Serializer | LocalDateTime | ISO string | Java time → portable text |
| isOverdue() | dueDate + now() | boolean | Two timestamps → business state |

---

### State Management

**Layer 1 — In-Memory State (runtime):** `HashMap<String, Task>` in `TaskStorage`. Loaded once at startup, written back on every mutation. In-memory and on-disk state are always in sync.

**Layer 2 — On-Disk State (persistent):** `tasks.json`. Source of truth between sessions. Entire file is rewritten on every change — simple and safe but doesn't scale for large datasets.

**Layer 3 — Object State (per-Task):** Each Task manages its own internal consistency. Key transitions:
- Created → status=TODO, createdAt set
- Any update → updatedAt refreshed via `Task.update()`
- Marked DONE → status=DONE, completedAt set via `markAsDone()`
- Overdue check → derived at runtime, never stored

---

### Potential Points of Failure

**HIGH likelihood:**

- `TaskManager.createTask()` — date parsing: user passes "20/03/2026" instead of "2026-03-20" → `DateTimeParseException` caught, returns null
- `TaskPriority.fromValue()` / `TaskStatus.fromValue()` — invalid values throw `IllegalArgumentException` which is **NOT caught anywhere**, crashing the program with a stack trace

**MEDIUM likelihood:**

- `TaskStorage.save()` — file write failure: `IOException` caught and printed to stderr, but execution continues. In-memory state and disk are now out of sync.
- `TaskStorage.load()` — corrupted JSON: `HashMap` stays empty. A subsequent write will overwrite the corrupted file with an empty array, silently losing all task data.

**LOWER likelihood:**

- `Task.update()` — null title: the `Task("tempTitle")` pattern means title can never be updated via the generic patch path
- `TaskMergeService` — timestamp tie: same `updatedAt` silently prefers local over remote

---

### Design Patterns and Principles in Use

**Layered Architecture (N-Tier):** CLI → Service → Storage → Model, with strict one-way dependencies.

**Single Responsibility Principle:** Each class has one reason to change.

**Encapsulation of Domain Logic:** `isOverdue()` lives on Task, not in TaskManager. `markAsDone()` lives on Task, not in TaskStorage.

**Derived State over Stored State:** `isOverdue()` is calculated at runtime rather than stored. The correct value is always computed fresh from source data.

**Defensive Copying:** `Task.getTags()` returns `new ArrayList<>(tags)`. The constructor also copies the incoming tags list.

**Patch Object Pattern (partial update):** `Task.update()` accepts a Task carrier, applying only non-null fields.

**Eager Persistence:** Every write calls `save()` immediately. No buffering, no batching, no explicit commit step.

---

### `createTask()` — Complete Documentation

#### Original Source Code

```java
public String createTask(String title, String description, int priorityValue,
                         String dueDateStr, List<String> tags) {
    TaskPriority priority = TaskPriority.fromValue(priorityValue);
    LocalDateTime dueDate = null;

    if (dueDateStr != null && !dueDateStr.isEmpty()) {
        try {
            LocalDate localDate = LocalDate.parse(dueDateStr, DateTimeFormatter.ISO_DATE);
            dueDate = LocalDateTime.of(localDate, LocalTime.MAX);
        } catch (DateTimeParseException e) {
            System.err.println("Invalid date format. Use YYYY-MM-DD");
            return null;
        }
    }

    Task task = new Task(title, description, priority, dueDate, tags);
    return storage.addTask(task);
}
```

#### Identified Issues and Improvements

| Priority | Location | Issue |
|---|---|---|
| HIGH | top of method | Add null/empty guard for title and description |
| HIGH | fromValue() call | Catch IllegalArgumentException, return null for consistency |
| HIGH | storage.addTask() | Surface persistence failures to caller |
| MEDIUM | date parsing block | Extract to private `parseDueDate()` helper (duplicated in `updateTaskDueDate()`) |
| MEDIUM | date parsing block | Warn or reject past due dates (product decision required) |
| LOW | Task constructor | Deduplicate tags list before construction |

**Issue 1 — Inconsistent error handling:** An invalid date returns null (caught, graceful). An invalid priority throws `IllegalArgumentException` (uncaught, crashes). These are both user input errors at the same layer but handled completely differently.

**Issue 2 — title and description not null-guarded:** Null values don't fail here; they fail later during formatting or serialisation with a misleading `NullPointerException`.

**Issue 3 — Storage write failure returns a valid-looking ID:** If `TaskStorage.save()` silently fails, the method still returns a non-null UUID. The task exists in memory but is lost on restart.

**Issue 4 — Past due dates silently accepted:** A task created with a past due date is immediately overdue with no feedback to the user.

**Issue 5 — Duplicate tags not deduplicated at creation:** `Task.addTag()` deduplicates on subsequent additions, but tags passed at creation are stored as-is.

**Issue 6 — Date parsing logic duplicated in `updateTaskDueDate()`:** A change to one must be manually mirrored in the other.

---

## API Documentation

### Product API — Complete Documentation Package

---

### Part 1: Original API Endpoint Code

```javascript
/**
 * Product API endpoints
 */
const productRouter = express.Router();

// Get all products with filtering and pagination
productRouter.get('/', async (req, res) => {
  try {
    const {
      category, minPrice, maxPrice,
      sort = 'createdAt', order = 'desc',
      page = 1, limit = 20, inStock
    } = req.query;

    const filter = {};
    if (category) filter.category = category;
    if (minPrice !== undefined || maxPrice !== undefined) {
      filter.price = {};
      if (minPrice !== undefined) filter.price.$gte = parseFloat(minPrice);
      if (maxPrice !== undefined) filter.price.$lte = parseFloat(maxPrice);
    }
    if (inStock === 'true') filter.stockQuantity = { $gt: 0 };

    const skip = (parseInt(page) - 1) * parseInt(limit);
    const sortOptions = {};
    sortOptions[sort] = order === 'asc' ? 1 : -1;

    const products = await ProductModel.find(filter)
      .sort(sortOptions).skip(skip).limit(parseInt(limit));
    const totalProducts = await ProductModel.countDocuments(filter);

    return res.status(200).json({
      products,
      pagination: {
        total: totalProducts,
        page: parseInt(page),
        limit: parseInt(limit),
        pages: Math.ceil(totalProducts / parseInt(limit))
      }
    });
  } catch (error) {
    return res.status(500).json({ error: 'Server error', message: 'Failed to fetch products' });
  }
});

// Get product by ID
productRouter.get('/:productId', async (req, res) => {
  try {
    const { productId } = req.params;
    const product = await ProductModel.findById(productId);
    if (!product) return res.status(404).json({ error: 'Not found', message: 'Product not found' });
    return res.status(200).json(product);
  } catch (error) {
    if (error.name === 'CastError') {
      return res.status(400).json({ error: 'Invalid ID', message: 'Invalid product ID format' });
    }
    return res.status(500).json({ error: 'Server error', message: 'Failed to fetch product' });
  }
});

module.exports = productRouter;
```

---

### Part 2: Comprehensive Endpoint Documentation

**Base Path:** `/products` | **Framework:** Express.js | **Database:** MongoDB (Mongoose)

#### Endpoint 1: GET /products

**Purpose:** Retrieves a paginated, filterable, and sortable list of products.

**Query Parameters:**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| category | string | No | (none) | Filter by product category name |
| minPrice | number | No | (none) | Price >= this value |
| maxPrice | number | No | (none) | Price <= this value |
| sort | string | No | createdAt | Field to sort results by |
| order | string | No | desc | `asc` or `desc` |
| page | integer | No | 1 | Page number (1-indexed) |
| limit | integer | No | 20 | Number of results per page |
| inStock | boolean | No | (none) | `true` = only products with stockQuantity > 0 |

**Response Format — 200 OK:**
```json
{
  "products": [
    {
      "_id": "string",
      "name": "string",
      "category": "string",
      "price": 59.99,
      "stockQuantity": 142,
      "createdAt": "ISO 8601 datetime"
    }
  ],
  "pagination": {
    "total": 38,
    "page": 1,
    "limit": 20,
    "pages": 2
  }
}
```

**Error Responses:**

| Status | Error | Message | Cause |
|---|---|---|---|
| 500 | "Server error" | "Failed to fetch products" | Unexpected server-side error |

**Special Considerations:**
- The `sort` parameter accepts any valid field name. An invalid field name produces undefined sort behavior.
- `minPrice` and `maxPrice` are cast using `parseFloat`. Non-numeric strings will produce NaN.
- The `inStock` filter is only activated when the string value is exactly `"true"`.
- No hard cap is enforced on the `limit` parameter. Consider adding a maximum (e.g. 100).

---

#### Endpoint 2: GET /products/:productId

**Purpose:** Retrieves a single product by its unique MongoDB ObjectId.

**Path Parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| productId | string | Yes | 24-character hexadecimal MongoDB ObjectId |

**Error Responses:**

| Status | Error | Message | Cause |
|---|---|---|---|
| 400 | "Invalid ID" | "Invalid product ID format" | Not a valid MongoDB ObjectId |
| 404 | "Not found" | "Product not found" | No product with the given ID |
| 500 | "Server error" | "Failed to fetch product" | Unexpected server error |

**Special Considerations:**
- MongoDB ObjectIds are 24-character hexadecimal strings. Any other format returns 400.
- Products are not soft-deleted; a missing product returns 404 with no additional context.

---

### Part 3: OpenAPI 3.0 Document

```yaml
openapi: 3.0.3
info:
  title: Product API
  description: >
    API for retrieving product listings and individual product details.
    Supports filtering by category, price range, and stock status, as well
    as pagination and sorting for list endpoints.
  version: 1.0.0

servers:
  - url: https://api.example.com/v1
    description: Production server
  - url: http://localhost:3000
    description: Local development server

paths:

  /products:
    get:
      summary: List products
      operationId: listProducts
      parameters:
        - name: category
          in: query
          required: false
          schema: { type: string }
        - name: minPrice
          in: query
          required: false
          schema: { type: number, format: float, minimum: 0 }
        - name: maxPrice
          in: query
          required: false
          schema: { type: number, format: float, minimum: 0 }
        - name: sort
          in: query
          required: false
          schema: { type: string, default: createdAt }
        - name: order
          in: query
          required: false
          schema: { type: string, enum: [asc, desc], default: desc }
        - name: page
          in: query
          required: false
          schema: { type: integer, minimum: 1, default: 1 }
        - name: limit
          in: query
          required: false
          schema: { type: integer, minimum: 1, default: 20 }
        - name: inStock
          in: query
          required: false
          schema: { type: string, enum: ["true", "false"] }
      responses:
        "200":
          description: A paginated list of products.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductListResponse"
        "500":
          description: Internal server error.

  /products/{productId}:
    get:
      summary: Get product by ID
      operationId: getProductById
      parameters:
        - name: productId
          in: path
          required: true
          schema:
            type: string
            pattern: "^[a-fA-F0-9]{24}$"
      responses:
        "200":
          description: The requested product.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Product"
        "400":
          description: Invalid product ID format.
        "404":
          description: Product not found.
        "500":
          description: Internal server error.

components:
  schemas:
    Product:
      type: object
      properties:
        _id: { type: string }
        name: { type: string }
        category: { type: string }
        price: { type: number, format: float }
        stockQuantity: { type: integer }
        createdAt: { type: string, format: date-time }
      required: [_id, name, price]

    PaginationMeta:
      type: object
      properties:
        total: { type: integer }
        page: { type: integer }
        limit: { type: integer }
        pages: { type: integer }
      required: [total, page, limit, pages]

    ProductListResponse:
      type: object
      properties:
        products:
          type: array
          items:
            $ref: "#/components/schemas/Product"
        pagination:
          $ref: "#/components/schemas/PaginationMeta"
      required: [products, pagination]

    ErrorResponse:
      type: object
      properties:
        error: { type: string }
        message: { type: string }
      required: [error, message]
```

---

### Part 4: Developer Usage Guide

**Getting Started with the Product API — A Guide for JavaScript / Node.js Developers**

#### 1. Authentication

Authentication is handled via a JWT passed in the `Authorization` header:

```
Authorization: Bearer <your_jwt_token>
```

```javascript
const token = 'your_jwt_token_here';

const response = await fetch('https://api.example.com/v1/products', {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
});
```

#### 2. Fetching a List of Products

```javascript
const params = new URLSearchParams({
  category: 'electronics',
  minPrice: 50,
  maxPrice: 300,
  inStock: 'true',
  sort: 'price',
  order: 'asc',
  page: 1,
  limit: 10
});

const response = await fetch(
  `https://api.example.com/v1/products?${params}`,
  { headers: { 'Authorization': `Bearer ${token}` } }
);

const data = await response.json();
console.log(data.products);    // Array of product objects
console.log(data.pagination);  // { total, page, limit, pages }
```

**Paginating through all results:**

```javascript
async function getAllProducts(category) {
  let currentPage = 1;
  let allProducts = [];
  let totalPages = 1;

  while (currentPage <= totalPages) {
    const params = new URLSearchParams({ category, page: currentPage, limit: 20 });
    const res = await fetch(`https://api.example.com/v1/products?${params}`, {
      headers: { 'Authorization': `Bearer ${token}` }
    });
    const data = await res.json();

    allProducts = allProducts.concat(data.products);
    totalPages = data.pagination.pages;
    currentPage++;
  }

  return allProducts;
}
```

#### 3. Fetching a Single Product

```javascript
const productId = '64b1f2c3e4b0a1d2e3f40001';

const response = await fetch(
  `https://api.example.com/v1/products/${productId}`,
  { headers: { 'Authorization': `Bearer ${token}` } }
);

if (response.ok) {
  const product = await response.json();
  console.log(product.name, product.price);
}
```

#### 4. Handling Errors

```javascript
async function fetchProduct(productId) {
  if (!productId.match(/^[a-fA-F0-9]{24}$/)) {
    throw new Error('Invalid product ID format.');
  }

  const response = await fetch(
    `https://api.example.com/v1/products/${productId}`,
    { headers: { 'Authorization': `Bearer ${token}` } }
  );

  if (response.status === 404) throw new Error('Product not found.');
  if (response.status === 400) throw new Error('Invalid product ID.');
  if (!response.ok) throw new Error(`Unexpected error: ${response.status}`);

  return await response.json();
}

try {
  const product = await fetchProduct('64b1f2c3e4b0a1d2e3f40001');
  console.log(product);
} catch (err) {
  console.error('Failed to load product:', err.message);
}
```

#### 5. Tips and Gotchas

- `inStock` must be the **string** `"true"` (not a boolean) — query string values are always strings
- The `sort` parameter accepts any field name — an invalid field won't error but will sort unpredictably
- No server-enforced maximum on `limit`. Keep it at 100 or below for best performance
- `minPrice` and `maxPrice` expect numeric values — a string like `"cheap"` silently produces bad results
- ObjectIds are case-insensitive hex, but pass them in the exact format returned by the API

#### 6. Quick Reference

```
List products:    GET /products?[query params]
Get one product:  GET /products/:productId

Status codes: 200 Success | 400 Bad Request | 404 Not Found | 500 Server Error
```

---

## README and User Guide Documentation

### EventHub — Complete Documentation Package

---

### Part 1: Project Information

**Project:** EventHub — A web application for creating and managing events, with attendee registration and ticket sales.

**Key Features:** Event creation and management, attendee registration and ticket sales, email notifications and reminders, event check-in system, analytics dashboard.

**Technologies:** Node.js, Express, MongoDB, React, Redux, Stripe API

**Requirements:** Node.js 14+, MongoDB, npm or yarn

---

### Part 2: README

# EventHub

> A full-stack web application for creating and managing events, with built-in attendee registration, ticket sales, email notifications, and real-time check-in tools.

#### Features

- **Event Creation & Management** — Create, edit, publish, and delete events with rich detail pages.
- **Attendee Registration & Ticket Sales** — Sell tickets with multiple tiers, manage capacity, and process payments via Stripe.
- **Email Notifications & Reminders** — Automated confirmation emails and configurable reminder emails.
- **Event Check-In System** — Real-time attendee check-in via QR code scanning or manual lookup.
- **Analytics Dashboard** — Track ticket sales, revenue, attendee demographics, and check-in rates.

#### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Redux |
| Backend | Node.js, Express |
| Database | MongoDB |
| Payments | Stripe API |
| Tooling | npm / yarn |

#### Prerequisites

- Node.js v14 or higher
- MongoDB v4.4 or higher (local or Atlas)
- npm v6+ or yarn v1.22+
- A Stripe account with API keys

#### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-org/eventhub.git
cd eventhub

# 2. Install server dependencies
cd server && npm install

# 3. Install client dependencies
cd ../client && npm install

# 4. Configure environment variables
cp server/.env.example server/.env

# 5. Start MongoDB (if running locally)
mongod --dbpath /your/data/path

# 6a. Start the backend server
cd server && npm run dev

# 6b. Start the React frontend (new terminal)
cd client && npm start
```

App available at `http://localhost:3000`. API runs on `http://localhost:5000`.

#### Configuration

Create `server/.env` with the following variables:

```
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/eventhub
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRES_IN=7d
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_stripe_webhook_secret
EMAIL_SERVICE=sendgrid
EMAIL_API_KEY=your_email_api_key
EMAIL_FROM=no-reply@yourdomain.com
CLIENT_URL=http://localhost:3000
```

#### Project Structure

```
eventhub/
├── client/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── redux/
│       └── utils/
└── server/
    ├── controllers/
    ├── middleware/
    ├── models/
    └── routes/
```

#### Troubleshooting

**MongoDB connection fails** — Ensure `mongod` is running and `MONGO_URI` is correct. For Atlas, whitelist your IP in Network Access settings.

**Stripe payments not processing** — Confirm `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` are set. For local testing: `stripe listen --forward-to localhost:5000/api/webhooks/stripe`

**Emails not sending** — Verify `EMAIL_API_KEY` and `EMAIL_FROM`. Check your email provider's dashboard for errors.

**Frontend shows "Network Error"** — Ensure backend is running and the proxy in `client/package.json` points to the correct API URL.

**JWT errors / users logged out unexpectedly** — Confirm `JWT_SECRET` is set and hasn't changed between restarts. Check `JWT_EXPIRES_IN`.

---

### Part 3: Step-by-Step Guide — Creating and Publishing Your First Event

**Prerequisites:** An EventHub organizer account, a Stripe account connected (for paid events), and basic event details ready.

**Step 1 — Log In and Open the Dashboard**
Log in and land on your Organizer Dashboard. If you see a blank dashboard, check Settings > Account Type and switch to "Organizer."

**Step 2 — Click "Create Event"**
From the Dashboard, click "Create Event" (top right).

**Step 3 — Fill In Basic Event Details**
Complete: Event Title, Description (Markdown supported), Category, and Event Image (recommended: 1200 × 628 pixels). A short or missing description reduces discoverability.

**Step 4 — Set Date, Time, and Venue**
Use the calendar picker for the date, set Start/End Time, and enter the Venue Name and Address. Check "Virtual Event" and add a meeting link if online. Ensure your timezone is set correctly in Settings > Profile.

**Step 5 — Add Ticket Tiers**
Click "Add Ticket Tier" and fill in: Tier Name, Price (0.00 for free), Quantity Available, and optional Sale Start/End dates. Always set a Quantity if your venue has a physical capacity limit.

**Step 6 — Configure Email Notifications**
The registration confirmation email is enabled by default. Click "Add Reminder" to schedule reminder emails with custom subject lines and bodies. Save your notification settings before moving on.

**Step 7 — Review and Save as Draft**
Click "Save as Draft." Preview with "Preview Event" and review all details carefully.

**Step 8 — Publish Your Event**
Click "Publish Event" → "Confirm Publish." Your event is now live. Note: **ticket prices cannot be changed after the first ticket has been sold**.

**Step 9 — Share Your Event**
Copy the public link or use built-in social sharing buttons. You can also embed the registration widget on your website via "Share > Embed."

**Troubleshooting:**
- **"Publish" button is greyed out** — Check for red-highlighted required fields (missing image, no ticket tier, or Stripe not connected)
- **Event image won't upload** — Must be under 5MB and JPG, PNG, or WebP
- **Ticket sales failing** — Verify Stripe connection under Settings > Payments
- **Confirmation emails landing in spam** — Ask your EventHub administrator to review the email sender domain configuration
- **Event not showing up in search** — Wait up to 5 minutes; verify visibility is set to "Public" not "Unlisted"

---

### Part 4: Frequently Asked Questions

#### Getting Started

**What is EventHub and who is it for?**
EventHub is a web application for creating, promoting, and managing events of any size — for organizers who need ticket sales, registration, communications, and check-in in one platform.

**How do I create an account?**
Visit the EventHub homepage, click "Sign Up," enter your details, and activate via the confirmation email. Register as either an attendee or an organizer.

**Is EventHub free to use?**
Creating an account is free. Paid events incur a small per-ticket service fee. Free events have no platform fees.

**Do I need a Stripe account?**
Only to sell paid tickets. Free events do not require Stripe.

**Can attendees use EventHub without an account?**
Yes, if the organizer has enabled guest checkout. An account provides ticket history and easier check-in.

---

#### Creating and Managing Events

**Can I save an event as a draft?**
Yes — click "Save as Draft" at any time. The event remains private until explicitly published.

**Can I edit an event after publishing?**
Yes, most fields can be edited. Ticket prices cannot be changed once the first ticket has been sold.

**Can I create events with multiple ticket types?**
Yes — multiple tiers with individual prices, quantities, and sale windows.

**Can I make my event private?**
Set visibility to "Unlisted" under Event Settings. The event won't appear in search but anyone with the direct URL can register.

**Can I cancel an event?**
Yes — click "Cancel Event" under Settings. Registered attendees are notified by email and refunds are processed via Stripe.

**Can I duplicate a past event?**
Yes — click "Duplicate" on any event to create a new draft with the same settings.

---

#### Ticketing and Payments

**What payment methods can attendees use?**
All major credit/debit cards (Visa, Mastercard, Amex, Discover), plus Apple Pay and Google Pay in supported browsers.

**How long do payouts take?**
2–7 business days after a transaction, depending on your Stripe payout schedule.

**Can attendees get a refund?**
Depends on the refund policy set when creating the event. Organizers can also manually issue refunds from the Attendees panel at any time.

**Can I offer discount codes?**
Yes — click "Add Promo Code" under the Tickets section. Set fixed or percentage discounts with optional use limits.

**Do attendees receive a receipt?**
Yes — Stripe sends a payment receipt, and EventHub sends a separate registration confirmation with QR code.

---

#### Email Notifications

**What emails does EventHub send automatically?**
Registration confirmation with ticket/QR code, Stripe payment receipt, configured reminder emails, and cancellation notices.

**Can I customize the confirmation email?**
Yes — edit the subject and body under Event Settings > Notifications. Placeholders like `{{attendee_name}}` and `{{event_date}}` are supported.

**Why are emails landing in spam?**
The sending domain likely hasn't been verified. Ask your administrator to configure SPF, DKIM, and DMARC records.

---

#### The Check-In System

**How does check-in work?**
Open the Check-In view from your event dashboard. Scan QR codes with a device camera or search by name/email. Status updates in real time.

**Can multiple staff check in simultaneously?**
Yes — the check-in view is real-time and collaborative. Multiple people can check in attendees at the same time without conflicts.

**What if a QR code won't scan?**
Search the attendee manually by name or email and click "Check In." A backup printed attendee list is available as a PDF from the Attendees panel.

**Can I undo a check-in?**
Yes — find the attendee in the check-in view and click "Undo Check-In."

---

#### Analytics

**What analytics does EventHub provide?**
Ticket sales over time, revenue by tier, registration source, check-in rate, and no-show rate.

**Can I export attendee data?**
Yes — click "Export" in the Attendees panel to download a CSV with names, emails, ticket types, registration times, and check-in status.

**How current is the analytics data?**
Updated in near real time (within seconds of each transaction or check-in).
