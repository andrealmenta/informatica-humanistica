# Esercizio 2: una scheda, tutti i formati del modulo 2

Una pagina sola, scritta solo in HTML e CSS, senza JavaScript, che raccoglie quello che si è visto nel modulo 2 a partire da un testo della mia collezione: *Paradiso*, canto XXXIII (vv. 1-63) di Dante Alighieri.

La collezione: 12 libri corali miniati (dati dal Catalogo generale dei Beni Culturali, ICCD) e 3 testi di pubblico dominio, con 4 collegamenti motivati.

| Sezione della pagina | Lezione | Che cosa mostra |
| --- | --- | --- |
| La scheda | 6 | I metadati descrittivi e il testo, con i versi numerati dal CSS; lo schema e i dati completi da scaricare |
| Dublin Core | 7 | La corrispondenza campo per campo e il file XML, da vedere o scaricare |
| Edizione TEI | 8 | L'edizione nel browser, l'XML sorgente e il CSS da scaricare |
| Profilo lessicale | 8 | Parole, forme, varietà lessicale, parole frequenti, concordanze (Voyant Tools) e commento |
| Collegamenti in RDF | 9 | Il grafo dei collegamenti in SVG e le triple in Turtle, da scaricare |

## I file

| File | Che cosa contiene |
| --- | --- |
| `index.html` | La pagina |
| `stile.css` | Lo stile della pagina |
| `dati/schema.csv` | La scheda del dataset: i campi, con tipo, obbligo, vocabolario, Dublin Core e CIDOC-CRM/LRMoo |
| `dati/schema.md` | Lo stesso schema in Markdown |
| `dati/collezione.csv` | I dati completi in CSV, con la classe RDF di ogni record |
| `dati/collezione.json` | I dati completi in JSON, con i collegamenti |
| `dati/paradiso-33-dc.xml` | La scheda in Dublin Core |
| `dati/collegamenti.ttl` | La scheda e i collegamenti in RDF (Turtle) |
| `dati/oggetto.ttl` | Le triple scritte a mano per il Libro Corale B. 4 (lezione 9) |
| `tei/paradiso-33.xml` | L'edizione XML/TEI |
| `tei/paradiso-33.css` | Il foglio di stile dell'edizione |

## Fonti

- Libri corali: schede del Catalogo generale dei Beni Culturali (ICCD).
- Stabat Mater: Wikisource latina (la.wikisource.org, pagina «Stabat Mater», attribuita a Iacobus de Tuderto, cioè Jacopone da Todi), nella versione del Messale Romano del 1962 (sequenza della festa dei Sette Dolori della Beata Vergine Maria). Wikisource indica edizione e fonte come «incognita»: è un limite della trascrizione. Ho usato le prime 8 strofe.
- Salve Regina: Wikisource latina (la.wikisource.org, pagina «Salve, Regina», attribuita a Hermannus Contractus, cioè Ermanno il Contratto). Wikisource la data al XII secolo, mentre la tradizione la attribuisce a Ermanno (morto nel 1054): per questo la datazione è «XI-XII secolo». Anche qui edizione e fonte sono «incognita».
- Paradiso XXXIII, vv. 1-63: Wikisource italiana (https://it.wikisource.org/wiki/Divina_Commedia/Paradiso/Canto_XXXIII); testo controllato sulla pagina.

## Uso dell'intelligenza artificiale

Ho usato un assistente di intelligenza artificiale (Claude) per:

- adattare la struttura dell'esempio della professoressa (*Pianto antico*) alla mia collezione: pagina HTML, CSS, file Dublin Core, TEI e Turtle;
- convertire il mio schema (`modelloDati`) e i miei dati in `schema.csv`, `collezione.json` e `collezione.csv`;
- calcolare i numeri del profilo lessicale e preparare una prima versione del commento;
- proporre i collegamenti tra testi e oggetti.

Ho scelto io la collezione, i record e i testi; ho controllato i dati sulle schede ICCD, i numeri del profilo in Voyant Tools e ho riscritto il commento e le motivazioni dei collegamenti.
