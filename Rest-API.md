## Rest API
### Utenti
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/utenti` | [Effettua la login](Rest-API%3A-GET-utenti) |
| `POST` | `/utenti` | [Registra un nuovo utente](Rest-API%3A-POST-utenti) |
### Porta medicine
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/porta_medicine` | [Restituisce i porta medicine dell'utente](Rest-API%3A-GET-porta_medicine) |
| `POST` | `/porta_medicine/{cod_invito}` | [Associa un porta medicine all'utente](Rest-API%3A-POST-porta_medicine-%7Bcod_invito%7D) |
### Eventi
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/eventi` | [Restituisce gli eventi dell'utente](Rest-API%3A-GET-eventi) |
| `POST` | `/eventi` | [Aggiunge un nuovo evento](Rest-API%3A-POST-eventi) |
| `PUT` | `/eventi/{id_evento}` | [Modifica l'evento dato](Rest-API%3A-PUT-eventi-%7Bid_evento%7D) |
### Farmaci
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/farmaci/{nome}` | [Restituisce i farmaci per il nome dato](Rest-API%3A-GET-farmaci-%7Bnome%7D) |