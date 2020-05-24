## GET /eventi
Restituisce gli eventi dell'utente

### Descrizione
Consente di avere l’elenco con le relative occorrenze di eventi relativi al porta medicine richiesto che hanno occorrenze durante il periodo temporale specificato.

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* produces: `application/xml`

La richiesta deve includere un `Authorization` Header o un Cookie di sessione.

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
      <td>id_porta_medicine</td>
      <td>query</td>
      <td>Identificativo del porta medicine. <br> Se non specificato, vengono restituiti gli eventi di tutti i portamedicine.</td>
      <td>no</td>
      <td>

`xs:integer`
</td>
  </tr>
  <tr>
      <td>data</td>
      <td>query</td>
      <td>Data usata per calcolare il periode temporale. <br>Se non specificata, verrà usata la data corrente.</td>
      <td>no</td>
      <td>

`xs:date`
</td>
  </tr>
  <tr>
      <td>granularita</td>
      <td>query</td>
      <td>Periodo temporale degli eventi richiesti. <br>E' case insensitive</td>
      <td>yes</td>
      <td>

```xml
<xs:restriction base="xs:string">
  <xs:enumeration value="day"/>
  <xs:enumeration value="week"/>
  <xs:enumeration value="month"/>
  <xs:enumeration value="year"/>
  <xs:enumeration value="all"/>
</xs:restriction>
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
      <td>Lista degli eventi</td>
      <td>

```xml
<xs:element name="calendario">
  <xs:complexType>
    <xs:sequence>
      <xs:element name="evento" minOccurs="0" maxOccurs="unbounded"/>
        <xs:all>
          <xs:element name="id" type="id"/>
          <xs:element name="id_porta_medicine" type="id"/>
          <xs:element name="nome_farmaco" type="xs:string"/>
          <xs:element name="aic_farmaco" type="aic"/>
          <xs:element name="data" type="xs:date"/>
          <xs:element name="cadenza" type="cadenza" minOccurs="0"/>
          <xs:element name="finito" type="xs:boolean"/>

          <xs:element name="orari">
            <xs:complexType>
              <xs:sequence>
                <xs:element name="ora" type="xs:time" maxOccurs="unbounded"/>
              </xs:sequence>
            </xs:complexType>
          </xs:element>

          <xs:element name="assunzioni">
            <xs:complexType>
              <xs:sequence>
                <xs:element name="assunzione" minOccurs="0" maxOccurs="unbounded">
                  <xs:complexType>
                    <xs:all>
                      <xs:element name="data" type="xs:date"/>
                      <xs:element name="ora" type="xs:time"/>
                      <xs:element name="data_reale" type="xs:date" minOccurs="0"/>
                      <xs:element name="ora_reale" type="xs:time" minOccurs="0"/>
                    </xs:all>
                  </xs:complexType>
                </xs:element>
              </xs:sequence>
            </xs:complexType>
          </xs:element>

        </xs:all>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
```
</td>
  </tr>
  <tr>
      <td>403</td>
      <td>Non autorizzato alla richiesta</td>
      <td></td>
  </tr>
  <tr>
      <td>404</td>
      <td>Dispositivo non trovato</td>
      <td></td>
  </tr>
  <tr>
      <td>default</td>
      <td>Errore non previsto</td>
      <td></td>
  </tr>
</tbody>
</table>
