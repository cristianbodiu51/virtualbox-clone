# virtualbox-clone
# VirtualBox Clone

Interfaccia di un gestore di macchine virtuali in stile VirtualBox, interamente simulata. È un singolo file HTML, senza dipendenze e senza build.

## Cosa fa

- Crea, clona, modifica e rimuove macchine virtuali
- Avvia, mette in pausa e spegne le VM, con una finta schermata di avvio
- Mostra i dettagli hardware: memoria, CPU, disco, rete
- Tema chiaro e scuro, adattato anche agli schermi piccoli

Le macchine virtuali **non sono reali**: non c'è nessun hypervisor, solo l'interfaccia.

## Come usarlo

Apri `virtualbox-clone.html` nel browser (rinominalo `index.html` se lo pubblichi con GitHub Pages).

## Pubblicarlo con GitHub Pages

1. Rinomina il file in `index.html`
2. Vai in **Settings → Pages**
3. Scegli il branch `main` e salva

## Licenza

MIT, vedi `LICENSE`.
