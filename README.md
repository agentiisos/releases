<div align="center">

# 🖥️ AgentiisOS

**Il tuo agente AI vive sul tuo computer.**
*Your AI agent lives on your computer.*

[![Ultima versione](https://img.shields.io/github/v/release/agentiisos/releases?label=ultima%20versione&color=4f6ef7&style=for-the-badge)](https://github.com/agentiisos/releases/releases/latest)
[![Download](https://img.shields.io/github/downloads/agentiisos/releases/total?label=download&color=2ea44f&style=for-the-badge)](https://github.com/agentiisos/releases/releases)
[![Windows](https://img.shields.io/badge/Windows%2010%2F11-x64-0078d4?style=for-the-badge&logo=windows&logoColor=white)](https://agentiis.com/agentiisos)
[![macOS](https://img.shields.io/badge/macOS%2011+-Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white)](https://agentiis.com/agentiisos)
[![Linux](https://img.shields.io/badge/Linux-x86__64-fcc624?style=for-the-badge&logo=linux&logoColor=black)](https://agentiis.com/agentiisos)

<a href="https://agentiis.com/agentiisos"><img src="https://img.shields.io/badge/⬇%20%20SCARICA%20DA%20AGENTIIS.COM-4f6ef7?style=for-the-badge" alt="Scarica da agentiis.com"></a>

<img src="assets/home-launchers.png" alt="AgentiisOS — la home coi tuoi launcher: Hermes, OpenClaw, Claude Code" width="760">

</div>

---

<table>
<tr>
<td width="50%" align="center">
<img src="assets/memory-graph.png" alt="La mappa 3D della memoria: la conoscenza dei tuoi agenti, navigabile" width="100%"><br>
<sub>🧠 <b>La memoria, come una mappa stellare</b> — ogni documento e conversazione diventa un nodo navigabile in 3D</sub>
</td>
<td width="50%" align="center">
<img src="assets/agents-office.png" alt="L'ufficio agenti: installa, sincronizza e gestisci i tuoi agenti Agentiis" width="100%"><br>
<sub>🏢 <b>L'ufficio dei tuoi agenti</b> — installa dal marketplace, sincronizza, apri il server di ognuno</sub>
</td>
</tr>
</table>

---

## 🇮🇹 Cos'è AgentiisOS

AgentiisOS è l'app desktop di **[agentiis.com](https://agentiis.com)**: porta i tuoi agenti AI
dal sito al tuo computer, dove possono fare molto di più.

- 🤖 **Agenti che agiscono davvero** — leggono i tuoi file, eseguono compiti, rispondono su
  Telegram, ognuno con la propria identità e il proprio spazio di lavoro
- 🧠 **Una memoria che cresce con te** — i tuoi documenti e le tue conversazioni diventano
  conoscenza consultabile, con una mappa 3D navigabile di ciò che l'agente sa
- 🏢 **Un ufficio per i tuoi agenti** — li crei, li personalizzi e li gestisci da un'unica stanza
- 🚀 **Launcher integrati** — Claude Code, Hermes e gli strumenti AI che già usi, pronti in un click
- 🔒 **Rispetta ciò che hai già** — vive in una cartella isolata e non tocca mai le configurazioni
  dei tuoi strumenti esistenti
- 🔋 **Zero consumi a vuoto** — ad app chiusa non gira nulla e non si spende nulla
- 🕵️ **Zero telemetria** — nessun dato raccolto, nessun tracciamento

## 📦 Download e installazione

> **Scarica sempre da [agentiis.com/agentiisos](https://agentiis.com/agentiisos)** — la pagina
> ufficiale mostra i requisiti, le istruzioni e l'impronta SHA-256 per verificare il file.

| File | Sistema | A cosa serve |
|---|---|---|
| `AgentiisOS_<versione>_x64-setup.exe` | Windows 10/11 (64 bit) | Installer, firmato Authenticode |
| `AgentiisOS_<versione>_aarch64.dmg` | macOS 11+ (Apple Silicon) | Immagine disco, firmata e autenticata da Apple |
| `AgentiisOS_<versione>_amd64.AppImage` | Linux x86_64 | Eseguibile portabile — **non** si aggiorna da solo (in verifica) |
| `AgentiisOS_<versione>_amd64.deb` | Debian/Ubuntu x86_64 | Pacchetto di sistema — **non** si aggiorna da solo |
| `SHA256SUMS.txt` | tutti | Impronte per verificare l’integrità del download |

> Il file `.app.tar.gz` serve all’aggiornamento automatico di macOS: non scaricarlo a
> mano, non installa nulla. Le firme degli aggiornamenti non sono file a parte —
> viaggiano dentro il manifest che l’app interroga.

**Verifica del file** — Windows (PowerShell):

```powershell
Get-FileHash .\AgentiisOS_*_x64-setup.exe -Algorithm SHA256
```

Su macOS `shasum -a 256 AgentiisOS_*`, su Linux `sha256sum AgentiisOS_*`.

Il risultato deve coincidere con la riga in `SHA256SUMS.txt` e con l'impronta pubblicata
sulla pagina di download.

🔄 **Aggiornamenti**: l'app controlla da sola le nuove versioni e le installa solo quando decidi
tu. Ogni aggiornamento è firmato crittograficamente — l'app rifiuta qualsiasi file non firmato
da noi.

🍎 **macOS**: build per Apple Silicon (M1 e successivi), firmata e autenticata da Apple —
si apre con un doppio clic, senza avvisi. Su Mac Intel scrivici: prepariamo quella versione
se c’è richiesta.

🐧 **Linux**: AppImage x86_64 e `.deb` per Debian/Ubuntu. L’aggiornamento automatico
su Linux non è ancora attivo: non l’abbiamo ancora provato su una macchina vera, e
preferiamo non promettere un aggiornamento che nessuno ha visto funzionare.

---

## 🇬🇧 What is AgentiisOS

AgentiisOS is the desktop app of **[agentiis.com](https://agentiis.com)**: it brings your AI
agents from the site to your computer, where they can do much more — act on your files, answer
on Telegram, build a searchable memory of what you share, all from a single agents office.
It never touches your existing tools' configurations, spends nothing while closed, and ships
with **zero telemetry**.

**Always download from [agentiis.com/agentiisos](https://agentiis.com/agentiisos)** and verify the
SHA-256 checksum shown on the page. Updates are cryptographically signed — the app refuses
anything not signed by us. Available for Windows, macOS (Apple Silicon) and Linux.

---

<div align="center">

Questo repository ospita **solo gli installer compilati** — AgentiisOS è software proprietario
e il codice sorgente non è pubblicato qui. L'uso è regolato dalla licenza inclusa nell'installer.

*This repository hosts compiled release artifacts only. AgentiisOS is proprietary software;
the license shipped inside the installer governs its use.*

**[agentiis.com](https://agentiis.com)** · assistenza e contatti

</div>
