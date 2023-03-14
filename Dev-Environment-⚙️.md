La seguente guida introduce all'installazione di un ambiente per continuare lo sviluppo della libreria.
Sono pochi e semplici passi e probabilmente non avrai bisogno di installare nulla.

## Requirements

- `python >= 3.10`
- `make`
- `virtualenv`

## Creazione environment

È presente uno script bash che in automatico crea l'ambiente di sviluppo per te, basa utilizzare il seguente comando

```bash
# se necessario dare i permessi di esecuzione
# chmod +x venv_setup.sh
./venv_setup.sh
```
Noterai che è stata creata una nuova cartella `venv_snlp`. Qui ci sono tutti i file, pacchetti, ecc. necessari al funzionamento
dell'environment. Questa è ignorata di default da git e NON DEVI MODIFICARLA O ELIMINARLA.

## Attivazione environment

Una volta installato l'abimente è possibile attivarlo con

```bash
source venv_snlp/bin/activate
```

e disattivarlo con

```bash
deactivate
```