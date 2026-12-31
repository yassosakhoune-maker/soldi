# Soldi a posto

Entrate, spese, cose da pagare e risparmi, mese per mese. Funziona da telefono e computer, anche senza internet.

## Metterlo online con GitHub Pages

1. Su GitHub crea un repository nuovo e pubblico, per esempio `soldi`.
2. Premi **Add file**, poi **Upload files**, e carica tutti i file di questa cartella (non lo zip).
3. Premi **Commit changes**.
4. Vai in **Settings**, poi **Pages**. In **Branch** scegli `main` e `/ (root)`, poi **Save**.
5. Dopo un paio di minuti il sito è su `https://TUO-NOME.github.io/soldi/`.

Sul telefono apri il link e scegli **Aggiungi alla schermata Home**: su iPhone usa sempre quella icona, perché i dati di Safari e quelli dell'icona sono separati.

## Per due persone

Il link è lo stesso per tutti e due. Alla prima apertura ognuno sceglie **Mraty Aya** o **Rajli Yassine**, e il telefono se lo ricorda. Le due parti sono separate: sul telefono di uno non arrivano i dati dell'altro. Se usate lo stesso dispositivo, mettete una password a testa.

## Dove stanno i dati

- Quello che scrivi resta nel browser del tuo dispositivo. Non viene mandato a GitHub né ad altri.
- Il codice è pubblico, i tuoi dati no. **Non caricare nel repository i file di copia `.json`.**
- Telefono e computer non si sincronizzano da soli. Per passare i dati: Impostazioni, **Salva una copia**, poi **Carica una copia** sull'altro.
- Con la password attiva i dati e le copie sono cifrati (AES-256). Se la dimentichi non si recuperano.

## File

| File | A cosa serve |
|---|---|
| `index.html` | Tutto il sito |
| `manifest.webmanifest`, `icon-*.png` | Nome e icona sul telefono |
| `sw.js` | Apertura senza internet |
