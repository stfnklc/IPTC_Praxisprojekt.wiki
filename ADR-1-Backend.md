# ADR 1 — Backend: Node.js + TypeScript + Fastify

**Status**: Accepted  
**Context**:  
Es wird ein performantes, typensicheres Backend für den Prototyp benötigz. Node.js ist bereits im Projektumfeld gesetzt.  

**Decision**:  
Ich verwende **Node.js + TypeScript + Fastify** als Backend-Framework.  

**Consequences**:  
- ✔️ Gute TypeScript-Integration, hohe Performance, moderne API.  
- ✔️ Bleibt im „JavaScript end-to-end“-Ansatz.  
- ❌ Etwas kleinere Community als Express.  

**Alternatives**:  
- **Express** — große Community, viele Beispiele, aber schlechter typisierbar und langsamer.  
- **NestJS** — strukturierter, aber zu viel Boilerplate für Prototyp.  
- **Go / Python / Rust** — performant, aber höherer Setup-Aufwand und Kontextwechsel.  

---

[⬅️ Zurück zur Übersicht](Architekturentscheidungen)
