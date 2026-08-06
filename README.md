# POS.vector — Identity & Response Layer (iki1uc)

POS.vector ist die Positions‑Ebene im iki1uc‑System.  
Sie erweitert die 4u‑Achse und verbindet alle PX‑Systeme (PX3, PX6, PX9, PX12).

## 4u — Response Layer 7
4u ersetzt die alte RESPO‑Achse durch ein neues Modell:

- OK — Zustimmung  
- NOK — Ablehnung  
- FLOW — System fließt  
- BREAK — System bricht  
- ECHO — Spiegelung  
- VOID — Neutral  
- ROOT — Rückkehr  

## POS.vector — Identitäts‑Achse
Die POS‑Achse definiert Position über ROOT, FLOW und POS:

POS(x) = ROOT(x) + FLOW(x) + POS(x)


## System‑Verbindungen
POS.vector verbindet:

- PX‑TRIO (PX3 / PX6 / PX9)  
- PX12 / PX4 (Fusion + Achse)  
- SYS / SYS‑x (System + Kreuzung)  
- 2me (Mirror‑Return)  
- TEM (Zeit)  
- UI‑Scanner  
- FUNKTION  

## Status
POS.vector ist aktiv, stabil und vollständig iki1uc‑kompatibel.
