## Rest API
### Utenti
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/utenti` | [Effettua la login](Rest-API%3A-GET-utenti) |
| `POST` | `/utenti` | [Registra un nuovo utente](Rest-API%3A-POST-utenti) |
### Porta medicine
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/porta_medicine` | [Restituisce i porta medicine dell'utente]() |
| `POST` | `/porta_medicine/{cod_invito}` | [Associa un porta medicine all'utente]() |
### Eventi
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/eventi` | [Restituisce gli eventi dell'utente]() |
| `POST` | `/eventi` | [Aggiunge un nuovo evento]() |
| `PUT` | `/eventi/{id_evento}` | [Modifica l'evento dato]() |
### Farmaci
| HTTP Method  | Url | Breve descrizione
| :--- | :--- | :--- |
| `GET` | `/farmaci/{nome}` | [Restituisce i farmaci per il nome dato]() |