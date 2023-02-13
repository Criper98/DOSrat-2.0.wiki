# DOSrat 2.0 Wiki
## Creazione del Client

La creazione del Client è un passaggio cruciale per permettere a DOSrat di funzionare, ma non preoccuparti, qui troverai una guida dettagliata su come compilare i vari campi nella maniera appropriata.

### Scegli le Impostazioni Adatte a te
Dal menu principale appena selezioni la creazione del Client ti si porranno davanti una serie di impostazioni, alcune più importanti di altre:
* **Host**
  * Il settaggio Host è fondamentale per far connettere un Client a DOSrat, questo specifica l'indirizzo IP o DNS che il Client userà per connettersi a DOSrat, se utilizzerai DOSrat nella tua rete locale ti basta inserire l'[indirizzo IP del tuo computer](https://support.microsoft.com/it-it/windows/trovare-l-indirizzo-ip-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9#:~:text=Seleziona%20Start%3E%20Impostazioni%20%3E%20Rete%20%26,indicato%20accanto%20a%20Indirizzo%20IPv4.), se invece vuoi usare il Client su un computer esterno alla tua rete puoi scegliere principalmente tra 2 opzioni: [ngrok](#ngrok) oppure [port forwarding & DNS](#Port-Forwarding).
* **Porta**
  * Anche la Porta è fondamentale per la connessione, se usi la rete locale o il [port forwarding](#Port-Forwarding) devi inserire la stessa porta scelta nelle impostazioni di DOSrat, altrimenti vai alla sezione per [ngrok](#ngrok) per vedere come compilare questo campo.
* **Percorso**
  * Il Percorso indica la posizione in cui il Client si anniderà una volta aperto nel computer remoto, assicurati di scegliere un percorso con diritti di scrittura altrimenti alcune funzioni del Client potrebbero non andare oppure potrebbe fallire l'installazione.
* **Nome File**
  * Nome File indica semplicemente il nome con cui verrà creato il file del Client da distribuire.
* **Avvia con Windows**
  * Avvia con Windows specifica se il Client dovrà avviarsi all'avvio del computer sul quale viene installato.
* **File Nascosto**
  * File Nascosto specifica se il Client che verrà creato sarà un file nascosto o meno, per vedere i file nascosti su Windows bisogna attivare l'apposita [impostazione](https://support.microsoft.com/it-it/windows/visualizzare-cartelle-e-file-nascosti-in-windows-97fbc472-c603-9d90-91d0-1166d1d9f4b5#WindowsVersion=Windows_11).
* **File di Sistema**
  * File di Sistema indica se il Client creato dev'essere considerato un file di sistema o meno, questo lo esclude dalle eliminazioni non forzate ma potrebbe dare problemi con l'update del Client.

### Creazione e Distribuzione
Una volta configurate le impostazioni puoi procedere con **Crea Client**, nel giro di pochi secondi dovrebbe terminare se non ci sono problematiche, se capitano degli errori prova a fare una segnalazione nel reparto [Issues](https://github.com/Criper98/DOSrat-2.0/issues), se la creazione termina con successo troverai il file .exe con il nome scelto nella stesa cartella di DOSrat, per usarlo puoi semplicemente trasferirlo su una chiavetta USB o caricarlo in un archivio Cloud e avviarlo sui computer interessati.

ATTNZIONE! Utilizzare DOSrat sul computer di una persona senza il suo consenso è illegale, l'autore del programma non si assume nessuna responsabilità dell'utilizzo che ne viene fatto. Il progetto è sviluppato per fini educativi.

### Ngrok
aaa

### Port Forwarding
bbb