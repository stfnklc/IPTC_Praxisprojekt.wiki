# ADR 4 - Worker: Node Polling Worker

**Status**: Accepted  
**Context**:  
Ich brauche eine einfache Möglichkeit, eingehende Uploads asynchron zu verarbeiten.  

**Decision**:  
Implementierung eines **Node Polling Worker** mit einfachem Polling-Loop.  

**Consequences**:  
✔️ Sehr einfach umzusetzen.  
✔️ Gut geeignet für Prototyp.  
❌ Weniger effizient und skalierbar als Queue-Lösungen.  

**Alternatives**:  
- **Queue + Redis + BullMQ** - robust mit Retry/Backoff, besser für Produktion.  
- **Event-driven (DB triggers / Kafka)** - zu komplex für Prototyp.  
- **Child-process pro Upload** - sofortiger Trigger, aber weniger resilient.  

---

[⬅️ Zurück zur Übersicht](Home)
