# EVA01 - Interfaccia Grafica per Ollama
![Version](https://img.shields.io/badge/version-0.1-6a00ff)
![Status](https://img.shields.io/badge/status-active-00ff88)
![License](https://img.shields.io/badge/license-MIT-2b2b2b)
![Ollama](https://img.shields.io/badge/ollama-local-7cff00)

---

## Descrizione
EVA01 Interface è una interfaccia web leggera per usare modelli AI locali tramite Ollama, ispirata a Neon Genesis Evangelion [FANBOY ALERT]

Nasce dal fatto che volevo un’esperienza di AI locale davvero personalizzata, costruita su misura per come volevo usarla io.

Da lì ho creato anche una versione più neutra (EVA_Standard_Interface), con grafica tech e pulita, pensata per essere condivisa e adattabile.

Insieme a quella, rilascio anche la versione originale EVA01_Interface, ispirata all’Unità 01🟣🟢, da cui è nato tutto il progetto.

---

## Screenshot

### EVA Standard Interface (versione neutra)
![EVA Standard Interface](/assets/ollamaInterface.gif)

Interfaccia pulita, stile tech neutro, pensata per utilizzo generale, demo e ambienti aziendali.

---

### EVA01 Interface (tema Evangelion)
![EVA01 Interface](assets/eva01_interface.jpg)

Versione originale del progetto, ispirata a Evangelion (Unità 01), con UI più caratterizzata e immersiva.

---

## Funzionalità
- Chat locale tramite API Ollama
- Streaming della risposta
- Selezione modelli disponibili
- Prompt di sistema modificabile
- Esportazione conversazioni (versione neutra)
- Supporto blocchi <think>

---

## Requisiti
- Ollama attivo
- Almeno un modello installato

Le due interfacce non richiedono framework o build tool. I font sono caricati da Google Fonts se disponibili; la grafica usa i font di fallback in assenza di connessione. In base all'origine da cui viene aperta la pagina, può essere necessario configurare le origini consentite in Ollama.

---

## Avvio
1. Avvia Ollama  
2. Apri `EVA_Interface.html` (versione neutra) oppure `EVA01_Interface.html` (tema Evangelion)  
3. Imposta host (default: localhost)  
4. Seleziona modello  
5. Inizia la chat  

---

## Limitazioni
- Nessuna autenticazione  
- Uso locale o LAN  
- Non progettato per multiutente  

---

## Contesto
Progetto sviluppato per utilizzo reale in ambito didattico e demo aziendali.

---

## Autore
Gianmaria Gori  
[LinkedIn](https://www.linkedin.com/in/gianmariagori/)
[Portfolio professionale](https://gianmaria.dev/) · [Progetti AI](https://gianmaria.dev/progetti/ai/)
