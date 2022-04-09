# Nota

Questa guida è basata sulla versione originale scritta da [Qqwy](https://github.com/Qqwy) e dalla [community](https://docs.google.com/document/d/1O5R23P03Kn79gBLANXiR97yFaTisA7LwT17SApuKd64/edit) di Inscryption. Adattata per [Sabaku no Sutorrimaa](https://www.twitch.tv/sabaku_no_sutoriimaa).

# Curiosità

## Cosa si nasconde alle coordinate GPS?

`49.301911N, 123.141549W`

Due persone, conosciute come Nutsfornuts e MemesPraysnek nel Discord di Inscryption, si sono recati alle coordinate (Stanley Park, vicino Vancouver, Canada) mentre erano in chat vocale su [Discord](https://twitter.com/DMullinsGames/status/1451226445313810433). Tuttavia le batterie dei loro telefoni si stavano scaricando, quindi si sono diretti verso la città alla ricerca di una power bank.

Daniel Mullins, il creatore del gioco, e l'attore Kevin Saxby (Luke Carder) hanno quindi deciso di incontrare Nutsfornuts e MemesPraysnek per aiutarli a trovare le cordinate precise. I quattro si sono quindi diretti alle coordinate nel parco: https://clips.twitch.tv/ArbitraryHotCockroachPicoMause-w4I4hGivhsCmFXUM.

Il video completo per chi fosse interessato: [da 1:02:05](https://drive.google.com/file/d/1b2K0tryq31BJSsAn0SaFeA-i7nCUxyc4/view).

Ora, sappiamo che le persone che dissotterrano il floppy vengono uccise, quindi hanno organizzato questa scenetta durante l'incontro. Nutsfornuts e MemesPraysnek hanno infine ricevuto il floppy da Daniel. Per la precisione, due floppy, uno rosso che era stato usato durante le riprese del gioco e che era stato nel fango per mesi, risultato poi vuoto, e uno nero, contenente un segreto.

I dischi sono stati letti in streaming. Purtroppo il video non è più disponile, ma all'interno del floppy nero, c'era un singolo file di testo chiamato `file` su cui scritto `thisguymoaned`.

La comunità era già a conoscenza del fatto che l'utente Reddit "ThisGuyMoaned" fosse in realtà gestito da Daniel Mullins. Lo scopo di questo account era dare la soluzione a un'enigma per il proseguimento dell'ARG. L'account oggi risulta cancellato, ma in ogni caso la comunità aveva già risolto autonomamente l'enigna in questione.

## Canale YouTube

![](https://github.com/Khanattila/inscryption-secrets-hints/blob/main/images/youtube.png)

- Il canale Lucky Carder è stato creato per un Discord ARG prima del rilascio del gioco.
- Non è canonico.
- L'ARG ha rivelato uno dei trailer del gioco dicendo che la data di uscita sarebbe stata annunciata presto.
- Questo ARG è stato creato da Secundus#0616 e MrInvizible#8900.

# Voglio sbloccare i DATI_VECCHI

Da dove iniziare? Hai già trovato l'indizio fondamentale (penultimo video ERROR nella terza e ultima serie di video se vuoi farli rivedere):  `MYCOLOG1ST12|P3RH4PS??|BL00D$L3TT3R80X`.

<details>
<summary>
Immagine del post-it
</summary>

![](https://lh3.googleusercontent.com/_5IHhV8XpNJAap_cbr6ckLWNNWsPsaFUHvu2XGCt-fF5j4Gyj95YY5ludpwDk5GU2Ok6WsXVwt_UMRLY4MXXTmhYfCtkONOHj2D01AUfLNcLD3o07GJdNUihf-BZT8zZdZqbQaNs=s1600)

</details>

## Il primo indizio

L'indizio è una cifra, che nel linguaggio più tecnico indica un metodo di crittografia o decrittografia, in parole più semplici, dobbiamo decodificare un file piuttosto che mettere una password. 

Questo formato di cifra è noto dai precedenti giochi realizzati da Daniel Mullins. Significa che le parti divise da `|`, come facilmente intuibile, sono indizi separati che portano a tre diverse risposte, che, una volta combinate, danno la risposta completa.

Quindi ci sono tre sottoindizi:
- `MYCOLOG1ST12`
- `P3RH4PS??`
- `BL00D$L3TT3R80X`

## Va bene, ma dov'è il "lucchetto"?

Questa è assai difficile da capire senza un minimo di esperienza nel mondo dell'informatica, quindi esplicito subito il suggerimento principale. `Ctrl + C` è una scorciatoia classica in una console di comando per interrompere l'attività corrente e ridare il controllo all'utente. 

<details>
<summary>
Soluzione
</summary>

Il posto per farlo è subito dopo aver avviato una Nuova partita, ma prima che venga caricata completamente la grafica. Viene infatti visualizzato un prompt dei comandi durante il caricamento. Riassumendo, `Ctrl + C` mentre inizia l'Atto 2.
</details>

## Come interagisco con la CLI?

<details>
<summary>
Suggerimenti
</summary>

Una lista parziale dei comandi è la seguente: 

- scrivi `help` per avere la lista dei comandi disponibili, tieni presente che sono tutti case-sensitive (distingue tra minuscole e maiuscole);
- `ls` per avere la lista di file correnti nella cartella;
- `cd [folder]` per cambiare cartella (es. `cd NomeDellaCartella`);
- `open [file]` per aprire un file (es. `open NomeDelFile`);
- `rm [file]` per rimuovere un file (es. `rm NomeDelFile').
</details>

<details>
<summary>
Soluzione
</summary>

Il testo crittografato è `OLD_DATA/log.txt`

Puoi tentare la decrittazione digitando `decode log.txt` seguito dalla tua ipotesi attuale su quale dovrebbe essere la chiave di decrittazione. Successivamente, digita `save log.txt` per salvare nuovamente il testo decodificato nel file.
</details>

## Indizio 1.1

`MYCOLOG1ST12`.

Già risolto, lo riassumo per la chat.

Interagendo assai con i Micologi durante l'Atto 2 del gioco, ti daranno una chiave 3D da usare nell'Atto 3. La posizione in cui usare la loro chiave nell'Atto 3 è circa in basso a destra, posizione corrispondente sulla mappa alla loro capanna nell'Atto 2. Durante la battaglia contro di loro nell'Atto 3, genereranno un mostro il cui nome è molto strano: `9182344890109280129`. L'indizio ci dice che abbiamo bisogno solo dei primi 12 caratteri dal nome della creatura, quindi: `918234489010`.

<details>
<summary>
Foto
</summary>

![](https://lh3.googleusercontent.com/QGgqyd5AmRQsqXB7McYPBNqaHqdTPrw1wkWiNH0wB3s8JbGrGrlTevF0mhZwhgvPQLzHAp9PsQMQ5o9UmlGPRf437o5IlmXu11t6gWJ35L_3Rb7ACBnqsEp4FyRwR8wTkte1YcRF=s1600)
</details>

## Indizio 1.2

`P3RHAPS`.

Non lo hai risolto, ma come suggerimento di partenza ti dico di guardare attentamente i crediti del gioco. 

<details>
<summary>
Suggerimento 1
</summary>

Nel precedente gioco di Daniel Mullins, Pony Island, c'era un easter egg noto come "A Beeper, Perhaps??"
</details>

<details>
<summary>
Suggerimento 2
</summary>
Da The Hex (altro gioco di Daniel Mullins), sappiamo che Lou Natas è il nome del CEO di GameFuna.
</details>

<details>
<summary>
Suggerimento 3
</summary>
Guarda attentamente i collegamenti alle risorse nei crediti.
</details>

<details>
<summary>
Soluzione
</summary>

![](https://lh3.googleusercontent.com/ElNzIA1TCXnu-ZUM8uth3FFwVz7FIzi0VfaU_UvpKvhgS3YbL4TlmRB6ojM1cmvSBeCPV5aCpdltKMYLlAg2R3pxE-McevDJaxOI6ialqHrzumU5U8JK-WCRjY7YOSGaaDw3eC-2=s1600)

All'interno del collegamento è possibile visualizzare una stringa di numeri dopo il nome dell'asset e prima di "??". Il numero di caratteri è uguale al numero di caratteri dell'indizio. Quindi la seconda parte del codice è `8339344??`.

</details>

## Indizio 1.3

`BL00D$L3TT3R80X`.

Non lo hai risolto, ma in realtà ci sei andato più vicino di quanto tu creda. Ovviamente l'indizio si legge `Blood Letterbox`.

<details>
<summary>
Suggerimento
</summary>

Prova a visitare il Signore delle ossa nell'Atto 3.
</details>

<details>
<summary>
Soluzione
</summary>

![](https://lh3.googleusercontent.com/yljkM8GiKCiPn29kOz3ibgVJZHxKgMGSd7ZFQ7BxBDaFAkSfIIfun0lnVHq8hdyy5ZvamJxU2dO5ADzt6A7q_kD4Gce9yFMMI3mi4CnK7zLmvRzgoRKgm-9o8uJEDe3nP9OHQI9N=s1600)

Visitarlo nell'Atto 2 ti darà una chiave per l'Atto 3. Quando vai da lui nell'Atto 3, verrà mostrato un messaggio speciale se hai lo schermo in formato letterbox (4:3): `8043!$702D!!$666 `

(oppure: `Bone !$ Lord!!$ 666` in l33t)
</details>

## Inserire l'Indizio 1

<details>
<summary>
Soluzione
</summary>

La prima cifra è `918234489010|8339344??|8043!$702D!!$666`. Inserendola quando si decodifica `log.txt`, il testo cambierà nel seguente:

![](https://lh5.googleusercontent.com/QKnz7xBMgggmUcJGJt-S27Is2DhpDwz6wEMn08AnJWBYu_mcckZ_mkT88X_F3WTivFUnN3Web9FPdyh9O10GpNHwQ_3bb31QJYvpBsB298K9y0-mq1CSCxxP9wnHIQ3Gz2Pmj9xh=s1600)

> [1c] Yeah, it did. Poor old Barry Wilkinson (a.k.a. Big <SE:167B> Ear) was imprisoned literally hours after these words were written to the<P:TRU|23K> disk. He did eventually get back to the states but I have not had any luck conta<2F!00R|ARCH>cting him... There are actually a shit ton of Barry Wilkinsons! And it might not even be his real name...

> [2c] Eureka! That explains so much actually. I could not figure out why this disk would be tossed into a crate with a bunch of blan<IV$NE>k ones. Barry's plan to smuggle it out this way seems contrived at best, but I can't imagine the pressure he was under over there.``

> [3c] Indeed, Barry, indeed.

> [4c] Fuck you too Mr. Kaminski! They never told us that.

> [5c] Yes, he is equally an<W#GAME?>gry in person.

Si noti che la parte sopra è ancora testo cifrato illeggibile, ma ci sono nuovi indizi tra i `<` and `>`! 
Mettendo tutto insieme otteniamo: `SE:167BP:TRU|23K2F!00R|ARCHIV$NEW#GAME?`

</details>

## Indizio 2.1

<details>
<summary>
La cifra
</summary>

`SE:167BP:TRU`.
</details>

<details>
<summary>
Suggerimento 1
</summary>

Queste lettere in realtà, sono molte abbreviazioni. Può essere interpretato come `SE:167 BP:true`.
</details>

<details>
<summary>
Suggerimento 2
</summary>

`SE` sta per "Story Evenst" e `BP` per "Bonelord Puzzle".
</details>

<details>
<summary>
Suggerimento 3
</summary>

Cambia qualcosa nel gioco se modifichi il tuo file `SaveFile.gwsave` (nella cartella di installazione).
</details>

<details>
<summary>
Soluzione
</summary>

Devi essere nell'Atto 1. Apri il tuo `SaveFile.gwsave` (C:\Program Files (x86)\Steam\steamapps\common\Inscryption
) e aggiungi "167" all'elenco $rcontent sotto "storyEvents" (assicurati che ci sia una virgola tra esso e il numero che successivo e di incrementare "$rlength" di 1).

![](https://github.com/Khanattila/inscryption-secrets-hints/blob/main/images/saveFile.png)

Come detto, `BP` si riferisce al "Bonelord Puzzle" e deve essere attivo, ossia deve essere visibile nella stanza. Si può modificare il file di salvataggio per farlo apparire.

![](https://github.com/Khanattila/inscryption-secrets-hints/blob/main/images/bonelordPuzzleActive.png)

Cliccando sul teschio molte volte, apparirà il seguente messaggio: `IAMLRNED2MCH`.

![](https://github.com/Khanattila/inscryption-secrets-hints/blob/main/images/bonelordPuzzle.png)
</details>

## Indizio 2.2

<details>
<summary>
La cifra
</summary>

`23K2F!00R`.
</details>

<details>
<summary>
Suggerimento 1
</summary>

Leggi l'indizio come due parti separate: `23K2` e `F!OOR`, e guarda nuovamente i video di Luke.
</details>

<details>
<summary>
Suggerimento 2
</summary>

Il Karnöffel è il più antico gioco di carte europeo identificabile nella storia delle carte da gioco, con una tradizione che continua fino ai giorni nostri.
</details>

<details>
<summary>
Suggerimento 3
</summary>
Lista delle carte nell'atto 1:

- https://cards.vladde.me/downloads/2022-01-07/en.pdf
- https://cards.vladde.me/downloads/2022-01-07/it.pdf
 
Ogni lettera si riferisce a qualcosa di preciso:
- Il "2" nel Karnöffel si riferisce alla carta Deuce.
- Il "3" si riferisce al triplo attacco.
- La "k" si riferisce a una carta con "king" ("re") nel nome.
</details>

<details>
<summary>
Soluzione
</summary>

Devi giocare le seguenti carte nell'ordine indicato:

![](https://lh3.googleusercontent.com/FmTYN8zXzZLuXRVNE7GEiDiZbF_Wt-bE190W1RNtHNoZi0ByKSECHVD685LeOcrg4MLmmZrN1Te-Gg9puqBKnWMQ6IPd6H5k8F2gekoyvYe9OyEImU4ei1gtr9vlp5CkQg)

Questo ci dà `STOP`, la prima parte del codice.
</details>

<details>
<summary>
Suggerimento 4
</summary>

Nello stesso video, si vede anche un altro post-it
</details>

<details>
<summary>
Suggerimento 5
</summary>

`F!00R` può essere invertito. Nel video di cui sopra, c'era una nota adesiva con `M!RROR RORR!M`.
</details>

<details>
<summary>
Suggerimento 6
</summary>

Leggi qualcosa sia su un "pavimento" (floor) che su un "tetto" (roof). Guarda nell'atto 2.
</details>

<details>
<summary>
Soluzione
</summary>

Guardando la casa del Leshy nell'Atto 2, puoi vedere il codice di sicurezza e i buchi sul tetto della baracca. Utilizzando il numero di fori come numeri, si può creare il codice '27341'.

![](https://lh4.googleusercontent.com/r6qu0kbd0Mwqz_BEyz_S4efsUZVKKcF8WXPuazwH6zofSl_cb7Fq1gn0RRdBnU1WeF0MiiOY-bv3Su4sgL8Owbt3v3Z48UJSNFPcIGFlLHvVRDWJUhk9G0pDDbv7T-JCZukC-32b=s1600)

La  seconda parte completa è invece `STOP27341`.

In realtà, la vera soluzione all'enigma non è quella che ho riportato. Infatti, è stato scoperto che la vera risposta era nascosta negli asset dei file di gioco per le trame del pavimento e che i buchi nel tetto di Leshy erano solo una coincidenza.

</details>

## Indizio 2.3

<details>
<summary>
La cifra
</summary>

`ARCHIV$NEW#GAME?`.
</details>

<details>
<summary>
Suggerimento 1
</summary>

Anche questo è diviso in due parti separate da `$`.
</details>

<details>
<summary>
Suggerimento 2
</summary>

Ti ricordi l'Archivista? Ascolta attentamente la sua musica.
</details>

<details>
<summary>
Suggerimento 3
</summary>

Spero che tu sia in grado di decodificare il codice morse: `-... .. --. . .- .-.`
</details>

<details>
<summary>
Soluzione
</summary>

Il codice Morse si traduce in 'BIGEAR'. Si riferisce a Reginald/Barry, ma è anche la prima parte della soluzione.
</details>

<details>
<summary>
Suggerimento 4
</summary>

C'è un altro posto dove usare le tue abilità di traduzione del codice Morse. 
</details>

<details>
<summary>
Suggerimento 5
</summary>

Stavolta il codice Morse è correlato allo sfarfallio della luce.
</details>

<details>
<summary>
Suggerimento 6
</summary>

Il pulsante "Nuova Partita" nell'Atto 3. Notare che nell'Atto 1 lampeggia in modo irregolare.
</details>

<details>
<summary>
Soluzione
</summary>

Il codice Morse si traduce in "NOCHANCE". Riutilizziamo '#' per gli spazi, quindi il codice finale è `BIGEAR$NO#CHANCE`
</details>

## Inserire l'Indizio 2

<details>
<summary>
Soluzione
</summary>

Seconda cifra: `IAMLRNED2MCH|STOP27341|BIGEAR$NO#CHANCE`

Per usarla, devi:

- entrare nuovamente nella CLI;
- `decode log.txt` con la prima cifra;
- `save log.txt`;
- `decode log.txt` con la seconda cifra.

Testo risultante:

![](https://lh4.googleusercontent.com/nj16Uj11iipUXVliB7JngdkP457uFu_jUOl9hJZMPcF5YlhCYbYig1GffAlX-84Bz4PJiqkEVKmWPR4aHTGHZIUHbHROUpn4xtALkIM5wO3FkLA4_MPZXg0ck9XPzgiDBjWKTifq=s1600)

È scritto in polacco, ma ecco la traduzione in inglese: 

> [1b] I couldn't crack that encryption.<BCK2B3> I shouldn't even be, but what can I do to kill the fucking time?
>
> [2b] Fucking idiot. The fate of the WORLD if you consider the far-reaching effects... and throw it into a chest with lots of identical disks? Now we have to kiss these fucking Russians' shoes or risk <GNN!NG|MA> the worst fucking fate. I certainly have better things to do than read and reread this top-secret disc. But <NATEE##|B1> no, the fucking idiots at GameFun have to finish their game. IT'S A FUCKING <RCHK1N$> COVER, PEOPLE! [4c] Nobody will play it. 
Just give me a clone of the Super Weasel Kid so I can print it out so I don't get a knock on my door at eleven o'clock <$56-57M> by an 8-foot Russian. [5c]

Nuovo testo tra `<` e `>`: `BCK2B3GNN!NG|MANATEE##|B1RCHK1N$$56-57M`. Ecco il terzo indizio.
</details>

## Indizio 3.1

<details>
<summary>
La cifra
</summary>

`BCK2B3GNN!NG`
</details>

<details>
<summary>
Suggerimento 1
</summary>

Potresti voler sapere che Inscryption è basato su un gioco per Ludum Dare 43 chiamato [Sacrifices Must Be Made](https://dmullinsgames.itch.io/sacrifices-must-be-made).
</details>

<details>
<summary>
Suggerimento 2
</summary>

C'è una differenza tra la versione originale di SMBM e la versione post-LD. Assicurati di giocare la versione originale (senza varie bug fixes). La versione originale del gioco LD cerca un file `cipher.cipher` se lo finisci. La versione corretto non lo fa. Quale cifra inserire?
</details>

<details>
<summary>
Suggerimento 3
</summary>

Usa la cifra ottenuta dall'indizio 2: `IAMLRNED2MCH|STOP27341|BIGEAR$NO#CHANCE`.
</details>

<details>
<summary>
Soluzione
</summary>

In questo modo completando il gioco, si avrà il seguente messaggio.

![](https://lh4.googleusercontent.com/rt9ro9tL_SjDbi7JnpWceNsZ-JRkIcjOXp4WGXdySO9tjnllY8K7KT2CFvStJK2lvL6OnvVLAS2ML5ILXGSyJFaVLsRsPXy4zWj15-rO7S9BfOHQr-cPcR5tUPpGII72d-tfhaMF=s1600)

`WHTL!ESAHEAD`. 'What lies ahead' in l33t.

</details>

## Indizio 3.2

<details>
<summary>
La cifra
</summary>

`MANATEE##`
</details>

<details>
<summary>
Suggerimento 1
</summary>

Un [lamantino](https://it.wikipedia.org/wiki/Trichechus) (manatee) è un animale acquatico.
</details>

<details>
<summary>
Suggerimento 2
</summary>

Esiste una carta che ha un riferimento all'acqua da qualche parte.
</details>

<details>
<summary>
Suggerimento 3
</summary>

![](https://lh4.googleusercontent.com/k1mo-ZsrxI0FQwAAtMd4P6jiz9Wa-T4WA_AGyRwa6l4dFPB76FI_d017efvjBMz4_NL9D1tFLW7GmEfQV_8VdeqNmA57GjNQpybeW6WJgzzyeQrDuObnPxsBuGjgydUMNBqAA9Rw=s1600)

Forse qualcosa di questi "Aqua Romans" può essere trovato altrove?
</details>

<details>
<summary>
Soluzione
</summary>

È saltato fuori che Aqua Romans è un gioco di carte (stile "Smash-up") che Daniel Mullins ha realizzato molti anni fa.

- https://imgur.com/a/2FCuD
- https://www.reddit.com/r/smashup/comments/7gb5c7/id_like_to_share_my_first_custom_faction_the_aqua/
- https://boardgamegeek.com/thread/1892657/article/27571251#27571251

La soluzione è `ANTONY###`, chiaro riferimento alla carta "Manatee Antony".

![](https://lh4.googleusercontent.com/GlBkmKaVcWLMBeLsLKgcnfQlsN0n7CwvtJOaDFhQvQT65rMvfchOXOUYk-_b7eIaRtb_ReXELhFWiK4tq0DKJn1aKoCHSCSzLE_8ytj6J9vT3J7sUTVhmwmP20MsCMOwHQ5oZmA4=s1600)

</details>

## Indizio 3.3

<details>
<summary>
La cifra
</summary>

`B1RCHK1N$$56-57M`
</details>

<details>
<summary>
Suggerimento 1
</summary>
Nuovamente un indizio separato in due parti da `$$`.
</details>

<details>
<summary>
Suggerimento 2
</summary>
We have seen the Birchkin elsewhere in the game.
</details>

<details>
<summary>
Suggerimento 3
</summary>

The Birchkin is shown in the first of Luke's videos

![](https://lh3.googleusercontent.com/jjWpgI2DIcqHC9BGPM0RUKzX6Y4lcBO1NpSeRoP8D7qwD9Rn604IJJ0kaSxJ6BdBEjgwqgf2HgX1W872kmbBmfqkEvQ62p1v7Xo6osj3n9LSFa_VRo5oWMiwAwpwRxsV321xJYgT=s1600)

Try looking also for the Birchkin in the extended Daniel Mullins universe.

</details>

<details>
<summary>
Suggerimento 4
</summary>
The Birchkin was featured in an earlier never-released game called 'Catch Monsters'.
</details>

<details>
<summary>
Soluzione
</summary>
The Birchkin is the only monster with the 'Pacifism' ability.

![](https://lh4.googleusercontent.com/wB6LQUi5MjTJqrdXtV_upEBejUSDYjVMLJUn2e-Zj7SbteAfA8AJGvx1TZkkLracFSQnvFbqeD3hBcinTEVx8ve0fhUIL8KT4FU7qMxEBTQGtw_IYbC4CwGpZX61SzgfJelHTHNn=s1600)

`PACIFISM` is thus the first Indizio.

</details>

<details>
<summary>
Suggerimento 4
</summary>

`56-57M` refers to another game which Daniel Mullins made (free to play).
</details>

<details>
<summary>
Suggerimento 5
</summary>

The game is `Beneath the Surface`
</details>

<details>
<summary>
Suggerimento 6
</summary>
Try fishing between 56 and 57 meters deep.
</details>

<details>
<summary>
Suggerimento 7
</summary>
There is a chance of finding an old disk there. It prints as

`OjiiJz2XaVLh3KW/Kt9KDUzqamfn6nfo7pGnxOv7VRL/VN7V7`

How to decrypt it?

</details>

<details>
<summary>
Suggerimento 8
</summary>

This game looks for a `cipher.cipher` file to be placed in the same directory as the game itself.
_(We know this from other Daniel Mullins games which do the same)_

Which cypher to use?

</details>

<details>
<summary>
Suggerimento 9
</summary>

Using the first cypher, `918234489010|8339344??|8043!$702D!!$666`, the message seen when fishing up the old disk is decrypted.
it is shown as:

```
Wh0 kn0ws wh4t secrets 4re inscr!b3d upon it?
```

How can we put this in the final cipher?

</details>

<details>
<summary>
Risposta
</summary>

We need the non-letters from the Risposta to ensure the cipher has the proper length.  
Thus  
`Wh0 kn0ws wh4t secrets 4re inscr!b3d upon it?`  
turns into  
`0044!3`

</details>

## Inserire l'indizio 3

<details>
<summary>
Soluzione
</summary>

Third cypher: `WHTL!ESAHEAD|ANTONY###|PACIFISM$$0044!3`

Adding this into `log.txt` decrypts the final part:

![](https://lh5.googleusercontent.com/zW4eKlVpNo2pXgagkystXVhLOlwSoMS46aOYjhOy0HPi8L6yDZn8Fuy_yA1GoEKI-OcAQYCvAWNSsELJYZTIJQtDk-8lH1QsTA8kSXbQwQvNQtwzDwNWuCQ9Vk6XY6iclbp3E-q9=s1600)

> [1a] This is it. This transcribed journal page reveals the very location of Herr Hitler's rotting corpse and, more importantly, the precisely ordered deck of cards in his jacket pocket (The Karnoffel Code). I cracked the encryption last night. My situation here in the USSR is delicate, but I believe this intelligence warrants an action that may blow my cover. [1c] I am now prepared to smuggle the disk out of Moscow to West Berlin, then on <DATA CORRUPTED. FOR ANY QUALITY CONCERNS PLEASE CONTACT KAMINSKI DATA STORAGE MFG. https://www.|kaminskim|fg.com/orderform> Boston. The disk is carefully concealed among many blank ones. [2b] [2c] I believe his plan will work. And if it does not? Better to lose this old data than allow the Soviets an opportunity to use it.
>
> [2a] How fitting. [3c]

To read everything in chronological order, use the text snippets with the right numbering between the `[..]` at the appropriate places.

---

But there is a new Indizio between the `<` and `>`! It seems to be an URL!

</details>

## Indizio 4

<details>
<summary>
La cifra
</summary>

`https://www.|kaminskim|fg.com/orderform`
</details>

<details>
<summary>
Suggerimento 1
</summary>

You can go to https://www.kaminskimfg.com/orderform

_NOTE: This used to show a form. But after many people entered it, it was replaced by a 'wait for your orders' page._

<details>
<summary>
Before and after
</summary>

Original:

![](https://lh3.googleusercontent.com/rdrcLOOAntnyt5lKViZl8IsFEfjN2x_48cHKeZuoPYanLyusYF-eo8vXuZIze636ccGoTZ1DOHl5dsLa8wVd0NAzASaS087QdOY_aMQTURE3jS3A5VgDAca-RS7dQQv5_6yS4bg7=s1600)

Current:

![](https://lh6.googleusercontent.com/81_iK_zZSRrxQtPguh0ADHCF3Mvwqk3CzDZv_SOZd9tZ-gUsyWFVlngFJvFSeZOUWdDsjs-_BDkb_hgmmmRSMa8hvt3vqt_GiYzjubhfh_nfZHGDHpuC3A3h9FaBNQ9oX7p2svuA=s1600)

</details>
</details>

<details>
<summary>
Risposta
</summary>

Presumably entering your mailing address was the Risposta to this Indizio, though I'm not sure if that's confirmed. Either way, multiple people received something in the mail and those items will be discussed below, using [DaBigKahuna's Big Ol' Catch-Me-Up Inscryption Guide(Secret Ending Hunt)](https://docs.google.com/document/u/2/d/e/2PACX-1vTXY6k5k-6p_kjjI_scaBtAjn495e9HqOz8vl95YSBdycjcfU1TUjjT6uWv5b-1R0xvC1SZxGV99Qt7/pub) as reference.

</details>

## Indizio finale

<details>
<summary>
La cifra
</summary>

Kaminski Backup Disks were received by multiple individuals, presumably people that entered their information in the form of the Kaminski site. They are listed below in the order they were received in the mail.

</details>

<details>
<summary>
Disk 1
</summary>

The first Kaminski disk arrived and progress opening it was [livestreamed](https://www.google.com/url?q=https://www.twitch.tv/videos/1189224338&sa=D&source=editors&ust=1639707838422000&usg=AOvVaw0TDOYrjuHa9VsA3ZcZ1riy).

<details>
<summary>
Images
</summary>

![](https://lh3.googleusercontent.com/oYDW2jYSOuck2vnOaZdqrLa9SQ5b7Oo2h0FjIxvY-beDcc7SFyGL8WCguR0s17hnZ83BA2s7f_cjVmU6LIqBdH49WQ0FSb1CrPJrAgwSNOgTsIgY83WufTpUPI3Y3icozw)

![](https://lh4.googleusercontent.com/SUkkKU8KlYrwg2oENSTwH3v4pvFLh3Ncz1n7yvqIiWkbMnRX8rKxbYIXXkrqr89Mf65193prQaddMz79pO4A7Y00aXf9jJ5F7fft3mHz0fDe1Ha0rXpLQmzu7QVv520S4A)

</details>

The floppy disk contained a single file, with the filename `backup_#2#.txt`

Contents:

    ####QZ6h###


    |PLAYING##|


    ##e E##

Due to the filename and contents replaced with `#` signs, it was assumed that there were two other floppy disks with the remaining contents.

It was also assumed that the first line might refer to a YouTube video ID, the second line is the middle part of another three part cypher due to the pipes, and the last line stands for `the End

Even though this was only a third of the Risposta, people were able to put together the fourth and final cypher by coming up with possible solutions that would fit with both `|PLAYING##|` and the assumed `the End`. The Risposta is shown below.

</details>

<details>
<summary>
Disk 2
</summary>

The floppy disk contained a single file, with the filename `backup_##3.txt`

Contents:

    ########TS0


    |NSCRYPTIONFRIEND


    ### #nd

The package was addressed to Luke Carder.

<details>
<summary>
Images
</summary>

![](https://lh5.googleusercontent.com/yg42LNh3VEe0Dnbe4bW8SLqP82pgrgwYItk9TdiQ4PYENTN2V4DRXreH8D1HQSrBTU0EDyOYpuq4POFqhlgLiVGH_bkRrg4zxlFrO7xcBtxo9L62f4kpZ_bwpAPiwlJTsg)

</details>
</details>

<details>
<summary>
Disk 3
</summary>

The floppy disk contained a single file, with the filename `backup_1##.txt`

Contents:

    e-Fu#######


    THANKYOUFOR#||


    Th# ###

<details>
<summary>
Images
</summary>

![](https://lh3.googleusercontent.com/cKZFiemAdbq2c_HlX6vpsaEr9Ls9SNPNn5Dgfp3uWfT1JEOb0JMHDVpwoMf8d8ZGsM_Yl2yBi8hk5RUjLAUgZFP4Ktdc2UFh9soqPFB3Tt2anx9sOMewZfFfibWKdrj1OQ)

</details>
</details>

<details>
<summary>
Risposta
</summary>

The complete contents of all three disks:

    e-FuQZ6hTS0

    THANKYOUFOR#|PLAYING##|NSCRYPTIONFRIEND

    The End

<details>
<summary>
The Final Cypher
</summary>

Final cypher: `THANKYOUFOR#|PLAYING##|NSCRYPTIONFRIEND`

As before, decode and save `log.txt` using the first three cyphers if you haven't already, and then decode with the final cypher.

The final part of `log.txt` is shown here, in Russian:
![](https://lh6.googleusercontent.com/E5irbGya3vX0wFDnobGU3hqEVaDUmN5L3uqKxSH2EhtoD-2oDHoNpEd14-PzEDUei2iy1dTVmGLV9ZldXFUzaCFH5PJ-SwwDFrz3gav7A7dAwODoxSIVSk42PURPh9-l-w)

<details>
<summary>
The translated Russian
</summary>

April 30th, 1945

TOP SECRET INFORMATION

Me and my comrade Maxim took photographs of the corpse and buried it at the drop-off spot at \<DATA CORRUPTED. FOR ANY QUALITY CONCERNS PLEASE CONTACT KAMINSKI DATA STORAGE MFG.\> [1a].

We are currently awaiting further instructions in a local tavern, playing a lot of Durak accompanied with a few glasses of vodka[2a].

We are full and satisfied, yet we didn't say a word about the work we've done today. We feel like we're coming close to the End of such a long journey.[1b]

</details>

<details>
<summary>
Combining all logs using the [..] references
</summary>

April 30th, 1945

TOP SECRET INFORMATION

Me and my comrade Maxim took photographs of the corpse and buried it at the drop-off spot at \<DATA CORRUPTED. FOR ANY QUALITY CONCERNS PLEASE CONTACT KAMINSKI DATA STORAGE MFG.\> [1a].

- [1a] This is it. This transcribed journal page reveals the very location of Herr Hitler’s rotting corpse and, more importantly, the precious deck of cards in his jacket pocket (The Karnoffel Code). I cracked the encryption last night. My situation here in the USSR is delicate, but I believe this intelligence warrants an action that may blow my cover. [1c]
  - [1c] Yeah, it did. Poor old Barry Wilkinson (a.k.a. Big Ear) was imprisoned literally hours after these words were written to the disk. He did eventually get back to the states but I have not had any luck contacting him... There are actually a shit ton of Barry Wilkinsons! And it might not even be his real name. 
- [1a...] I am now prepared to smuggle the disk out of Moscow to West Berlin, then on <DATA CORRUPTED> Boston. The disk is carefully concealed among many blank ones. [2b][2c]
  - [2b] Fucking idiot. The fate of the WORLD if you consider the far-reaching effects... and throw it into a chest with lots of identical disks? Now we have to kiss these fucking Russians' shoes or risk the worst fucking fate. I certainly have better things to do than read and reread this top-secret disc. But no, the fucking idiots at GameFun have to finish their game. IT'S A FUCKING COVER, PEOPLE! [4c]
    - [4c] Fuck you too Mr. Kaminski! They never told us that.
  - [2b...] Nobody is playing this. Just give me a Super Weasel Kid clone so I can print it out so it doesn't knock on my door at eleven o'clock in the evening by an 8-foot Russian. [5c]
    - [5c] Yes, he is equally angry in person.
  - [2c] Eureka! That explains so much actually. I could not figure out why this disk would be tossed into a crate with a bunch of blank ones. Barry's plan to smuggle it out this way seems contrived at best, but I can't imagine the pressure he was under over there.
- [1a...] I believe this plan will work. And if it does not? Better to lose this old data than allow the Soviets an opportunity to use it.

We are currently awaiting further instructions in a local tavern, playing a lot of Durak accompanied with a few glasses of vodka[2a].

- [2a] How fitting. [3c]
  - [3c] Indeed, Barry, indeed.

We are full and satisfied, yet we didn't say a word about the work we've done today. We feel like we're coming close to the End of such a long journey.[1b]

- [1b] I couldn't crack that encryption. I shouldn't even be, but what can I do to kill the fucking time?

</details>
</details>

<details>
<summary>
The YouTube Video
</summary>

The first line on the disks was in fact a YouTube video, and it can be seen here:  
https://youtu.be/e-FuQZ6hTS0

PSA: The ‘Lucky Carder’ YouTube-channel (this one) is created and maintained by a group of moderators from the Daniel Mullins Discord server (together with Kevin Saxby, the actor playing Luke Carder).  It is not canon nor a part of this ARG, and Daniel Mullins is not involved in it.

</details>


And the final line, The End, signifies the ARG is now over.
</details>