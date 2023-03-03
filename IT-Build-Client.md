# DOSrat 2.0 Wiki
## Creazione del Client

La creazione del Client è un passaggio cruciale per permettere a DOSrat di funzionare, ma non preoccuparti, qui troverai una guida dettagliata su come compilare i vari campi nella maniera appropriata.

### Impostazioni
Dal menu principale appena selezioni la creazione del Client ti si porranno davanti una serie di impostazioni, alcune più importanti di altre:
* **Host**
  * Il settaggio Host è fondamentale per far connettere un Client a DOSrat, questo specifica l'indirizzo IP o DNS che il Client userà per connettersi a DOSrat, se utilizzerai DOSrat nella tua rete locale ti basta inserire l'[indirizzo IP del tuo computer](https://support.microsoft.com/it-it/windows/trovare-l-indirizzo-ip-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9#:~:text=Seleziona%20Start%3E%20Impostazioni%20%3E%20Rete%20%26,indicato%20accanto%20a%20Indirizzo%20IPv4.), se invece vuoi usare il Client su un computer esterno alla tua rete puoi scegliere principalmente tra 2 opzioni: [Ngrok](#ngrok) oppure [port forwarding & DNS](#Port-Forwarding).
* **Porta**
  * Anche la Porta è fondamentale per la connessione, se usi la rete locale o il [port forwarding](#Port-Forwarding) devi inserire la stessa porta scelta nelle impostazioni di DOSrat, altrimenti vai alla sezione di [Ngrok](#ngrok) per vedere come compilare questo campo.
* **Percorso**
  * Il Percorso indica la posizione in cui il Client si anniderà una volta aperto nel computer remoto, assicurati di scegliere un percorso con diritti di scrittura altrimenti alcune funzioni del Client potrebbero non funzionare oppure potrebbe fallire l'installazione.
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
Per operare tramite Ngrok sarà necessario prima di tutto [scaricarlo](https://ngrok.com/download), [creare un account](https://dashboard.ngrok.com/signup) e [collegare l'account al programma scaricato](https://ngrok.com/docs/getting-started#step-3-connect-your-agent-to-your-ngrok-account).<br/>
Terminate queste operazioni puoi eseguire il comando `ngrok tcp 6969` dal CMD di Windows, sostituendo 6969 con la porta che hai scelto su DOSrat. Dopo pochi secondi dovrebbe apparirti una schermata del genere:

    Session Status                online
    Account                       inconshreveable (Plan: Free)
    Version                       3.0.0
    Region                        United States (us)
    Latency                       78.006541ms
    Web Interface                 http://127.0.0.1:4040
    Forwarding                    tcp://0.tcp.ngrok.io:11759 -> http://localhost:6969

    Connections                   ttl     opn     rt1     rt5     p50     p90
                                  0       0       0.00    0.00    0.00    0.00 

Quando crei il Client dovrai specificare nell'impostazione Host l'indirizzo affianco alla scritta Forwarding e nella porta la serie di numeri che seguono l'indirizzo. Nell'esempio sopra quindi andrò ad inserire `0.tcp.ngrok.io` nell'Host, e nella Porta i numeri subito affianco `11759`.

### Port Forwarding
Per operare tramite Port Forwarding avrai bisogno prima di tutto di un indirizzo [IP statico nella tua rete](https://www.aranzulla.it/come-assegnare-ip-statico-25108.html), successivamente dovrai accedere alle impostazioni del tuo Router e [impostare il port forwarding](https://comeaprire.com/blog/2020/10/02/come-impostare-il-port-forwarding/) della porta scelta su DOSrat (es. 6969) TCP in modo che punti all'indirizzo IP del tuo computer.<br/>
Una volta fatto ciò puoi scegliere se utilizzare il tuo IP pubblico oppure un DNS per associare l'Host del Client alla tua rete, in pratica quando crei il Client nell'impostazione Host puoi specificare il tuo [IP pubblico](https://ipaddress.my/) oppure un DNS che puoi associare tramite servizi come [NO-IP](https://www.noip.com/it-IT).