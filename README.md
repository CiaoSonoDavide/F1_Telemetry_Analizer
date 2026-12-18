# F1 Telemetry Analyzer

Applicazione desktop per analizzare e confrontare la telemetria delle sessioni di Formula 1. Usa i dati forniti da [FastF1](https://docs.fastf1.dev/) e mostra grafici di velocità, giri motore, acceleratore, freno, DRS e marcia in funzione della distanza.

## Requisiti

- Python 3.10 o successivo
- Connessione Internet per scaricare i dati FastF1 (necessaria soprattutto al primo utilizzo)

## Installazione

Clona il repository, crea e attiva un ambiente virtuale, quindi installa le dipendenze:

```bash
git clone https://github.com/CiaoSonoDavide/F1_Telemetry_Analizer.git
cd F1_Telemetry_Analizer
python -m venv .venv
```

Attiva l'ambiente virtuale:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Installa i pacchetti richiesti e avvia l'applicazione:

```bash
python -m pip install -r requirements.txt
python main.py
```

## Funzionamento

1. Scegli la modalità **Single Driver** oppure **Driver Comparison**.
2. Seleziona anno, Gran Premio e tipo di sessione. L'applicazione carica i dati della sessione tramite FastF1 e mostra i piloti disponibili.
3. Seleziona uno o due piloti, scegli i canali di telemetria e, se vuoi, attiva i marcatori delle curve.
4. Premi **Load Analysis** per visualizzare i grafici e i dati sul giro più veloce, inclusi tempo sul giro e velocità massima.

In modalità confronto, le telemetrie dei due piloti vengono allineate in base alla distanza. I dati scaricati vengono memorizzati nella cartella `.fastf1-cache` per riutilizzarli nelle esecuzioni successive.
