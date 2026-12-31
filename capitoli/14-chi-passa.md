# 14. Come decide chi passa

[← 13. Impostazioni](13-impostazioni.md) · [Indice](../README.md#indice) · [15. La notte: il Postino e le due AI →](15-la-notte.md)

Questo è il capitolo per chi vuole vedere il meccanismo. Lo racconto con un pomeriggio inventato, passo per passo. I programmi sono quelli delle foto. Manca solo Radio Mattina, l'ho lasciata fuori per non fare confusione.

| Programma | Cosa fa | Livello |
|---|---|---|
| Erbario | riconosce una pianta da una foto | Alta |
| Libreria del Borgo | risponde alle lettere dei lettori | Normale |
| Ricettario | dà le dosi mentre cucini | Normale |
| Atlante | disegna mappe, tante di fila | Bassa |
| Album di casa | descrive centinaia di foto vecchie | Di fondo |

## Un pomeriggio, passo per passo

**1. Non c'è nessuno.** Album di casa ha duecento foto da descrivere e chiede la scheda. È libera: parte subito. È a raffica, quindi tiene il turno finché ha foto (al massimo quattro ore, poi si rimette in fila).

**2. Arriva il Ricettario.** Qualcuno chiede le dosi per sei persone. Il Ricettario è a livello Normale, l'Album è Di fondo: passa davanti. Ma non lo interrompe. L'Album **finisce la foto che sta descrivendo**, poi, se qualcuno più importante aspetta da un paio di minuti, gli lascia la scheda. Il suo posto non lo perde: riprenderà dalla foto dopo.

**3. Si fa posto.** Il modello delle foto è grosso, e quello delle ricette non ci starebbe accanto. La Centralina toglie dalla scheda il modello dell'Album, che adesso è fermo, e aspetta di vedere la memoria libera davvero. Poi fa partire il Ricettario. Toglie solo modelli che non stanno lavorando, e per far posto **non chiude mai un programma**.

**4. Arrivano in due.** Mentre il Ricettario risponde, chiedono la Libreria e l'Erbario. La Libreria è arrivata prima, ma l'Erbario ha il livello più alto: passerà lui. Nella fila, accanto alla Libreria, compare il perché.

**5. A pari livello.** Finito l'Erbario ci sono la Libreria e di nuovo il Ricettario, tutti e due Normale. Chi passa? Si guarda, in quest'ordine:

1. chi ha **appena finito** fa passare gli altri, per qualche secondo;
2. se ho messo io uno prima dell'altro, vale il mio ordine;
3. chi usa il modello **già caricato**: farlo passare prima fa risparmiare un trasloco;
4. chi ha usato **meno la scheda** nelle ultime ventiquattro ore;
5. chi è arrivato prima.

Il livello conta più di tutte e cinque. Più del livello contano poche cose: «La uso io», un gioco aperto, una raffica già cominciata, le ore prenotate. Chi vince fra queste lo scelgo io, quasi sempre: è nel [capitolo 5](05-priorita.md). E le frecce della Coda: se sposto un lavoro a mano, vale il posto che gli ho dato.

**6. Chi aspetta da tanto.** E l'Atlante? È a livello Bassa, e oggi c'è sempre qualcuno davanti. Dopo una decina di minuti **sale** di un livello, e se la gioca con quelli Normale. Così nessuno resta indietro per sempre. Quelli «Di fondo», come l'Album, salgono al massimo fino a Bassa. Fatto il suo turno, ognuno torna al suo livello.

**7. Passo io.** Voglio giocare. Premo «**La uso io**», due ore. Chi sta lavorando finisce la sua richiesta, i modelli fermi escono, e la scheda è mia. Accanto può entrare solo qualcosa di piccolo, come la voce del PC, e solo se l'ho permesso. Gli altri restano in fila e vedono scritto perché. Alla fine delle due ore ripartono.

## Due insieme

Finora ha lavorato uno per volta. Ma l'Erbario usa 7,7 GB e la Libreria 5,8: in 16 GB ci stanno tutti e due. Perché non insieme?

Perché starci non basta. Due modelli che lavorano insieme si rubano la velocità. A volte in due fanno prima, a volte ognuno va a metà e non si è guadagnato niente.

Quindi, se l'interruttore è acceso, prima di far entrare il secondo la Centralina controlla:

- che siano al massimo due;
- che la memoria basti per i **massimi misurati** di tutti e due, con un margine. Uno mai misurato lavora da solo;
- che nessuno dei due abbia chiesto tutta la scheda.

Poi li lascia lavorare e **misura**. Se insieme rendono di più che uno dopo l'altro, quella coppia è buona e si ricorda. Se no, la prossima volta uno alla volta. Un «no» non è per sempre: dopo un paio di settimane riprova, perché nel frattempo i programmi cambiano.

C'è un'ultima regola, contro l'ingiustizia. Due piccoli che si danno il cambio potrebbero tenere fuori un grande per ore. Se il grande aspetta da troppo, accanto non entra più nessuno finché non è passato lui.

## Se qualcosa va storto

**Il motore si blocca.** Per due minuti non escono parole, non risponde, e la scheda è ferma. La Centralina toglie il modello; se non basta, riavvia il motore. La richiesta che non aveva ancora ricevuto niente riparte da sola.

**Finisce la memoria.** Se succede mentre un modello si carica, fa posto e riprova. Se il modello è più grande della scheda non lo rifiuta: una parte va nella RAM. Va più piano, ma va.

**Un programma sparisce mentre aspetta.** Gli altri intanto passano, ma il suo posto resta segnato per cinque minuti: se torna lo ritrova.

**Tocca a uno, ma non si presenta.** Dopo un minuto e mezzo il turno va al prossimo.

**Un programma ha il turno ed è piantato.** Compare «Libera il turno». Questo lo decide una persona: da fuori non si può essere sicuri che stia davvero dormendo.

**La Centralina si riavvia.** La fila è scritta sul disco. Quando torna, ognuno ritrova il suo posto. Se si riavvia tutto il PC, aspetta qualche minuto che i programmi si ripresentino.

**La fila è ferma e nessuno lavora.** Dopo tre minuti così, parte un avviso.

## Chi non fa la fila

**La dettatura.** Chi parla non può aspettare. Lavora sul processore, e se lì c'è un modello lo mette in pausa per qualche secondo.

**Chi non ha bisogno della scheda.** Un programma può chiedere il processore, o il Raspberry Pi 5. Hanno la loro fila, a parte.

**Il gioco che ho aperto io.** Non è un programma della Centralina: lei lo vede, conta la sua memoria, e non lo tocca.

## Le cose che fa senza farsi vedere

Queste non hanno un riquadro, ma sono metà del lavoro.

**Riconosce i programmi da sola.** Un programma chiama il suo motore come ha sempre fatto. In mezzo c'è lei, che capisce chi è e lo mette in fila. Non bisogna riscriverlo.

**Usa una riserva.** Per ogni programma si può scegliere un secondo modello. Se il primo manca, o il motore è spento, risponde quello, e la risposta dice che è della riserva.

**Si guarda da sola.** Se si blocca lei, il sistema se ne accorge dopo un minuto e mezzo e la riavvia. Prima di cadere scrive dov'era rimasta ferma, così si può capire.

**Controlla il suo lavoro.** Quando toglie un modello rilegge la memoria della scheda. Se non è tornata libera lo scrive nel registro. E se la scheda non si riesce a leggere si ferma: non toglie mai niente alla cieca.

## I numeri

I tempi di questa pagina sono quelli che uso io. Quasi tutti si cambiano, dalle [impostazioni](13-impostazioni.md) o dalle [priorità](05-priorita.md). Nelle foto possono essere diversi.

---

[← 13. Impostazioni](13-impostazioni.md) · [Indice](../README.md#indice) · [15. La notte: il Postino e le due AI →](15-la-notte.md)

*Nelle foto e negli esempi i dati sono inventati: programmi, modelli, chat, mattoni, pezzi del PC, ore, numeri e voti. Il codice non è pubblico. Una parola che non conosci? Sono spiegate [qui](01-il-problema.md#le-parole).*
