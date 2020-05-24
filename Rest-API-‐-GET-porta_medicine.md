## GET /porta_medicine
Restituisce i porta medicine dell'utente

### Descrizione
Restituisce tutti i porta medicine associati all'utente loggato.

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* produces: `application/xml`

La richiesta deve includere un `Authorization` Header o un Cookie di sessione.

### Parametri
Nessun parametro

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
      <td>Lista degli utenti</td>
      <td>

```xml
<xs:element name="porta_medicine">
  <xs:complexType>
    <xs:sequence>
      <xs:element name="porta_medicina" minOccurs="0" maxOccurs="unbounded">
        <xs:complexType>
          <xs:all>
            <xs:element name="id" type="id"/>
            <xs:element name="nome" type="xs:string"/>
          </xs:all>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
```
</td>
  </tr>
  <tr>
      <td>401</td>
      <td>Non autorizzato</td>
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
SELECT id, nome
FROM porta_medicine
    JOIN associati
        ON associati.id_porta_medicine = porta_medicine.id
WHERE associati.id_utente = [userId];
```
