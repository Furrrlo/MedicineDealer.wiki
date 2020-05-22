Aggiunge un nuovo utente.
### Descrizione
Consente di aggiungere un nuovo utente per l'utilizzo del servizio

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* consumes: `application/xml`

### Parametri
<table>
<thead>
  <tr>
    <th>Nome</th>
    <th>Located in</th>
    <th>Descrizione</th>
    <th>Richiesto</th>
    <th>Schema</th>
  </tr>
</thead>
<tbody>
  <tr>
      <td>registrazione</td>
      <td>body</td>
      <td>Utente da inserire</td>
      <td>yes</td>
      <td>

```xml
<xs:element name="registrazione">
    <xs:complexType>
        <xs:all>
            <xs:element name="nome" type="xs:string"/>
            <xs:element name="cognome" type="xs:string"/>
            <xs:element name="email" type="email"/>
            <xs:element name="data_nascita" type="xs:date"/>
            <xs:element name="password" type="password"/>
        </xs:all>
    </xs:complexType>
</xs:element>
```
</td>
  </tr>
</tbody>
</table>

### Risposte
<table>
<thead>
  <tr>
    <th>Codice</th>
    <th>Descrizione</th>
    <th>Schema</th>
  </tr>
</thead>
<tbody>
  <tr>
      <td>200</td>
      <td>Utente aggiunto correttamente.</td>
      <td></td>
  </tr>
  <tr>
      <td>406</td>
      <td>
          Parametri di input non validi<br>
          Restituisce un JWT token tramite cookie e authorization header.
      </td>
      <td></td>
  </tr>
  <tr>
      <td>415</td>
      <td>Il valore del content-type non è quello atteso</td>
      <td></td>
  </tr>
  <tr>
      <td>default</td>
      <td>Errore non previsto</td>
      <td></td>
  </tr>
</tbody>
</table>

### Query
```sql
INSERT INTO utenti (
   nome, cognome, email, data_nascita, password
) VALUES (
   [nome], [cognome], [email], [data_nascita], [hash]
);
```
