# ADR 6 - Storage: lokales Dateisystem

**Status**: Accepted  
**Context**:  
Ich brauche eine einfache Möglichkeit, hochgeladene Bilder zu speichern.  

**Decision**:  
Speicherung der Dateien erfolgt im **lokalen Dateisystem (`./storage/images`)**.  

**Consequences**:  
✔️ Sehr einfacher Setup.  
✔️ Keine externe Abhängigkeit.  
❌ Nicht skalierbar / nicht production-ready.  

**Alternatives**:  
- **S3 / MinIO** - production-ready, aber mehr Setup-Aufwand.  
- **DB BLOBs** - ineffizient für große Binärdaten.  

---

[⬅️ Zurück zur Übersicht](Home)
