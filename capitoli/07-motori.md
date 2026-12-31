# 7. Motori e scheda

[← 6. Modelli](06-modelli.md) · [Indice](../README.md#indice) · [8. Voce →](08-voce.md)

Un modello è un file: da solo non fa niente. Per farlo lavorare serve un **motore**, cioè un programma che lo carica e lo usa. Un po' come un film e il lettore video.

Io ne ho tre: **Ollama** e **LM Studio** per i testi, **ComfyUI** per le immagini. Li hanno fatti altri, e sono ottimi. Ma ognuno pensa per sé. La Centralina sta davanti a tutti e tre.

![La pagina dei motori, dal PC](../foto/07-motori-pc-prima-schermata.png)

## I riquadri

### Scheda video, processore e RAM

<p><img src="../foto/07-motori-tre-carte-stretta.png" alt="Le tre carte: scheda video, processore e RAM" width="780"></p>

I tre pezzi del PC che contano, in grande. Quanto lavorano, quanto è pieno ognuno, e chi li sta riempiendo.

### Memoria della scheda

<p><img src="../foto/07-motori-memoria-telefono.png" alt="La memoria della scheda, divisa fra chi la usa" width="375"></p>

Una barra sola con dentro tutto: il modello che lavora, il desktop, quello che la scheda tiene per sé, e quanto è libero. Toccando un pezzo si vede di chi è.

Se la scheda si scalda troppo e resta calda, parte un avviso.

### I motori

<p><img src="../foto/07-motori-motori-telefono.png" alt="I tre motori, ognuno con la sua versione e il suo battito" width="375"></p>

Ogni pochi secondi la Centralina chiede a ogni motore «sei vivo?». La risposta si chiama **battito**.

A volte un motore resta acceso ma non lavora più: è la cosa più difficile da capire dall'esterno. Lei guarda tre segni insieme. Non escono parole, non risponde al battito, e la scheda è ferma. Se durano due minuti, il motore è bloccato: prima toglie il modello, e se non basta lo riavvia.

«Pausa» ferma un motore solo. E quando si aggiorna Ollama o LM Studio, la Centralina gli fa fare una piccola prova. Se va male lo mette in pausa da sola, così gli altri programmi non ci sbattono contro.

Con «+ Aggiungi un motore» se ne può aggiungere un altro. Per farlo entrare nella fila serve ancora un passo a mano, fuori dalla pagina.

### La corsia del Raspberry e del cloud

Una **corsia** è una fila a parte, per chi non usa la scheda video.

<p><img src="../foto/07-motori-corsia-telefono.png" alt="I motori fuori dal PC: il Raspberry Pi 5 e il cloud" width="375"></p>

Un **Raspberry Pi 5** è un computer grande come un mazzo di carte, sempre acceso, che consuma pochissimo. Per le cose leggere basta lui, e chi lo usa non entra nella fila della scheda video.

Poi c'è il **cloud**, cioè i modelli che girano sui computer di altri, a pagamento. Qui il tetto di spesa lo metto io: per mese e per ogni richiesta. Se il tetto è zero, come nella foto, il cloud è spento.

## Un esempio

Aggiorno Ollama la sera, di fretta. La versione nuova ha un difetto: si accende, ma non risponde. Senza Centralina me ne accorgo quando tutti i programmi danno errore. Così invece la piccola prova dopo l'aggiornamento fallisce, il motore va in pausa, e trovo un avviso che dice quale e perché. Chi usa gli altri due non si accorge di niente.

## Dal telefono

<p><img src="../foto/07-motori-telefono-prima-schermata.png" alt="I motori dal telefono" width="300"></p>

<details>
<summary>La pagina intera, dal PC</summary>

![La pagina dei motori intera](../foto/07-motori-pc.png)

</details>

---

[← 6. Modelli](06-modelli.md) · [Indice](../README.md#indice) · [8. Voce →](08-voce.md)

*Nelle foto e negli esempi i dati sono inventati: programmi, modelli, chat, mattoni, pezzi del PC, ore, numeri e voti. Il codice non è pubblico. Una parola che non conosci? Sono spiegate [qui](01-il-problema.md#le-parole).*
