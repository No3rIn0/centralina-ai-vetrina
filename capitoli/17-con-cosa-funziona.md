# 17. Con cosa funziona, e cosa manca

[← 16. Gli errori veri, e cosa hanno insegnato](16-gli-errori.md) · [Indice](../README.md#indice)

## Il mio PC

- Un PC con **Linux**, un processore AMD e una scheda video NVIDIA da 16 GB. Nelle foto si leggono altri pezzi: **i pezzi del PC delle foto sono inventati**.
- Un **Raspberry Pi 5**, un computer piccolo e sempre acceso, per le cose leggere.
- Un telefono normale, col suo browser. Non c'è un'app da installare: è una pagina.

È fatta per il mio PC. **Su altri computer non l'ho provata.**

## I programmi

| Programma | A cosa serve | Dove gira |
|---|---|---|
| Ollama | fa girare i modelli che scrivono | in casa |
| LM Studio | lo stesso, con altri modelli | in casa |
| ComfyUI | fa girare i modelli che disegnano | in casa |
| Claude | la chat e il Code del [capitolo 15](15-la-notte.md) | sui computer di Anthropic |

La fila, le regole, le prove dei modelli, la voce, il registro: gira tutto in casa. Anche il cloud si può usare, ma ha un tetto di spesa, e con zero è spento.

## Cosa manca ancora

Quello che hai letto fin qui funziona oggi. Questo no, o non ancora.

- **Quali modelli vanno d'accordo.** La Centralina misura già quali coppie rendono lavorando insieme. Ma nella pagina di un modello questa parte è ancora vuota.
- **Le foto dei lavori.** Vorrei un archivio con le prove di ogni lavoro finito. Il posto c'è, ma non è ancora in funzione.
- **Una seconda scheda video.** Il programma è pronto a vederne due, ma io ne ho una sola: non l'ho mai provato.
- **Le statistiche.** Il magazzino delle misure raccoglie da poco. I grafici sui mesi arriveranno quando ci saranno i mesi.
- **Rifare il PC da zero.** I dati si copiano ogni notte, e so che si rimettono. C'è anche una guida per ricostruire tutto il resto, ma da cima a fondo non l'ho ancora provata.
- **Le altre lingue.** La pagina parla solo italiano.

## I limiti

- Vede tutto quello che usa la scheda, ma **mette in fila solo chi passa da lei**. Un gioco non lo può mettere in coda.
- Non rende la scheda più veloce. Toglie i traslochi inutili e le attese senza motivo: la velocità è quella che è.
- Quando un modello è più grande della scheda lo fa girare lo stesso, ma più piano.

## Domande

**Posso scaricarla?** No. Il codice non è pubblico, e qui non c'è niente da scaricare.

**Allora perché la racconti?** Perché il problema ce l'hanno in tanti: chiunque abbia una scheda video e più di un programma che la vuole. Le idee si possono copiare anche senza il codice.

**E io cosa posso fare, intanto?** Se hai Ollama, guarda la sua impostazione per tenere caricato un modello solo alla volta (si chiama `OLLAMA_MAX_LOADED_MODELS`). Non è una fila, ma toglie i litigi più comuni.

**L'hai scritta tu?** L'idea, le regole e le decisioni sono mie. Il codice l'ha scritto Claude, di Anthropic, seguendo quello che decidiamo insieme.

**I voti dei modelli sono veri?** No. Le prove le faccio davvero, ma nelle foto i modelli e i voti sono inventati. E anche quelli veri sarebbero prove fatte sul mio PC, non una classifica.

## I marchi

AMD, Ryzen e le loro combinazioni sono marchi di Advanced Micro Devices, Inc. NVIDIA, GeForce e GeForce RTX sono marchi di NVIDIA Corporation negli Stati Uniti e in altri paesi. Raspberry Pi is a trademark of Raspberry Pi Ltd. Claude è un marchio di Anthropic, PBC. Gli altri nomi sono dei loro proprietari. Questo progetto non è legato a nessuno di loro.

---

[← 16. Gli errori veri, e cosa hanno insegnato](16-gli-errori.md) · [Indice](../README.md#indice)

*Nelle foto e negli esempi i dati sono inventati: programmi, modelli, chat, mattoni, pezzi del PC, ore, numeri e voti. Il codice non è pubblico. Una parola che non conosci? Sono spiegate [qui](01-il-problema.md#le-parole).*
