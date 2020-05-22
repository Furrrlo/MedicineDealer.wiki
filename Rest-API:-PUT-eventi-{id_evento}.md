## PUT /eventi/{id_evento}
Modifica l'evento dato

### Descrizione
Consente di modificare l'evento specificato.

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* consumes: `application/xml`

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
      <td>id_evento</td>
      <td>path</td>
      <td>ID dell'evento da modificare</td>
      <td>yes</td>
      <td>

`xs:integer`
</td>
  </tr>
  <tr>
      <td>modifica_evento</td>
      <td>body</td>
      <td>Parametri dell'evento da modificare</td>
      <td>yes</td>
      <td>

```xml
<xs:complexType name="modifica_evento">
  <xs:sequence>
    <xs:element name="aic_farmaco" minOccurs="0">
      <xs:simpleType>
        <xs:restriction base="xs:string">
          <xs:pattern value="[0-9]"/>
          <xs:length value="6"/>
        </xs:restriction>
      </xs:simpleType>
    </xs:element>

    <xs:element name="data" type="xs:date" minOccurs="0"/>

    <xs:choice minOccurs="0">
      <xs:element name="elimina_cadenza"/>
      <xs:element name="cadenza">
        <xs:complexType>
          <xs:sequence>
            <xs:element name="intervallo" type="xs:integer"/>

            <xs:choice>
              <xs:element name="giornaliera"/>

              <xs:element name="settimanale">
                <xs:complexType name="settimana">
                  <xs:all>
                    <xs:element name="lunedi" type="xs:boolean"/>
                    <xs:element name="martedi" type="xs:boolean"/>
                    <xs:element name="mercoledi" type="xs:boolean"/>
                    <xs:element name="giovedi" type="xs:boolean"/>
                    <xs:element name="venerdi" type="xs:boolean"/>
                    <xs:element name="sabato" type="xs:boolean"/>
                    <xs:element name="domenica" type="xs:boolean"/>
                  </xs:all>
                </xs:complexType>
              </xs:element>

            </xs:choice>

            <xs:choice minOccurs="0">
              <xs:element name="fine" type="fine_cadenza"/>
                <xs:complexType name="fine_cadenza">
                  <xs:choice>
                    <xs:element name="data" type="xs:date"/>
                    <xs:element name="occorenze" type="xs:integer"/>
                  </xs:choice>
                </xs:complexType>
              </xs:element>
              
              <xs:element name="elimina_fine"/>
            </xs:choice>

          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:choice>

    <xs:element name="orari" minOccurs="0">
      <xs:complexType>
        <xs:sequence>
          <xs:element name="ora" type="xs:time" minOccurs="0" maxOccurs="unbounded"/>
        </xs:sequence>
      </xs:complexType>
    </xs:element>

  </xs:sequence>
</xs:complexType>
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
      <td>Evento modificato correttamente</td>
      <td></td>
  </tr>
  <tr>
      <td>400</td>
      <td>Parametri di input non validi</td>
      <td></td>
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
