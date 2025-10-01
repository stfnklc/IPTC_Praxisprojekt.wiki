# ADR 1 — Backend: Node.js + TypeScript + Fastify

**Status**: Accepted  
**Context**:  
Wir benötigen ein performantes, typensicheres Backend für den Prototyp. Node.js ist bereits im Projektumfeld gesetzt.  

**Decision**:  
Wir verwenden **Node.js + TypeScript + Fastify** als Backend-Framework.  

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
