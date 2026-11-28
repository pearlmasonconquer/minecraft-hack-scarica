# Installazione

Solo jar, senza password.

## Serve

- Java Edition 1.21.x su Windows
- Fabric Loader 0.16+
- Fabric API
- Java 21

## Passi

1. Apri `%appdata%\.minecraft\mods` (crea se manca)
2. Metti dentro il jar della release
3. Metti dentro Fabric API
4. Seleziona il profilo Fabric

Forge non lo carica.

## Menu

`MAIUSC DESTRA`. Riassegna in `Opzioni → Comandi` se il tasto è occupato.

## Sintomi

| Sintomo | Soluzione |
|---|---|
| Non compare tra le mod | profilo Fabric, Java 21 |
| Crash all'avvio | Fabric API mancante |
| Il menu non scorre | scala GUI sotto 3 |
| Tasto morto | conflitto di assegnazione |

## Disinstallazione

Elimina il jar da `mods`.
