# BioScore

Dati biometrici, tempo, geometria e sonificazione.

BioScore riunisce le definizioni Grasshopper per dati biometrici e orologio temporale con gli esperimenti di conversione in MIDI, visualizzazione e forme parametriche.

## Struttura

```text
grasshopper/       definizioni .gh e .ghx
dati-esempio/      dataset sintetici o anonimizzati
midi/              mapping, test e file MIDI di esempio
documentazione/    flusso dati, mapping e istruzioni
```

## Principi

- Nessun dato sanitario personale o identificabile viene pubblicato.
- I dati di esempio devono essere anonimizzati o generati artificialmente.
- Il progetto può trasformare dati in suono, MIDI, visualizzazione o geometria, senza attribuire valore clinico ai risultati.

## Moduli

- importazione CSV, GPX e TCX;
- normalizzazione dei segnali;
- Orologio biometrico come modulo temporale;
- mapping verso MIDI, VCV Rack, Ableton e visualizzazioni.
