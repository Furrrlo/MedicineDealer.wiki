## POST /porta_medicine/{cod_invito}
Consente di associare un utente ad un dato porta medicine.

### Descrizione
Associa un porta medicine ad un utente tramite codice di invito del porta medicine.

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* consumes: `application/xml`
* produces: `application/xml`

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
      <td>cod_invito</td>
      <td>path</td>
      <td>Codice del porta medicine da associare</td>
      <td>yes</td>
      <td> 

`xs:string` 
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
      <td>Utente e porta medicine associati correttamente</td>
      <td></td>
  </tr>
  <tr>
      <td>401</td>
      <td>Non autorizzato alla richiesta</td>
      <td></td>
  </tr>
  <tr>
      <td>401</td>
      <td>Parametri di input non validi</td>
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
SELECT id
FROM porta_medicine
WHERE cod_invito = [cod_invito];

INSERT INTO associati (id_utente, id_porta_medicine)
VALUES([id_utente], [id_poera_medicine]);
```
