# ADR 3 - Metadata Tool: exiftool

**Status**: Accepted  
**Context**:  
Metadaten (IPTC/XMP/EXIF) müssen zuverlässig ausgelesen und bearbeitet werden können.  

**Decision**:  
Wir verwenden **exiftool** (CLI oder exiftool-vendored).  

**Consequences**:  
✔️  Beste Coverage für IPTC/XMP/EXIF.  
✔️  CLI einfach integrierbar.  
❌  Externe Abhängigkeit (Binary).  

**Alternatives**:  
- **pure JS libraries (piexifjs, exif-reader)** - leichter, aber eingeschränkte Unterstützung.  
- **ImageMagick** - Fokus auf Bildbearbeitung, weniger für Metadaten.  
- **libraw / exiv2** - Alternativen, aber weniger einfach und weniger umfassend.  

---

[⬅️  Zurück zur Übersicht](Home)
