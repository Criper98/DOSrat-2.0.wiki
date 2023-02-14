# DOSrat 2.0 Wiki
## Installazione

DOSrat 2.0 non ha dipendenze di alcun genere, se non quella del sistema operativo, infatti il programma è progettato unicamente per i sistemi Windows ed è compatibile al 100% a partire da Win 10 in su, probabilmente opera anche su Win 7 ma non è stato ancora testato.

L'installazione si riassume quindi in pochi passaggi:
1. Scarica l'[ultima release](https://github.com/Criper98/DOSrat-2.0/releases/download/latest/DOSrat2.0.zip).
2. Estrai il file zip in una cartella con diritti di scrittura (esempio Desktop\DOSrat 2.0).
3. Esegui DOSrat 2.0.exe e consenti l'accesso alla rete.

## Configurazione

DOSrat 2.0 opera avviando un server TCP/IP sul computer nel quale viene eseguito, la porta utilizzata di default è la 6969, la porta può essere modificata dalle impostazioni nel menù principale. Se si utilizza DOSrat nella propria rete locale non c'è bisogno di apportare particolari modifiche se non assicurarsi che la porta scelta non sia già utilizzata.

### Port Forwarding
Se si ha intenzione di utilizzare DOSrat fuori dalla propria rete bisognerà impostare un [port forwarding](https://it.wikipedia.org/wiki/Port_forwarding) sul proprio router che reindirizza le richieste TCP provenienti sulla porta scelta all'indirizzo IP del computer che ospita DOSrat. Guida dettagliata in [Creazione del Client](IT-Build-Client).
### Ngrok
Oppure in alternativa è possibile utilizzare [Ngrok](https://ngrok.com/download), una volta scaricato ed installato bisogna eseguire il comando `ngrok tcp 6969` (sostituisci 6969 con la vostra porta), quando la connessione sarà stabilita basterà utilizzare i dati del campo "Forwarding" nel Client. Guida dettagliata in [Creazione del Client](IT-Build-Client).