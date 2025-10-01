# ADR 2 — ORM & DB: Prisma + SQLite

**Status**: Accepted  
**Context**:  
Eine schnelle, einfache Datenbanklösung für den Prototyp mit gutem TypeScript-Support.  

**Decision**:  
Ich verwende **Prisma** als ORM und **SQLite** als Datenbank im Dev/Prototype-Setup.  

**Consequences**:  
✔️ Sehr gute Developer Experience mit Prisma in TypeScript.  
✔️ SQLite einfach lokal verwendbar, minimaler Setup.  
❌ SQLite nicht production-ready für große Workloads.  

**Alternatives**:  
- **Postgres** — robust und production-ready, aber aufwändiger im Setup.  
- **TypeORM / Sequelize** — weniger moderne DX als Prisma.  
- **MongoDB** — flexible Dokumente, aber relationale Struktur passt hier besser.  

---

[⬅️ Zurück zur Übersicht](Architekturentscheidungen)
