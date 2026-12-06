# btrseal

Vault cifrati per singole directory su btrfs. Ogni vault ha la sua chiave, si
apre con una passphrase e si chiude da solo quando il computer va in
sospensione o quando esci dalla sessione. Un vault chiuso non lo legge
nessuno, nemmeno root.

*[English](README.md)*

> **Stato: in sviluppo.** Questo documento descrive la versione 1 come è stata progettata.

## Perché

La cifratura del disco (LUKS) protegge un computer spento. Una volta
sbloccato il disco, ogni file è leggibile da chi arriva al sistema acceso:
root, un malware che gira con il tuo utente, o chi prende in mano un
portatile in sospensione.

btrseal aggiunge un secondo livello per le directory che contano di più. Un
vault è una directory i cui file sono conservati cifrati con una chiave
propria. Lo apri quando ti serve; si chiude quando hai finito, quando il
computer va in sospensione o quando esci dalla sessione. Mentre è chiuso, il
suo contenuto è solo testo cifrato, e la chiave non è da nessuna parte sul
computer.

btrseal affianca LUKS, non lo sostituisce.

## Come funziona

- Un vault è un **subvolume btrfs**. Contiene i tuoi file cifrati, con i loro
  nomi veri, e un file di intestazione, `.btrseal`, con la chiave del vault
  avvolta dalla tua passphrase.
- `btrseal open` chiede la passphrase e avvia un piccolo demone che mostra i
  file decifrati **nello stesso percorso**, tramite FUSE. I programmi li usano
  come qualsiasi altro file.
- `btrseal close` toglie l'accesso subito, cancella le chiavi dalla memoria e
  lascia solo il testo cifrato.
- Nessun codice nel kernel. L'unico componente privilegiato è il
  `fusermount3` standard del sistema.

## Principi

- **Nessuna crittografia fatta in casa.** Solo primitive di libsodium. La
  suite predefinita usa XChaCha20-Poly1305 per i dati, Argon2id per la
  passphrase, HKDF-SHA256 per le sottochiavi e HMAC-SHA256 per
  l'autenticazione.
- **Tutto è autenticato.** Non esiste una modalità senza autenticazione,
  nemmeno di ripiego. Un dato alterato dà errore, mai un dato sbagliato.
- **Nel dubbio, rifiuta.** Un formato sconosciuto, una suite di cifratura
  sconosciuta o un vault modificato mentre era chiuso vengono rifiutati, non
  interpretati.
- **Crittografia sostituibile.** Tutta la crittografia passa da *suite*
  intercambiabili. Se un algoritmo un giorno venisse violato, una suite nuova
  lo sostituisce senza toccare il resto del programma (vedi
  [Cambiare la cifratura](#cambiare-la-cifratura)).
- **Le chiavi restano solo in memoria.** Il demone tiene le chiavi in memoria
  bloccata, non può essere tracciato né scaricato in un core dump, e non
  scrive mai testo in chiaro su disco.
- **Privilegi minimi.** btrseal gira con il tuo utente.
- **Solo btrfs, per scelta.** btrseal usa le caratteristiche di btrfs per
  proteggere meglio i vault: ogni vault è un subvolume, in sola lettura
  mentre è chiuso, e la contabilità interna di btrfs rivela ogni modifica
  fatta nel frattempo.

## Cosa protegge e cosa no

**Protetto**
- **Il contenuto di un vault chiuso**, contro chiunque, root compreso: la
  chiave non è sul computer finché non digiti la passphrase.
- **Le alterazioni del contenuto dei file.** Ogni blocco da 64 KiB di ogni
  file è autenticato e legato al suo file e alla sua posizione. Blocchi
  modificati, scambiati o troncati danno un errore di I/O (`EIO`) alla
  lettura.
- **Ogni modifica fatta mentre il vault era chiuso**: file modificati,
  aggiunti, cancellati, rinominati o rimessi a una versione vecchia, oppure
  l'intero vault sostituito. btrfs registra ogni modifica a un subvolume;
  btrseal ne annota lo stato quando chiude il vault e lo confronta quando lo
  riapri. Se non coincide, rifiuta di aprire e te lo dice.
- **Un vault aperto, contro gli altri utenti.** Solo il tuo account può
  accedere ai file decifrati.

**Non protetto**
- **Nomi, struttura delle directory, dimensioni approssimate e date**
  restano visibili, per scelta. Non mettere segreti nei nomi dei file.
- **Un account o un sistema compromesso.** Chi controlla il tuo account, o
  root, mentre il vault è chiuso può aspettare che tu digiti la passphrase la
  volta successiva (con un keylogger o un programma modificato). btrseal
  protegge i dati a riposo, non un computer già compromesso.
- **Un vault aperto, contro root o contro i tuoi stessi processi.** Mentre un
  vault è aperto, root può leggere la memoria del demone, e qualsiasi
  programma che gira con il tuo utente può leggere i file.
- **Root che scrive direttamente sul disco** può falsificare la contabilità di
  btrfs e superare il controllo delle modifiche. Il contenuto dei file resta
  protetto dalla cifratura.
- **Le copie fatte dalle applicazioni fuori dal vault**: miniature dei file
  manager, elenchi dei file recenti, copie di backup degli editor in altre
  directory, appunti, swap. Vedi
  [Impostazioni di sistema consigliate](#impostazioni-di-sistema-consigliate).
- **Quale file è cambiato.** Il controllo dice che il vault è cambiato
  mentre era chiuso, non che cosa è cambiato.
- **Il vecchio testo cifrato dopo un cambio di cifratura.** Passare a una
  suite nuova protegge i dati da quel momento in poi; le copie già fatte
  (backup, snapshot, la copia di un attaccante, vecchi blocchi rimasti sul
  disco) restano come erano.
- **I dati che stavano nella directory prima che diventasse un vault.** Su
  btrfs e sugli SSD i vecchi dati non si possono cancellare in modo sicuro.
  Per questo un vault si può creare solo su una directory vuota.

**Da sapere**
- Un crash durante la riscrittura di un blocco può rendere quel blocco
  illeggibile, mai sbagliato. Non riguarda i programmi che salvano scrivendo
  un file nuovo e rinominandolo.
- Un vault è un subvolume separato, quindi **le snapshot del subvolume che lo
  contiene non lo includono**. Fai il backup dei vault a parte.
- Nella versione 1 i vault non si possono annidare.

## Requisiti

- Linux con un filesystem **btrfs**.
- FUSE 3 (`fusermount3`) e libsodium.
- Per la chiusura automatica: un'implementazione di logind (elogind o
  systemd-logind).

## Uso

### Creare un vault

```bash
btrseal init ~/Privato
```

La directory deve stare su btrfs, essere vuota o non esistere ancora, e non
trovarsi dentro un altro vault. La passphrase viene chiesta due volte.
btrseal crea il subvolume e lascia il vault **chiuso**.

Per portare file esistenti in un vault, aprilo e copiali dentro. Ricorda poi
che gli originali non si possono cancellare in modo sicuro su btrfs o su un
SSD.

### Aprire un vault

```bash
btrseal open ~/Privato
```

La passphrase viene chiesta sul terminale. I file decifrati compaiono in
`~/Privato`. Solo il tuo utente può accedervi.

Prima di aprire, btrseal controlla che non sia cambiato niente mentre il
vault era chiuso:

- **Vault modificato o sostituito:** btrseal rifiuta di aprire, con codice di
  uscita 3. Se sai il perché (per esempio l'hai modificato tu), aprilo
  comunque con `btrseal open --accept-changes ~/Privato`. Ti viene chiesta una
  conferma, e lo stato attuale diventa il nuovo riferimento.
- **Il vault non era stato chiuso in modo pulito** (per esempio dopo un
  crash): le modifiche successive all'ultima apertura non si possono
  verificare. btrseal lo dice e chiede conferma.
- **Nessun record dell'ultima chiusura** (per esempio il vault viene da
  un'altra installazione): btrseal lo dice e chiede conferma.

### Usarlo

Lavora con i file come al solito. Alcune cose cambiano rispetto a una
directory normale:

- Spostare un file fuori dal vault equivale a copiarlo e poi cancellarlo:
  `mv` e i file manager lo fanno da soli.
- Il nome `.btrseal` nella radice del vault è riservato.
- Mentre il vault è chiuso la sua directory è in sola lettura: niente ci può
  finire dentro per errore.

### Chiudere un vault

```bash
btrseal close ~/Privato          # chiede conferma se ci sono file aperti
btrseal close --force ~/Privato  # nessuna domanda
btrseal close --all              # tutti i vault aperti
```

La chiusura ha effetto subito. Se ci sono file aperti, btrseal li elenca e
chiede conferma; da quel momento i programmi che li tengono aperti ricevono
errori (`EKEYREVOKED`, oppure `SIGBUS` per i file mappati in memoria). Salva
il tuo lavoro prima di chiudere.

I vault si chiudono anche **da soli, senza chiedere**:
- quando il computer va in sospensione;
- quando esci dalla sessione;
- quando il vault viene smontato dall'esterno, per esempio con il pulsante
  "espelli" del file manager.

### Vedere i vault

```bash
btrseal status
btrseal status --json
```

Mostra ogni vault che hai creato o aperto su questo computer: percorso,
aperto o chiuso, file aperti, ed esito dell'ultimo controllo delle modifiche.
L'uscita JSON è stabile e versionata, per gli script e le interfacce
grafiche.

### Cambiare la passphrase

```bash
btrseal passwd ~/Privato
```

Il vault deve essere chiuso. Ti vengono chieste la vecchia passphrase e due
volte la nuova. Il cambio è istantaneo: viene riscritta solo l'intestazione,
con i parametri Argon2id predefiniti della versione in uso.

La chiave master del vault non cambia. Se qualcuno ha copiato la vecchia
intestazione **e** conosce la vecchia passphrase, cambiare passphrase non
basta: serve una ricifratura completa (sezione seguente).

### Cambiare la cifratura

Tutta la crittografia passa da *suite* di cifratura. Ogni vault, ogni file e
il record di stato portano l'identificatore della loro suite, e una suite
che btrseal non conosce viene rifiutata.

- Se un algoritmo della suite venisse compromesso, una nuova versione di
  btrseal aggiunge una suite nuova.
- `btrseal migrate ~/Privato --suite N` (**previsto per la versione 2**)
  ricifra l'intero vault con chiavi nuove e la suite nuova. Costruisce il
  vault nuovo accanto al vecchio e scambia i due in modo atomico: un crash in
  qualsiasi momento lascia o il vault vecchio o quello nuovo, mai un misto.
  Mentre lavora, serve spazio libero per una seconda copia.

### Codici di uscita

Stabili, per gli script e le interfacce grafiche:

| Codice | Significato                                                                |
| ------ | -------------------------------------------------------------------------- |
| 0      | fatto                                                                      |
| 1      | uso sbagliato (opzioni, argomenti)                                         |
| 2      | passphrase errata                                                          |
| 3      | il vault è stato modificato o sostituito mentre era chiuso                 |
| 4      | vault rifiutato: non btrfs, non un subvolume, intestazione non valida o suite sconosciuta, vault annidato |
| 5      | conferma negata (file aperti, modifiche rilevate, chiusura non pulita)     |
| 6      | errore di sistema                                                          |

## Impostazioni di sistema consigliate

btrseal non scrive mai testo in chiaro su disco, ma altre parti del sistema
possono farlo:

- **Swap:** usa uno swap cifrato con una chiave casuale a ogni avvio, oppure
  zram. Altrimenti le pagine di memoria con i file aperti possono finire su
  disco.
- **Memoria liberata:** avvia il kernel con `init_on_free=1`, così la memoria
  rilasciata dopo la chiusura di un vault viene azzerata.
- **Miniature:** disattiva le miniature per le directory dei vault nel tuo
  file manager, altrimenti finiscono in `~/.cache/thumbnails`.

## Sviluppi previsti

- `btrseal migrate`, per ricifrare un vault con una suite nuova.
- Un'interfaccia grafica separata per gestire i vault.
- Integrazione con i file manager: apertura e chiusura dal menu contestuale,
  emblemi di stato.
- Vault annidati: un vault con chiave propria dentro un altro vault.

## Formato su disco

Ogni formato che btrseal scrive è descritto byte per byte in `FORMAT.md`, con
vettori di test.

## Ringraziamenti

btrseal nasce dall'esempio di [vaultfs](https://git.keinpfusch.net/loweel/vaultfs),
che realizza vault per directory come modulo del kernel su un volume XFS
dedicato. btrseal porta un modello simile sulle normali directory btrfs, in
userspace. I due progetti non condividono codice né formato.

## Licenza

Da decidere.
