# Gestione noleggio veicoli
**Basi di Dati · prototipo universitario**

Il lavoro parte dai requisiti di un noleggio e li traduce in un modello entità-relazioni, uno schema relazionale e un prototipo web in Python/Django. Il progetto collega il veicolo disponibile al periodo della prenotazione e alle informazioni necessarie per gestire contratto e cauzione.

```mermaid
flowchart LR
  V[Veicolo] --> P[Prenotazione]
  U[Utente] --> P
  P --> C[Contratto]
  C --> D[Cauzione]
```

La scheda è pubblica. Il database di esempio, gli accessi demo e la copia completa del progetto non sono allegati.
