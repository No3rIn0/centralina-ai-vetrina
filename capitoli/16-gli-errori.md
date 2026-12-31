# 16. Gli errori veri, e cosa hanno insegnato

[← 15. La notte: il Postino e le due AI](15-la-notte.md) · [Indice](../README.md#indice) · [17. Con cosa funziona, e cosa manca →](17-con-cosa-funziona.md)

Le foto degli altri capitoli sono inventate, questi no, numeri compresi. Sono otto cose andate storte davvero, e tutte sistemate. Le racconto perché quasi ognuna può capitare a chiunque costruisca qualcosa.

## 1. Nove parole, due minuti e mezzo

**Cosa è successo.** Una frase di nove parole, che si legge in tre secondi, usciva lunga 151 secondi. Una voce che andava avanti a vuoto, senza fermarsi mai.

**Perché.** Il programma impara una voce da due cose: la registrazione, e le parole dette nella registrazione. Nella casella delle parole era finito un altro testo. Le due cose non combaciavano più, e lui non sapeva più dove finiva una frase.

**Cosa è cambiato.** La pagina avvisa se le parole sono troppe o troppo poche per quei secondi. I testi di prima si possono rimettere. E una lettura che dura molto più del previsto si ferma da sola.

> **Un programma deve accorgersi quando il suo risultato è assurdo.** Tre secondi diventati due minuti e mezzo li nota anche un bambino. Bisogna scriverglielo.

## 2. L'allarme che gridava sempre

**Cosa è successo.** In un giorno e mezzo l'avviso «la coda è ferma» è scattato 105 volte. In 99 non era ferma per niente: stava lavorando.

**Perché.** Guardava da quanto tempo qualcuno aspettava. Ma se davanti c'è un lavoro lungo, aspettare è normale.

**Cosa è cambiato.** Adesso suona solo se qualcuno aspetta **e** la scheda non sta lavorando. La notte dopo, più di duemila lavori e nessun allarme a vuoto.

> **Un allarme che suona sempre viene spento.** E da quel momento non avvisa più nemmeno quando serve. In quei giorni la notifica sul telefono era già spenta.

## 3. Il backup muto

**Cosa è successo.** Da due settimane il backup girava senza allarme. Se si fosse fermato, nessuno me l'avrebbe detto. L'ha scoperto un controllo generale.

**Perché.** L'avviso c'era. Ma viveva dentro un pezzo vecchio, che avevo spento perché non serviva più. Spento il pezzo, spento anche l'avviso.

**Cosa è cambiato.** Del backup adesso si occupa la parte che è sempre accesa, ogni pochi minuti. Il riquadro è nel [capitolo 11](11-backup.md).

> **Quando spegni una cosa, chiediti cosa faceva senza dirtelo.**

## 4. Due gentilezze che insieme bloccavano tutto

**Cosa è successo.** Due programmi si alternavano, con due modelli che insieme non ci stavano. Tre richieste su quattro restavano ferme per minuti.

**Perché.** Il motore, Ollama, stava togliendo il primo modello per far posto al secondo. Nello stesso momento la Centralina, per gentilezza, gli allungava la permanenza: «è ancora utile, tienilo». E lui restava. Nessuno dei due sbagliava, preso da solo.

**Cosa è cambiato.** Un modello che sta uscendo si lascia uscire. Dopo la correzione ne sono passate quattro su quattro.

> **Se due programmi gestiscono la stessa cosa, prima o poi si annullano a vicenda.** Uno solo deve decidere.

## 5. Il morto che teneva il posto

**Cosa è successo.** Un programma aveva il turno da 47 minuti, e la scheda era allo zero per cento. Dietro c'era un'altra sua richiesta, che non poteva partire.

**Perché.** Era stato riavviato a metà lavoro, e nessuno aveva restituito il suo turno. La Centralina, per regola, non toglie il turno a chi forse sta lavorando.

**Cosa è cambiato.** Il tasto «Libera il turno». Chiede conferma, lo decide una persona, e il programma viene avvisato.

> **Ogni cosa che si prende deve potersi restituire anche se chi l'ha presa è caduto.**

## 6. Lo stop che non fermava

**Cosa è successo.** Lancio un comando per aggiornare un motore, cambio idea, lo fermo da tastiera con Ctrl+C. Niente. Resta appeso, e la sua richiesta resta in fila finché non la tolgo a mano.

**Perché.** Era stato provato ventuno volte, sempre facendolo finire. Interrompendolo, mai.

**Cosa è cambiato.** Adesso, se non ha ancora toccato niente, esce subito. Se è a metà, finisce oppure rimette com'era. Prima di fidarmi è stato interrotto ottocento volte a caso, su un motore finto.

> **Prova anche a interrompere, non solo ad arrivare in fondo.** Da allora è una regola per ogni comando che cambia qualcosa.

## 7. Tolto, e tornato

**Cosa è successo.** Premevo «Togli» su una richiesta in fila. Spariva. Dopo 2,7 secondi era di nuovo lì. Fino a tre volte.

**Perché.** Il programma che l'aveva mandata vedeva la sua richiesta sparire, pensava a un intoppo, e la rimandava. Faceva il suo dovere.

**Cosa è cambiato.** La risposta adesso è diversa: non «è andata male», ma «l'ha tolta una persona». E lui non insiste.

> **«Annullato» e «fallito» sono due cose diverse.** Se le dici con la stessa parola, il programma insiste.

## 8. Tutto verde, e la pagina rotta

**Cosa è successo.** Grafica nuova, due controlli separati, tutti e due verdi. La chat apre la pagina, e sotto i grafici i nomi sono enormi, bianchi e attaccati.

**Perché.** Due motivi insieme. I controlli contavano i tasti, le icone e i colori: nessuno guardava le scritte. E l'ultima modifica, quella sbagliata, era arrivata **dopo** i controlli.

**Cosa è cambiato.** Due controlli nuovi, che guardano le scritte. E le pagine si guardano sempre anche con gli occhi.

> **Un controllo vede solo quello che gli hai detto di guardare.** E dopo l'ultima modifica si ricontrolla, anche se è piccola.

## Il filo comune

Rileggendoli, una cosa si ripete. Quasi mai c'era un pezzo rotto. C'erano due pezzi giusti che non si parlavano, o un pezzo che non sapeva di dover dire qualcosa.

Per questo la Centralina è fatta così: una sola decide, e scrive sempre il perché.

---

[← 15. La notte: il Postino e le due AI](15-la-notte.md) · [Indice](../README.md#indice) · [17. Con cosa funziona, e cosa manca →](17-con-cosa-funziona.md)

*Nelle foto e negli esempi i dati sono inventati: programmi, modelli, chat, mattoni, pezzi del PC, ore, numeri e voti. Il codice non è pubblico. Una parola che non conosci? Sono spiegate [qui](01-il-problema.md#le-parole).*
