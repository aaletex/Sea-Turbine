# SEA Turbine – Turbina marina in CATIA V5

Progetto del corso di **Modellazione solida**, Gruppo 4: un modello CAD parametrico semplificato di una turbina marina bi-rotore ispirata a SeaGen.

Il modello comprende un palo di sostegno, una traversa e due rotori uguali. Ogni rotore ha mozzo, ogiva, due pale, navicella, cono di coda, albero, supporti e il gruppo moltiplicatore-generatore. I rotori stanno a ±11500 mm dall'asse del palo.

## Consegne richieste dalla traccia

1. **Struttura di prodotto** con codifica di componenti e sottoassiemi.
2. **Un componente dettagliato** in più, preso dal [sito di riferimento](https://3d.energyencyclopedia.com/marine/current_turbine), con misure stimate.
3. **Skeleton e parametri** usati come riferimento da tutto il modello.
4. **Varianti di prodotto** ottenute cambiando la distanza asse palo – asse rotore e il diametro dell'albero.

## Contenuto della repo

| Percorso | Contenuto |
| --- | --- |
| `docs/SeaTurbine_traccia_e_tavole.pdf` | Traccia del progetto e 5 tavole quotate (assieme, rotore e navicella, mozzo, pala, palo e traversa) |
| `docs/note_modellazione_pala.pdf` | Note del docente sulla pala fatta con Solido multisezione |
| `docs/SEA_Turbine_skeleton_e_compiti.pdf` | Struttura di prodotto con codici ST4 e divisione del lavoro tra i 4 membri |
| `dati/profili_pala.xlsx` | Punti X, Y, Z dei 6 profili NACA della pala (fogli S1–S6) |
| `CATIA/000_Assieme/` | Assieme principale e skeleton generale (ST4-000, ST4-001) |
| `CATIA/100_Struttura/` | Palo e traversa (ST4-1xx) |
| `CATIA/200_Rotore/` | Sottoassieme rotore, skeleton rotore e i suoi componenti (ST4-2xx) |

## Struttura di prodotto

Il gruppo rotore si modella una volta sola e si inserisce due volte nell'assieme, come Rotore_1 e Rotore_2.

```
ST4-000 Turbina marina (assieme)
├─ ST4-001 Skeleton generale        terne, parametri, formule, publication
├─ ST4-100 Struttura
│  ├─ ST4-101 Palo (pos. 1)
│  └─ ST4-102 Traversa (pos. 2)
└─ ST4-200 Gruppo rotore  ×2
   ├─ ST4-201 Skeleton rotore
   ├─ ST4-211 Mozzo (5)
   ├─ ST4-212 Ogiva (6)
   ├─ ST4-213 Pala (7)  ×2
   ├─ ST4-221 Navicella (3)
   ├─ ST4-222 Cono di coda (4)
   ├─ ST4-223 Albero principale (12)
   ├─ ST4-224 Supporto cuscinetto (13)  ×2
   ├─ ST4-230 Gruppo moltiplicatore-generatore (14), componente dettagliato
   └─ Viti, dadi, rosette e spine (8–11) dal catalogo ISO di CATIA
```

## Parametri di riferimento

Tutti i parametri stanno nello skeleton generale ST4-001. I due di variante sono in grassetto.

| Parametro | Valore (mm) | Significato |
| --- | --- | --- |
| **L_rot** | 11500 | Distanza asse palo – asse rotore |
| **D_albero** | 500 | Diametro dell'albero principale |
| Y_rot | −4000 | Piano delle pale rispetto all'asse del palo (da confermare) |
| R_tip | 8000 | Raggio del rotore |
| D_nav | 2200 | Diametro della navicella |
| D_palo / D_collare | 3000 / 3500 | Palo e collare |

Terna globale: origine sull'asse del palo alla quota degli assi dei rotori. X lungo la traversa, Y nel verso della corrente, Z verso l'alto.

## Divisione del lavoro

| Persona | Parti | Compiti |
| --- | --- | --- |
| 1 – Skeleton e integrazione | Palo, Traversa | Struttura di prodotto, skeleton ST4-001 e ST4-201, posizionamento dei rotori, varianti con Design Table, assieme e distinta |
| 2 – Pala | Pala, Ogiva | Import dei profili con macro Excel, multisezione, radice Ø800, flangia con 16 fori Ø33 |
| 3 – Mozzo e trasmissione | Mozzo, Albero, Supporti, viteria | Giunto pala-mozzo con viti M30 dal catalogo, albero e supporti legati a D_albero |
| 4 – Navicella e componente dettagliato | Navicella, Cono di coda, Gruppo 14 | Moltiplicatore e generatore dettagliati, accoppiati all'albero a Y 4000 |

## Regole di lavoro

- **Nomi file uguali ai codici**, per esempio `ST4-213_Pala.CATPart`. Non rinominate i file fuori da CATIA, altrimenti si rompono i link.
- **Ogni parte prende riferimenti solo dallo skeleton**, mai da un'altra parte (Paste Special > As Result With Link).
- **Un file alla volta per persona.** Fate `git pull` prima di aprire CATIA e fate commit e push appena chiudete.
- I file CATIA sono binari e git non sa unirli: se due persone modificano lo stesso file, una delle due modifiche va persa.

## Note sul file dei profili

- Nel foglio **S5** i dati partono dalla riga 22. Spostateli in alto prima di lanciare la macro.
- In ogni foglio i punti 1–31 sono il dorso, dal bordo d'attacco al bordo d'uscita. I punti 32–60 sono il ventre senza i due estremi: la spline del ventre va chiusa sui punti 1 e 31.
- I profili sono già ruotati e posizionati: Z è il raggio dall'asse del rotore e il centro di rotazione è al 30% della corda.
