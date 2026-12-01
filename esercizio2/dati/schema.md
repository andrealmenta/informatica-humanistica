# Schema della collezione

La scheda del dataset: i campi di ogni record, con tipo, obbligo, ambito, regola di compilazione e corrispondenza in Dublin Core e in CIDOC-CRM e LRMoo.
È la stessa tabella del file `schema.csv`, scritta in Markdown.

| Campo | Tipo | Obbligatorio | Si applica a | Vocabolario o regola | Dublin Core | CIDOC-CRM e LRMoo |
| --- | --- | --- | --- | --- | --- | --- |
| `id` | Identificativo univoco | sì | tutti | OGG-0001… per gli oggetti, TXT-0001… per i testi | `dc:identifier` | `URI della risorsa: res:<id>` |
| `tipo` | vocabolario | sì | tutti | oggetto, testo | `dc:type` | `determina la classe RDF` |
| `classe_rdf` | vocabolario | sì | tutti | crm:E22_Human-Made_Object per gli oggetti, lrmoo:F2_Expression per i testi |  | `rdf:type` |
| `titolo` | Stringa | sì | tutti | Titolo proprio o attribuito per l'identificazione del contenuto dell'oggetto o del testo | `dc:title` | `crm:P102_has_title` |
| `autore` | Stringa | no | tutti | Forma normalizzata del nome dell'autore o attribuzione di responsabilità secondo VIAF | `dc:creator` | `crm:P108i_was_produced_by > crm:E12_Production > crm:P14_carried_out_by` |
| `anno` | Intero | no | tutti | Numero intero; anni negativi per le date a.C. | `dc:date` | `crm:P4_has_time-span dell'evento di produzione` |
| `datazione` | Stringa | sì | tutti | Formule di Scrinium (es. «metà del XVI secolo») | `dc:date` | `crm:E52_Time-Span con la formula come etichetta` |
| `luogo` | Stringa | no | tutti | Forma normalizzata secondo GeoNames | `dc:coverage` | `crm:P7_took_place_at dell'evento di produzione` |
| `tipologia` | Vocabolario | sì | tutti | Elenco chiuso: oggetti Libro corale, Miniatura; testi Poesia, Lauda, Sequenza | `dc:type` | `crm:P2_has_type` |
| `soggetti` | Vocabolario | no | tutti | Nuovo soggettario BNCF | `dc:subject` | `oggetti: crm:P62_depicts; testi: crm:P129_is_about` |
| `materia` | Vocabolario | no | oggetti | Vocabolario ICCD di materia e tecnica | `dc:format` | `crm:P45_consists_of; crm:P32_used_general_technique` |
| `forma` | Stringa | no | testi | Forma metrica (es. «Terzine di endecasillabi») |  | `crm:P2_has_type (forma metrica)` |
| `descrizione` | Stringa | sì | tutti | Una o due frasi | `dc:description` | `crm:P3_has_note` |
| `licenza` | Vocabolario | sì | tutti | Licenze Creative Commons (CC0, CC BY, CC BY-SA) o Pubblico dominio | `dc:rights` | `crm:P104_is_subject_to > crm:E30_Right` |
| `testo` | Stringa | sì | testi | Trascrizione integrale da Biblioteca italiana; un verso per riga |  | `crm:P190_has_symbolic_content` |
| `immagine` | Stringa | no | tutti | Percorso del file nella cartella immagini/ |  | `crm:P138i_has_representation` |
| `alt` | Stringa | sì, se c'è l'immagine | tutti | Una frase che descrive che cosa si vede |  | `crm:P3_has_note della rappresentazione` |
| `crediti` | Stringa | sì, se c'è l'immagine | tutti | Fonte e licenza dell'immagine |  | `crm:P104_is_subject_to della rappresentazione` |
