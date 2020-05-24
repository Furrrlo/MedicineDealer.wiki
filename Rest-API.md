Le grammatiche delle varie richieste e risposte possono anche essere trovati [qui](../tree/master/src/main/resources/schema/web-service).

## Endpoint
### Utenti
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/utenti` | [Effettua la login](Rest-API-‐-GET-utenti) |
| `POST` | `/utenti` | [Registra un nuovo utente](Rest-API-‐-POST-utenti) |
### Porta medicine
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/porta_medicine` | [Restituisce i porta medicine dell'utente](Rest-API-‐-GET-porta_medicine) |
| `POST` | `/porta_medicine/{cod_invito}` | [Associa un porta medicine all'utente](Rest-API-‐-POST-porta_medicine-%7Bcod_invito%7D) |
### Eventi
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/eventi` | [Restituisce gli eventi dell'utente](Rest-API-‐-GET-eventi) |
| `POST` | `/eventi` | [Aggiunge un nuovo evento](Rest-API-‐-POST-eventi) |
| `PUT` | `/eventi/{id_evento}` | [Modifica l'evento dato](Rest-API-‐-PUT-eventi-%7Bid_evento%7D) |
### Farmaci
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/farmaci/{nome}` | [Restituisce i farmaci per il nome dato](Rest-API-‐-GET-farmaci-%7Bnome%7D) |