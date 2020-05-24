## Schema concettuale
### Modello ER
![Modello ER](images/Database-er-model.svg)
### Modello ER Ristrutturato
![Modello ER Ristrutturato](images/Database-restructured-er-model.svg)

## Schema logico
```
Porta_medicine(ID, uuid, cod_invito)
Utenti(ID, email, password, nome, cognome, data_nascita)
Associati(ID_PORTA_MEDICINE*, ID_UTENTE*, nome)
Farmaci(COD_AIC, nome)
Eventi(
   ID, data, 
   cadenza, intervallo, giorni_settimana, 
   data_fine_intervallo, occorrenze_fine_intervallo, finito, 
   id_porta_medicine*, aic_farmaco*
)
Orari(ID, ora, id_evento*)
Assunzioni(ID, data, ora, data_assunzione, ora_assunzione, id_evento*)
```

## Schema fisico
Lo schema fisico effettivamente utilizzato si trova [qui](../tree/master/src/main/resources/db/migration).