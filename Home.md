### REST API

## OSS
tutte le api per poter essere utilizzate necessitano dell'autenticazione dell'utente presso il server


## GET http://localhost:3000/Eventi
**desc:** Permette di mostrare i nomi ditutti gli eventi associati all'utente registrato che esegue la richiesta 
## POST http://localhost:3000/Eventi
**desc:** Permette di creare un nuovo evento<br/>
**parametri del body obbligatori:**<br/>
* nomeevento: nome da attribuire all'evento
* campetto: nome del campetto in cui si svolgerà l'evento
* ora
* anno
* mese
* giorno
* lat: latitudine del campetto
* lng: langitudine del campetto<br/>
## GET http://localhost:3000/Eventi/{id}
**desc:** Restituisce l'ggetto JSON corrispondente all'evento specificato da {id} se esistente nel database
## DELETE http://localhost:3000/Eventi/{id}
**desc:** Elimina l'evento specificato da {id} se esistente nel database
## PUT http://localhost:3000/Eventi/{id}/add
**desc:** Aggiunge l'utente richiedente all'evento specificato da {id}, se esistente, nella squadra specificata<br/>
**parametri del body obbligatori**:
* Squadra: puo assumere i valori A o B
## PUT http://localhost:3000/Eventi/{id}/leave
**desc:** Elimina l'utente richiedente dall'evento specificato da {id}, se esistente, nella squadra specificata, se presente. La funzione modifica anche l'utente eliminando l'evento specificato da quelli a lui associati<br/>
**parametri del body obbligatori**:
* Squadra: puo assumere i valori A o B
## POST http://localhost:3000/addc
**desc:** Aggiunge l'evento specificato al google calendar principale dell'utente richiedente<br/>
**parametri del body obbligatori**:
* evento: nome dell'evento da aggiungere
## GET http://localhost:3000/field
**desc:** Restituisce in formato JSON campetti da calcio o strutture sportive in un raggio di 3.5 km dalla zona specificata<br/>
**parametri della query obbligatori**
* indirizzo
* citta
## PUT http://localhost:3000/Users/{id}/feedback
**desc:** Consente a un utente di aggiungere una valutazione rispetto un secondo utente specificato da {id} e partecipante a un suo stesso evento<br/>
**parametri del body obbligatori**:
* valore: [0-9]
* eventoterminato: evento a cui entrambi gli utenti devono partecipare
## GET http://localhost:3000/search 
**desc:** Restituisce in JSON tutti gli eventi che rispettano i parametri della query<br/>
**parametri della query obbligatori**
* giorno
* anno
* indirizzo
* citta
