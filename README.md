# Sachin Kumar Singh

**Software developer · Backend engineering, distributed systems & developer tools**

I build storage engines, networked services and developer tools, with an emphasis on correctness, durability and testable design. I also build full-stack interfaces for the systems I work on.

B.Tech (Electrical Engineering), class of 2027 · Open to software engineering roles and internships.

[LinkedIn](https://www.linkedin.com/in/sachinsinghdev/) · [LeetCode](https://leetcode.com/u/silentknight19/)

## Selected projects

### [Antares](https://github.com/silent-knight19/Antares) — Redis-compatible server

A Go implementation of the RESP2 protocol with 71 commands, append-only persistence, eviction, transactions and asynchronous replication with full and partial resynchronization.

**Engineering evidence:** Differential testing against Redis 7.4.11, selected upstream Tcl tests and a 100-iteration crash-test harness.

[Source](https://github.com/silent-knight19/Antares/tree/master/internal) · [Tests](https://github.com/silent-knight19/Antares/tree/master/tests)

### [Lattice](https://github.com/silent-knight19/Lattice) — Distributed key-value store

An LSM-tree storage engine in Go with a write-ahead log, skip-list memtable, Bloom-filtered SSTables and leveled compaction. Raft consensus, mutual TLS and certificate-bound access control support distributed operation.

[Architecture](https://github.com/silent-knight19/Lattice/blob/main/docs/architecture-spec.md) · [Known limitations](https://github.com/silent-knight19/Lattice/blob/main/docs/known-limitations.md) · [Demo](https://lattice-dydy.onrender.com)

### [Itehaas](https://github.com/silent-knight19/Itehaas) — Distributed version control

A Git-inspired version control engine in Rust, with content-addressed objects, branching, three-way merges and remote synchronization. A Fastify/PostgreSQL API and Next.js interface provide repository hosting and collaboration.

[Object model](https://github.com/silent-knight19/Itehaas/blob/master/docs/object-model.md) · [Rust implementation](https://github.com/silent-knight19/Itehaas/tree/master/vcs) · [Demo](https://itehaas-web.vercel.app)

## More work

- **[Ruko](https://github.com/silent-knight19/Ruko-V_1)** — Hindi-first voice interface for scam-risk guidance, combining deterministic safety checks with browser speech recognition. Built for the Wispr Flow × Scaler hackathon. [Live app](https://ruko-v1.vercel.app/)
- **[Quota](https://github.com/silent-knight19/Quota)** — Local AI token usage and estimated cost tracking for VS Code and Antigravity, backed by SQLite.
- **[Roundset](https://github.com/silent-knight19/Roundset)** — AI interview platform in development, with a typed Express API, React client and shared validation contracts.

## Technical focus

**Languages:** Go, Rust, TypeScript, Java, Python  
**Systems:** Storage engines, networking, distributed consensus, testing  
**Application development:** Node.js, React, Next.js, PostgreSQL, MongoDB, Docker
