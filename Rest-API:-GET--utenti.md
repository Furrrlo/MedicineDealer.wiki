Effettua la login
### Descrizione
Consente di effettuare il login di un utente per gestire i porta medicine associati.

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* consumes: - application/xml
* produces: - application/xml

### Parametri
| Nome | Located in | Descrizione | Richiesto | Schema |
| :--- | :--- | :--- | :--- | :--- |
| Email | Query | Email dell'utente | yes | `xs:string` |
| Password | Query | Password dell'utente | yes | `xs:string` |

### Risposte
| Codice | Descrizione | Schema |
| :--- | :--- | :--- | 
| 200 | Loggato correttamente. <br>Restituisce un JWT token tramite cookie e authorization header. |  |
| 401 | Credenziali errate|  |
| default | Errore non previsto |  |

### Query
```sql
SELECT email, password
FROM utenti
WHERE email = email AND password = hash;
```
