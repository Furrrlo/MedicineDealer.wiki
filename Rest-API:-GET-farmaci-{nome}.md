## GET /farmaci/{nome}
Restituisce i farmaci per il nome dato

### Descrizione
Consente di avere l'elenco dei medicinali con il nome che inizia con il parametro dato

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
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
      <td>nome</td>
      <td>path</td>
      <td>Filtro sul nome dei medicinali</td>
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
      <td>Lista medicine</td>
      <td>

```xml
<xs:element name="medicine">
  <xs:complexType>
    <xs:sequence>
      <xs:element name="medicina" minOccurs="0" maxOccurs="unbounded">
        <xs:complexType>
          <xs:sequence>
            <xs:element name="name" type="xs:string"/>
            <xs:element name="aic_farmaco" type="aic"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
 </xs:complexType>
</xs:element>
```
</td>
  </tr>
  <tr>
      <td>400</td>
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