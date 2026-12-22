# Unraid prezzo: quanto costano Starter, Unleashed e Lifetime, come funziona il rinnovo da $36 e quando il piano a vita conviene davvero (tabella completa e costo reale a 5 anni)

Unraid costa **$49** con Starter, **$109** con Unleashed o **$249** con Lifetime, in tutti e tre i casi con un pagamento unico e nessun abbonamento. Sopra il primo anno c'è però un costo in più da mettere in conto: Starter e Unleashed includono solo dodici mesi di aggiornamenti, poi servono **$36 all'anno** per continuare a riceverli. Lifetime li include per sempre.

Prezzi verificati il 21 dicembre 2026 sulla pagina prezzi ufficiale, in dollari USA. La stessa pagina indica Unraid 7.4.1 come release stabile corrente.

> **Scelta rapida**
> - Prima build, meno di 6 dispositivi collegati: **Starter, $49**. È il caso della maggior parte delle case.
> - Più di 6 dispositivi tra array e cache: **Unleashed, $109**.
> - Server destinato a restare acceso per molti anni e aggiornamenti senza decisioni annuali: **Lifetime, $249**. Rispetto a Unleashed conviene già dal quinto anno di aggiornamenti.
>
> 👉 [Vedi i tre piani e i prezzi attuali sul portale ufficiale Unraid](https://unraid.net/pricing?via=a68991)

## Tutti i piani Unraid a confronto

| Piano | Dispositivi di archiviazione | Aggiornamenti inclusi | Prezzo una tantum | Acquisto |
| --- | --- | --- | --- | --- |
| **Starter** | Fino a 6 | 1 anno | **$49** | [Attiva Starter a $49](https://unraid.net/pricing?via=a68991) |
| **Unleashed** | Nessun limite di licenza (array fino a 30 dispositivi) | 1 anno | **$109** | [Attiva Unleashed a $109](https://unraid.net/pricing?via=a68991) |
| **Lifetime** | Nessun limite di licenza (array fino a 30 dispositivi) | Per sempre | **$249** | [Attiva Lifetime a $249](https://unraid.net/pricing?via=a68991) |

Le tre licenze sono perpetue: una volta acquistate restano tue e il sistema continua a funzionare anche se non paghi più nulla. Non esistono piani gratuiti, team o enterprise: la pagina prezzi ufficiale mostra solo questi tre livelli.

## Cosa cambia davvero tra Starter, Unleashed e Lifetime

Cambiano due sole cose: quanti dischi puoi collegare e per quanto tempo ricevi gli aggiornamenti. Tutte le funzioni sono incluse in ogni licenza, anche nella più economica. Parità e array con protezione dai guasti, pool ZFS/Btrfs/XFS, Docker (Plex, Jellyfin, Nextcloud, Immich e così via), macchine virtuali Windows e Linux, le oltre 10.000 app e plugin della Community, accesso remoto via VPN e Tailscale, supporto della community.

Chi paga $249 non ottiene quindi nessuna funzione extra rispetto a chi paga $49. Compra anni di aggiornamenti e la rimozione del tetto sui dischi.

## Il rinnovo da $36 l'anno: quando serve e cosa succede se lo salti

Il rinnovo è facoltativo. Se non lo paghi, la licenza resta valida e l'array continua a girare esattamente come prima. Perdi solo l'accesso alle nuove versioni.

La documentazione ufficiale è piuttosto precisa su cosa rimane disponibile dopo la scadenza: puoi scaricare le patch release della tua minor version finché quella versione è supportata. Unraid tiene supportate le due minor version pubbliche più recenti; quando ne esce una nuova, anche in beta o release candidate, la più vecchia esce dal supporto e non riceve più correzioni. Se la tua licenza è scaduta sulla 7.3, resti sulla 7.3.x con le patch di sicurezza finché la 7.3 è supportata, poi basta.

Questo è il punto che rende il rinnovo una decisione di sicurezza più che di funzioni: senza rinnovo prima o poi il server smette di ricevere correzioni. Se paghi, invece, il conteggio riparte e puoi aggiornare alla versione supportata corrente.

## Quanto costa Unraid davvero: 1, 3 e 5 anni

| Orizzonte di aggiornamenti | Starter | Unleashed | Lifetime |
| --- | --- | --- | --- |
| Solo il primo anno incluso | $49 | $109 | $249 |
| 3 anni (1 incluso + 2 rinnovi) | $121 | $181 | $249 |
| 5 anni (1 incluso + 4 rinnovi) | $193 | $253 | $249 |

Due soglie emergono dai numeri:

- **Unleashed vs Lifetime**: $109 + quattro rinnovi = $253, quattro dollari più di Lifetime. Dal quinto anno di aggiornamenti il piano a vita è la scelta più economica, e da lì in poi la differenza cresce di $36 l'anno.
- **Starter vs Lifetime**: il sorpasso arriva molto più tardi, perché la differenza di partenza è di $200. Servono sei rinnovi ($49 + $216 = $265) per superare i $249 di Lifetime.

Se il tuo server resterà in servizio cinque anni o più e vuoi continuare a ricevere aggiornamenti, Lifetime si ripaga. Se pensi di cambiare piattaforma, o ti basta la versione che hai installato, Starter resta la spesa minima sensata.

## Passare a un piano superiore dopo l'acquisto costa qualche dollaro in più

Gli upgrade tra piani esistono e i prezzi pubblicati sono: Starter → Unleashed $69, Starter → Lifetime $209, Unleashed → Lifetime $149. Sono importi una tantum, soggetti a variazione.

Fatti due conti: comprare Starter e poi passare a Lifetime costa $49 + $209 = **$258**, cioè $9 più che comprare Lifetime subito. Lo stesso vale per Starter → Unleashed: $49 + $69 = **$118** contro $109. La differenza è piccola, ma è il motivo per cui conviene decidere il piano definitivo prima di pagare, non dopo.

👉 [Verifica i prezzi di upgrade e le condizioni attuali sulla pagina ufficiale](https://unraid.net/pricing?via=a68991)

## Starter basta? Il limite dei 6 dispositivi

Starter copre fino a 6 dispositivi di archiviazione collegati, e il conteggio è totale: dischi dati, dischi di parità e dischi di cache insieme. Quattro dischi dati + un disco di parità + una SSD di cache fanno già sei. Il quinto disco dati o una seconda SSD di cache richiedono Unleashed o Lifetime.

Un array Unraid può arrivare a 30 dispositivi (28 dati + 2 di parità), con un massimo di 34 pool nominati e 200 dispositivi per pool. Questo tetto vale anche con Unleashed e Lifetime: "illimitato" nella tabella qui sopra significa senza limite di licenza, non senza limiti tecnici. La pagina prezzi suggerisce Unleashed già a partire da 8 dischi.

Regola pratica: se stai assemblando il primo server con 3-5 dischi e una cache, Starter è sufficiente e probabilmente lo resterà per anni. Se hai già un case da 8 vani, o prevedi di aggiungere dischi uno alla volta nei prossimi mesi, parti da Unleashed ed evita l'upgrade da $69.

## Cosa non cambia pagando di più, e i limiti da conoscere prima di comprare

Nessun piano migliora le prestazioni. Le velocità di scrittura dipendono dall'hardware e dalla configurazione, non dalla licenza.

Tre cose da sapere prima di versare i soldi:

**Scrittura sull'array senza cache.** La documentazione Unraid indica circa 20-40 MB/s in modalità di scrittura predefinita, dove girano solo il disco di parità e quello di destinazione, e 40-120 MB/s in modalità turbo con tutti i dischi attivi. Nella pratica si usa un pool di cache su SSD e lo scheduler Mover, e la velocità vive lì.

**Nessun checksum sull'array principale.** La parità protegge dal guasto di un disco, non dalla corruzione silenziosa dei dati: i file sull'array non hanno checksum. I pool di cache in ZFS o Btrfs invece ce l'hanno. Se la protezione end-to-end dei dati è la priorità assoluta, Unraid non è la piattaforma giusta e conviene guardare altrove.

**Solo x86_64.** Niente Raspberry Pi o ARM. Il boot tradizionale è da chiavetta USB con licenza legata al GUID del dispositivo; dalla 7.3.0 (maggio 2026) si può avviare da NVMe, SSD o eMMC interni, con licenza legata al TPM della scheda madre.

## La prova gratuita di 30 giorni, senza carta di credito

Prima di pagare puoi provare Unraid per 30 giorni con tutte le funzioni e senza limite di dispositivi. La prova si può estendere due volte da 15 giorni, per un totale di 60, e non richiede carta di credito: serve un account Unraid e una connessione a internet al primo avvio per la validazione. Alla scadenza l'array si ferma, poi si compra la licenza o si chiede l'estensione.

Trenta giorni bastano per misurare la velocità di scrittura sul tuo hardware, capire quanti dischi ti servono davvero e verificare che Docker e le VM facciano quello che ti aspetti. È il modo più onesto di decidere tra Starter e Unleashed: conta i dispositivi quando la configurazione è completa, non prima.

👉 [Avvia la prova gratuita di 30 giorni dalla pagina prezzi Unraid](https://unraid.net/pricing?via=a68991)

## Chi non dovrebbe comprare Unraid

Ci sono due profili per cui i $49-$249 non hanno senso.

Il primo è chi ha già sei o più dischi identici e vuole storage con checksum end-to-end. TrueNAS Community Edition è gratuito, costruito su pool ZFS con verifica e riparazione automatica dei blocchi, e in quel caso offre più protezione a costo zero. Il prezzo da pagare è la pianificazione: i pool ZFS vanno progettati prima, con dischi della stessa dimensione, mentre Unraid è fatto per il cassetto dei dischi misti.

Il secondo è chi vuole un sistema pronto da accendere. Unraid è un sistema operativo da configurare: porte, percorsi, variabili dei container, dischi da assegnare. Chi cerca un'appliance la trova altrove.

Unraid vince quando lo storage cresce in modo opportunistico: un disco da 4 TB oggi, uno da 14 TB fra sei mesi, senza ricostruire nulla.

## Domande frequenti sul prezzo di Unraid

**Unraid si paga in euro?**
La pagina ufficiale espone i prezzi in dollari USA. Non risulta un listino in euro: la conversione dipende dal metodo di pagamento e dalla eventuale imposta applicata al checkout.

**È un abbonamento?**
No. La licenza è perpetua e si paga una volta. I $36 annui riguardano solo gli aggiornamenti di Starter e Unleashed dopo il primo anno incluso, e sono facoltativi.

**Cosa succede se non rinnovo?**
Continui a usare la versione installata, ricevi le patch della tua minor version finché è supportata e non ottieni nuove funzioni né major release. La licenza non scade e i dati restano al loro posto.

**Posso spostare la licenza su un altro server?**
Sì. Il primo trasferimento è possibile in qualsiasi momento; i successivi una volta ogni 12 mesi tramite procedura automatica. Per fasi più ravvicinate serve contattare il supporto con i GUID vecchio e nuovo.

**Ci sono sconti o codici promozionali attivi?**
Alla data della verifica la pagina prezzi ufficiale non pubblica sconti: i coupon che circolano sui siti di aggregatori non sono confermati da Unraid e non vanno dati per validi. L'unica offerta ufficiale è la prova gratuita di 30 giorni.

**Qual è l'ultima versione inclusa?**
Unraid 7.4.1, la stabile corrente al 21 dicembre 2026. Con una licenza attiva puoi installarla subito, indipendentemente dal piano scelto.

## Come scegliere in trenta secondi

Conta i dischi che collegherai davvero, cache e parità comprese. Sei o meno: **Starter da $49**. Sette o più, o pool di cache multipli: **Unleashed da $109**. Più di cinque anni di aggiornamenti che vuoi continuare a ricevere: **Lifetime da $249**, che rispetto a Unleashed diventa la scelta più economica già dal quinto anno.

Prima di pagare, due controlli: prova la configurazione completa nei 30 giorni gratuiti, così il conteggio dei dispositivi è definitivo, e decidi subito il piano finale, perché un upgrade successivo costa qualche dollaro in più del prezzo di listino.

👉 [Apri la pagina prezzi Unraid e scegli il piano giusto per il tuo server](https://unraid.net/pricing?via=a68991)
