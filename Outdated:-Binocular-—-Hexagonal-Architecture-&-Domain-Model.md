# Outdated


<head></head><h1 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Binocular — Hexagonal Architecture &amp; Domain Model</h1><blockquote style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>Architectural decisions, patterns, and rationale from the migration of Binocular from a layered REST architecture into hexagonal (ports &amp; adapters) with DDD aggregate design. Covers multi-project MSR data modelling, dual-backend persistence (PostgreSQL + ArangoDB), and the<span class="Apple-converted-space"> </span><code>Repository.kt</code><span class="Apple-converted-space"> </span>refactor plan.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Table of Contents</h2><ol style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><a href="#1-hexagonal-architecture-overview">Hexagonal Architecture Overview</a></li><li><a href="#2-aggregate-boundaries">Aggregate Boundaries</a></li><li><a href="#3-domain-model">Domain Model</a></li><li><a href="#4-identity--scoping">Identity &amp; Scoping</a></li><li><a href="#5-bidirectional-modelling">Bidirectional Modelling</a></li><li><a href="#6-boundary-assemblers">Boundary Assemblers</a></li><li><a href="#7-multi-project--multi-repository">Multi-Project &amp; Multi-Repository</a></li><li><a href="#8-developer-identity--alias-resolution">Developer Identity &amp; Alias Resolution</a></li><li><a href="#9-dual-backend-persistence">Dual-Backend Persistence</a></li><li><a href="#10-port-design">Port Design</a></li><li><a href="#11-key-rules-reference">Key Rules Reference</a></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">1. Hexagonal Architecture Overview</h2><pre style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>           ┌─────────────────────────────────┐
           │           Domain                │  Entities · Port interfaces
           └─────────────────────────────────┘
                           ▲
           ┌─────────────────────────────────┐
           │          Application            │  Use cases · Drive ports (in) · Driven ports (out)
           └─────────────────────────────────┘
                           ▲
           ┌─────────────────────────────────┐
           │        Infrastructure           │  JPA/ArangoDB adapters · Assemblers · Controllers
           └─────────────────────────────────┘
                           ▲
           ┌─────────────────────────────────┐
           │      Boundary Assembler         │  JpaEntity ↔ DomainModel  (lives in infra)
           └─────────────────────────────────┘
</code></pre><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Core rule:</strong><span class="Apple-converted-space"> </span>Dependencies point inward only. The domain has zero knowledge of infrastructure.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">2. Aggregate Boundaries</h2><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Binocular has exactly<span class="Apple-converted-space"> </span><strong>two aggregate roots</strong>.</p><pre style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>Project aggregate                    Repository aggregate
┌──────────────────────┐             ┌──────────────────────────────────┐
│  Project  (root)     │             │  Repository  (root)              │
│    └── Developer     │             │    ├── Branch                    │
│          └── Alias   │             │    └── Commit                    │
└──────────────────────┘             │          └── FileChange          │
                                     │                └── Hunk          │
                                     │                      └── DiffLine│
                                     └──────────────────────────────────┘
</code></pre><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Rules</h3>
Rule | Rationale
-- | --
Aggregates reference each other by ID only | Prevents circular object graphs and cross-boundary loading
Only aggregate roots get a BinocularInfrastructurePort | Owned entities have no independent lifecycle
Owned entities are navigated via scoped sub-ports | Avoids loading the full aggregate to access a child collection
Developer belongs to Project, not Repository | A developer contributes across branches and repos within a project
Repository has 0..1 Project (by ID); Project has 0..1 Repository | A project can exist before a repo is attached; a repo cannot exist without a project

# Binocular — Hexagonal Architecture & Domain Model

> Architectural decisions, patterns, and rationale from the migration of Binocular from a layered REST architecture into hexagonal (ports & adapters) with DDD aggregate design. Covers multi-project MSR data modelling, dual-backend persistence (PostgreSQL + ArangoDB), and the `Repository.kt` refactor plan.

---

## Table of Contents

1. [[Hexagonal Architecture Overview](https://github.com/INSO-World/Binocular/wiki/_new#1-hexagonal-architecture-overview)](#1-hexagonal-architecture-overview)
2. [[Aggregate Boundaries](https://github.com/INSO-World/Binocular/wiki/_new#2-aggregate-boundaries)](#2-aggregate-boundaries)
3. [[Domain Model](https://github.com/INSO-World/Binocular/wiki/_new#3-domain-model)](#3-domain-model)
4. [[Identity & Scoping](https://github.com/INSO-World/Binocular/wiki/_new#4-identity--scoping)](#4-identity--scoping)
5. [[Bidirectional Modelling](https://github.com/INSO-World/Binocular/wiki/_new#5-bidirectional-modelling)](#5-bidirectional-modelling)
6. [[Boundary Assemblers](https://github.com/INSO-World/Binocular/wiki/_new#6-boundary-assemblers)](#6-boundary-assemblers)
7. [[Multi-Project & Multi-Repository](https://github.com/INSO-World/Binocular/wiki/_new#7-multi-project--multi-repository)](#7-multi-project--multi-repository)
8. [[Developer Identity & Alias Resolution](https://github.com/INSO-World/Binocular/wiki/_new#8-developer-identity--alias-resolution)](#8-developer-identity--alias-resolution)
9. [[Dual-Backend Persistence](https://github.com/INSO-World/Binocular/wiki/_new#9-dual-backend-persistence)](#9-dual-backend-persistence)
10. [[Port Design](https://github.com/INSO-World/Binocular/wiki/_new#10-port-design)](#10-port-design)
11. [[Key Rules Reference](https://github.com/INSO-World/Binocular/wiki/_new#11-key-rules-reference)](#11-key-rules-reference)

---

## 1. Hexagonal Architecture Overview

```
           ┌─────────────────────────────────┐
           │           Domain                │  Entities · Port interfaces
           └─────────────────────────────────┘
                           ▲
           ┌─────────────────────────────────┐
           │          Application            │  Use cases · Drive ports (in) · Driven ports (out)
           └─────────────────────────────────┘
                           ▲
           ┌─────────────────────────────────┐
           │        Infrastructure           │  JPA/ArangoDB adapters · Assemblers · Controllers
           └─────────────────────────────────┘
                           ▲
           ┌─────────────────────────────────┐
           │      Boundary Assembler         │  JpaEntity ↔ DomainModel  (lives in infra)
           └─────────────────────────────────┘
```

**Core rule:** Dependencies point inward only. The domain has zero knowledge of infrastructure.

---

## 2. Aggregate Boundaries

Binocular has exactly **two aggregate roots**.

```
Project aggregate                    Repository aggregate
┌──────────────────────┐             ┌──────────────────────────────────┐
│  Project  (root)     │             │  Repository  (root)              │
│    └── Developer     │             │    ├── Branch                    │
│          └── Alias   │             │    └── Commit                    │
└──────────────────────┘             │          └── FileChange          │
                                     │                └── Hunk          │
                                     │                      └── DiffLine│
                                     └──────────────────────────────────┘
```

### Rules

| Rule | Rationale |
|---|---|
| Aggregates reference each other by **ID only** | Prevents circular object graphs and cross-boundary loading |
| Only aggregate roots get a `BinocularInfrastructurePort` | Owned entities have no independent lifecycle |
| Owned entities are navigated via **scoped sub-ports** | Avoids loading the full aggregate to access a child collection |
| `Developer` belongs to `Project`, not `Repository` | A developer contributes across branches and repos within a project |
| `Repository` has 0..1 `Project` (by ID); `Project` has 0..1 `Repository` | A project can exist before a repo is attached; a repo cannot exist without a project |

### What is NOT an aggregate root

`Branch`, `Commit`, `FileChange`, `Hunk`, `DiffLine`, `DeveloperAlias`, `Remote` — these are owned entities or value objects. They have no `BinocularInfrastructurePort`. They are navigated via scoped sub-ports keyed by their owner's ID.

---

## 3. Domain Model

### Base types

```kotlin
// All domain objects extend AbstractDomainObject<Iid, Key>
// iid  = stable technical identity (value class, generated at construction)
// uniqueKey = business/natural key (domain-unique within its scope)
abstract class AbstractDomainObject<Iid, Key>(val iid: Iid) {
    abstract val uniqueKey: Key
    override fun hashCode() = iid.hashCode()
    override fun equals(other: Any?): Boolean { /* iid + uniqueKey */ }
}
```

### Identity mapping

| Class | `Iid` type | `uniqueKey` type | Scope of uniqueness |
|---|---|---|---|
| `Project` | `Project.Id` (UUID) | `String` (name) | Global |
| `Repository` | `Repository.Id` (UUID) | `Repository.Key(url)` | Global |
| `Developer` | `Developer.Id` (UUID) | `Developer.Key(projectId, canonicalEmail)` | Per project |
| `Branch` | `Branch.Id` (UUID) | `Branch.Key(repositoryId, name)` | Per repository |
| `Commit` | `ScopedCommitId` | `ScopedCommitId` | Per repository |

### Project aggregate

```kotlin
class Project(iid: Id, val name: String, val status: ProjectStatus,
              val repositoryId: Repository.Id? = null)
    : AbstractDomainObject<Project.Id, String>(iid)

class Developer(iid: Id, val projectId: Project.Id,
                val canonicalName: String, val canonicalEmail: String,
                val aliases: List<DeveloperAlias> = emptyList())
    : AbstractDomainObject<Developer.Id, Developer.Key>(iid), ProjectScoped

data class DeveloperAlias(val name: String, val email: String,
                          val confidence: AliasConfidence,
                          val firstSeenIn: Repository.Id, val firstSeenAt: Instant)
// DeveloperAlias is a value object — no iid, no port
```

### Repository aggregate

```kotlin
class Repository(iid: Id, val projectId: Project.Id, val url: String,
                 val defaultBranch: String = "main")
    : AbstractDomainObject<Repository.Id, Repository.Key>(iid)

class Branch(iid: Id, val repositoryId: Repository.Id, val name: String, val headSha: String)
    : AbstractDomainObject<Branch.Id, Branch.Key>(iid), RepositoryScoped

class Commit(iid: ScopedCommitId, val author: DeveloperIdentity,
             val committer: DeveloperIdentity, val authoredAt: Instant,
             val committedAt: Instant, val message: String,
             val parentIds: List<ScopedCommitId>,   // empty = root commit
             val childIds: List<ScopedCommitId>,    // empty = HEAD; built on ingest
             val developerId: Developer.Id,         // cross-aggregate ID ref
             val fileChanges: List<FileChange>)
    : AbstractDomainObject<ScopedCommitId, ScopedCommitId>(iid), RepositoryScoped {
    init {
        // All parentIds, childIds, and fileChanges must share the same repositoryId
        ScopeGuard.requireBelongsTo(iid.repositoryId, *fileChanges.toTypedArray())
    }
}

// FileChange, Hunk, DiffLine are value objects — no iid, no port
data class FileChange(override val repositoryId: Repository.Id,
                      val oldPath: String?, val newPath: String?,
                      val changeType: ChangeType, val linesAdded: Int,
                      val linesDeleted: Int, val hunks: List<Hunk>) : RepositoryScoped
```

---

## 4. Identity & Scoping

### `ScopedCommitId` — the key type for all commit references

```kotlin
data class ScopedCommitId(val repositoryId: Repository.Id, val sha: String) {
    override fun toString() = "${repositoryId.value}:$sha"
}
```

A commit SHA is **not globally unique** — forks share SHAs. Every commit reference anywhere in the system must carry `repositoryId`. This means cross-repo mix-ups are impossible to construct silently.

### `RepositoryScoped` and `ScopeGuard`

```kotlin
interface RepositoryScoped  { fun repositoryId(): Repository.Id }
interface ProjectScoped     { fun projectId(): Project.Id }

object ScopeGuard {
    fun requireBelongsTo(repositoryId: Repository.Id, vararg objects: RepositoryScoped) {
        objects.forEach { obj ->
            require(obj.repositoryId() == repositoryId) {
                "${obj::class.simpleName} belongs to ${obj.repositoryId()}, not $repositoryId"
            }
        }
    }
}
```

### Four independent defence layers against cross-repo mixing

| Layer | Mechanism | Catches |
|---|---|---|
| Type system | `ScopedCommitId` carries `repositoryId` | Wrong ID is visible at the call site |
| Domain invariant | `Commit.init` + `ScopeGuard` | Throws `IllegalArgumentException` at construction |
| Port interface | Every query takes `repositoryId` as primary param | Infra cannot load without repo context |
| Database | Composite PK `(repository_id, sha)` + FK on `commit_parents` | Rejects corrupt data at DB level |

---

## 5. Bidirectional Modelling

### The core rule

> **Child objects carry the parent's ID. The parent never holds a collection of children.**

This is the exact inversion of JPA's `@OneToMany`. The port replaces `repo.commits`. The `repositoryId` on `Commit` replaces `commit.repository`.

### JPA thinking vs DDD thinking

| JPA / old approach | DDD / hexagonal approach |
|---|---|
| `Repository.commits: List<Commit>` | `CommitScopedPort.findByRepository(repositoryId)` |
| `Commit.repository: Repository` back-ref | `Commit.repositoryId: Repository.Id` ID ref |
| Loading `Repository` loads ALL commits | Loading `Repository` loads only its own fields |
| Circular object graph | Acyclic domain model |
| Two aggregates in one transaction | Each aggregate is its own consistency boundary |

### How navigation works

```kotlin
// Use case — navigates Repository → Commits via port, not via object ref
class GetCommitHistoryUseCase(
    private val repositoryPort: RepositoryInfrastructurePort,
    private val commitPort: CommitScopedPort
) {
    fun execute(repositoryId: Repository.Id): Sequence<Commit> {
        repositoryPort.findByIid(repositoryId)
            ?: throw NotFoundException("Repository $repositoryId not found")
        return commitPort.findByRepository(repositoryId)  // ← this IS the navigation
    }
}
```

### Commit child pointers

Git has no child pointers natively — children are discovered by inverting the parent map during ingest:

```kotlin
// Ingestion adapter builds childIds from parentIds — no second DB pass
fun ingestBatch(commits: List<Commit>): List<Commit> {
    val childMap = mutableMapOf<ScopedCommitId, MutableList<ScopedCommitId>>()
    commits.forEach { c ->
        c.parentIds.forEach { parentId -> childMap.getOrPut(parentId) { mutableListOf() } += c.id }
    }
    // merge with existing childIds from DB for incremental ingest, then save
}
```

In the schema, both directions are served by querying `commit_parents` from either side — no separate `child_commits` table.

---

## 6. Boundary Assemblers

### Where assemblers live

Assemblers live in the **infrastructure layer** only. The domain never imports an assembler.

```
Domain model   ←──(toDomain)──   Assembler   ──(toEntity)──→   JPA/Arango entity
```

### Handling cyclic JPA relationships

JPA allows bidirectional `@OneToMany` / `@ManyToOne`. The assembler resolves cycles by never recursing across a boundary:

| Cycle | Domain solution | Assembler strategy |
|---|---|---|
| `Commit → parent Commit` (DAG) | `parentIds: List<ScopedCommitId>` | Map IDs only; BFS traversal in adapter |
| `Branch ↔ HEAD Commit` | `headSha: String` on Branch | No Commit object in Branch; SHA only |
| `Developer ↔ Commit` | `developerId: Developer.Id` on Commit | ID only in `toDomain`; caller provides entity in `toEntity` |
| `Repository ↔ Branch` | `repositoryId: Repository.Id` on Branch | Top-down only; Branch has no back-ref object |

### Value class workaround for `findByIid`

Per the `BinocularInfrastructurePort` KDoc, Kotlin value classes cause JVM name mangling that prevents Spring AOP from intercepting `@MappingSession`. Required pattern:

```kotlin
@Component
class DeveloperPostgresAdapter : DeveloperInfrastructurePort {
    @Autowired private lateinit var self: DeveloperPostgresAdapter

    // Public override — AOP cannot intercept value-class-mangled signatures
    override fun findByIid(iid: Developer.Id): Developer? = self.findByIidInternal(iid)

    @MappingSession  // AOP intercepts here
    protected fun findByIidInternal(iid: Developer.Id): Developer? =
        jpaRepo.findById(iid.value)?.let(assembler::toDomain)
}
```

Apply this pattern to all adapters where `Iid` is a value class: `Developer.Id`, `Branch.Id`, `Project.Id`, `Repository.Id`.

---

## 7. Multi-Project & Multi-Repository

### Project ↔ Repository cardinality

- A `Project` can exist **without** a repository (planned, archived)
- A `Repository` **cannot** exist without a `Project`
- One project owns at most one repository (1:0..1)

```kotlin
class Project(..., val repositoryId: Repository.Id? = null) {
    fun attachRepository(repositoryId: Repository.Id): Project {
        require(this.repositoryId == null) { "Project already has a repository" }
        return copy(repositoryId = repositoryId)
    }
}

class Repository(..., val projectId: Project.Id, ...)  // mandatory
```

### Cross-aggregate reference: `Commit.developerId`

`Commit` lives in the Repository aggregate. `Developer` lives in the Project aggregate. The link is an ID reference only:

```
Repository aggregate          Project aggregate
Commit.developerId  ─────ID──▶  Developer.iid
```

This means:
- Loading a `Commit` does **not** load the `Developer` object
- Cross-aggregate consistency is maintained by the use case, not by object refs
- The use case resolves `developerId → Developer` via `DeveloperScopedPort` when needed

### Portfolio-level data (future)

Cross-repo analysis results (churn, bus factor, coupling) are **read models**, not domain aggregates. They are assembled by dedicated query use cases from multiple port calls and never mutated.

---

## 8. Developer Identity & Alias Resolution

### Problem

The same person commits under multiple emails (`alice@company.com`, `alice.smith@gmail.com`). Git records the raw `DeveloperIdentity` snapshot at commit time. The system must resolve these to one canonical `Developer` within a project.

### `DeveloperAlias` and confidence scoring

```kotlin
enum class AliasConfidence { CONFIRMED, HIGH, MEDIUM, LOW, REJECTED }

data class DeveloperAlias(
    val name: String,
    val email: String,
    val confidence: AliasConfidence,
    val firstSeenIn: Repository.Id,
    val firstSeenAt: Instant
)
```

`REJECTED` aliases are permanently blocked from re-matching — `Developer.withAlias()` enforces this at construction.

### Resolution strategy chain

Strategies are tried in descending confidence order. First match wins:

| Strategy | `AliasConfidence` | Match condition |
|---|---|---|
| `ExactEmailStrategy` | `CONFIRMED` | `email` exact match |
| `NormalizedEmailStrategy` | `HIGH` | lowercase + strip `+tags` |
| `NameAndDomainStrategy` | `MEDIUM` | same name + same email domain |
| `NameSimilarityStrategy` | `LOW` | Jaro-Winkler ≥ threshold |

If no strategy matches, a new canonical `Developer` is created from the raw identity.

### `Commit` carries both raw and resolved identity

```kotlin
class Commit(
    val author: DeveloperIdentity,   // raw git snapshot — immutable, always present
    val developerId: Developer.Id,   // resolved canonical Developer within Project
    ...
)
```

This ensures git history is never rewritten (raw identity preserved) while analysis can group by canonical developer.

---

## 9. Dual-Backend Persistence

Both backends store the same domain model. The backend is selected per deployment via `msr.db.backend: postgres | arango`. The domain, ports, and use cases are identical for both.

### PostgreSQL — normalised

```
commits (repository_id, sha) PK
  └── commit_parents          adjacency table; serves both parent and child traversal
  └── file_changes
        └── hunks             diff_lines stored as JSONB — avoids billion-row table
developer_aliases             separate table; indexed on normalized email
```

Key decisions:
- Composite PK `(repository_id, sha)` on `commits` — SHA alone is not globally unique
- `commit_parents` FK both columns: `(repository_id, sha)` and `(repository_id, parent_sha)` — prevents cross-repo parent links at DB level
- `diff_lines` stored as JSONB inside `hunks` — avoids a table with potentially billions of rows while remaining queryable via jsonb operators
- Materialized view `file_co_changes` for logical coupling queries — refreshed after ingestion
- JDBC batch insert with `ON CONFLICT DO NOTHING` for idempotent re-ingestion at MSR scale (not JPA `saveAll`)

### ArangoDB — document + graph

```
commits collection    — full Commit document with embedded fileChanges → hunks → lines
commit_parents        — edge collection: commits → commits (traversed OUTBOUND for parents, INBOUND for children)
authored_by           — edge collection: commits → developers
```

Key decisions:
- Entire `Commit` (including all `FileChange` and `Hunk` data) is one document — no joins on read
- Graph traversal for ancestry (`FOR v IN 1..@depth OUTBOUND @startId commit_parents`) replaces BFS loop
- `UniqueVertices: 'global'` option handles merge-commit diamonds natively

### Assembler separation

Each backend has its own assembler. No shared assembler between backends:

```
CommitPgAssembler     — Commit ↔ CommitJpaEntity (normalised)
CommitArangoAssembler — Commit ↔ CommitArangoDoc  (embedded)
```

The domain model, ports, and use cases are untouched when switching backends.

---

## 10. Port Design

### `BinocularInfrastructurePort` — aggregate roots only

```kotlin
interface BinocularInfrastructurePort<T : AbstractDomainObject<Iid, *>, Iid> {
    fun findAll(): Iterable<T>
    fun findAll(pageable: Pageable): Page<T>
    fun findByIid(iid: Iid): T?
    fun create(value: T): T
    fun update(value: T): T
    fun saveAll(values: Collection<T>): Iterable<T>
}
```

Implemented by:

```kotlin
interface ProjectInfrastructurePort    : BinocularInfrastructurePort<Project,    Project.Id>
interface RepositoryInfrastructurePort : BinocularInfrastructurePort<Repository, Repository.Id>
```

### Scoped sub-ports — owned entities

Owned entities (`Developer`, `Branch`, `Commit`) have narrower scoped ports. Every method takes the owning aggregate's ID as its primary parameter. No `findAll()`, no `delete()`, no independent lifecycle.

```kotlin
interface DeveloperScopedPort {
    fun findByProject(projectId: Project.Id): List<Developer>
    fun findByEmail(projectId: Project.Id, email: String): Developer?
    fun findByNormalizedEmail(projectId: Project.Id, normalizedEmail: String): Developer?
    fun save(developer: Developer): Developer
    fun saveAll(developers: Collection<Developer>): List<Developer>
}

interface BranchScopedPort {
    fun findByRepository(repositoryId: Repository.Id): List<Branch>
    fun findByKey(key: Branch.Key): Branch?
    fun save(branch: Branch): Branch
    fun saveAll(branches: Collection<Branch>): List<Branch>
}

interface CommitScopedPort {
    fun findByRepository(repositoryId: Repository.Id): Sequence<Commit>  // streamed
    fun findById(id: ScopedCommitId): Commit?
    fun findChildIds(ids: List<ScopedCommitId>): Map<ScopedCommitId, List<ScopedCommitId>>
    fun save(commit: Commit): Commit
    fun saveAll(commits: Collection<Commit>): List<Commit>
}
```

`CommitScopedPort.findByRepository` returns `Sequence<Commit>` — never `List`. A real repository has 100k+ commits; loading them into heap would be an OOM condition.

### Port decision table

| Type | Port | Reason |
|---|---|---|
| `Project` | `BinocularInfrastructurePort` | Aggregate root — full lifecycle |
| `Repository` | `BinocularInfrastructurePort` | Aggregate root — full lifecycle |
| `Developer` | `DeveloperScopedPort` | Owned by Project — no independent lifecycle |
| `Branch` | `BranchScopedPort` | Owned by Repository — no independent lifecycle |
| `Commit` | `CommitScopedPort` | Owned by Repository — but too large to traverse via parent |
| `FileChange` `Hunk` `DiffLine` `DeveloperAlias` `Remote` | — | Value objects — embedded, no port |

---

## 11. Key Rules Reference

| # | Rule |
|---|---|
| 1 | Aggregates reference each other by **ID only** — never by object reference |
| 2 | Only aggregate roots get a `BinocularInfrastructurePort` |
| 3 | `data class` must not be used for domain entities — use `class` to prevent `copy()` bypassing `init` invariants |
| 4 | `Commit.init` validates scope of all `parentIds`, `childIds`, and `fileChanges` |
| 5 | Every commit reference everywhere uses `ScopedCommitId(repositoryId, sha)` — bare SHA strings are forbidden |
| 6 | `Developer` belongs to `Project`, not `Repository` — one person may contribute to many repos within a project |
| 7 | `findByRepository` on `CommitScopedPort` returns `Sequence<Commit>`, never `List` |
| 8 | Assemblers live in infrastructure only — the domain never imports an assembler |
| 9 | Each backend (PostgreSQL, ArangoDB) has its own assembler — no shared assembler |
| 10 | Batch ingest uses JDBC `ON CONFLICT DO NOTHING` (PG) or `insertDocuments(overwriteMode=ignore)` (Arango) — never JPA `saveAll` |
| 11 | Value class `Iid` types require the self-injection + `@MappingSession` workaround in adapters (KT-31420) |
| 12 | `Repository.uniqueKey` is `url` — `localPath` is an infra concern, not a business key |
| 13 | Cross-repo analysis results are read models (query side only) — they are never domain aggregates |
| 14 | `DeveloperAlias.confidence == REJECTED` permanently blocks re-matching — enforced in `Developer.withAlias()` |