# antiquitenumerique

Modèle de Fichier RDG README --- Général --- Version: 0.1 (2022-11-22) 

Ce fichier README a été généré le [2026-12-08] par [Marianne Ollivier].

Dernière mise-à-jour le : [2026-12-30].

# INFORMATIONS GENERALES

## Titre du jeu de données : Exemplier du corpus sur le mémoire de Marianne Ollivier, *Dynamique familiale et christianisme en Afrique du Nord, IIe - Ve siècle.*

## Description : 
 Corpus de sources en latin avec leurs traductions française, encodés en markdow et en XML-TEI. Corpus utilisé dans l'étude des dynamiques familiales en Afrique du Nord du IIe au Ve siècle.
## DOI: Non applicable
 
## Adresse de contact : marianne.ollivier@univ-lyon2.fr
 

# INFORMATIONS METHODOLOGIQUES

## Description des sources et méthodes utilisées pour collecter et générer les données :
 - Extraits relevés dans des éditions et traductions publiées, référencées dans l’élément `sourceDesc` de chaque fichier (éditeur scientifique, lieu, maison d’édition, date).
- Corpus réparti entre Tertullien, Cyprien de Carthage, Augustin d’Hippone et les Passions des martyrs africains.
- Extrait selectionné en fonction du vocabulaire utilisé, mis en avant dans les textes.
## Méthodes de traitement des données :
- Un dossier par auteur ou par genre, puis un dossier par œuvre.
- Encodage en XML-TEI : un `teiHeader` pour les métadonnées, une division (`div type="section"`) par extrait, un paragraphe latin (`xml:lang="la"`) et sa traduction (`xml:lang="fr"`).
- Encodage en Markdonw.
- `persName` balise les noms de personnes ; `emph` met en évidence des termes, notamment le vocabulaire de la famille (*puella*, *pater*, *frater*, *uxor*, *uirgo*…).
- Analyse du corpus (`data/introduction_au_corpus.md`) et bibliographie produites avec l’aide de Mistral Medium 3.5 (skills *deep-research* et *document-review*). Les prompts sont conservés dans `prompts/`.

## Procédures d’assurance-qualité appliquées sur les données :
- Contrôle de la syntaxe XML (30/12/2026): 34 fichiers bien formés sur 34.
- Relecture des textes et des traductions par rapport aux éditions : en cours.
- Vérification des contenus produits avec l'IA (encodage, analyses, bibliographie) : en cours.

## Autres informations contextuelles :
- Les fichiers en XML-TEI se lisent avec tout éditeur de texte ; un éditeur XML facilite la validation.

# APERCU DES DONNEES ET FICHIERS
## Convention de nommage des fichiers :
- Dossiers : nom de l’auteur ou du genre, puis titre de l’œuvre.
- Fichier de texte : `text.xml` et `text.md`.
- Journal : date au format `AAAA-MM-JJ.md`.

## Arborescence/plan de classement des fichiers :
```
antiquitenumerique/
├── README.md
├── data/
│   ├── introduction_au_corpus.md   analyse chronologique du corpus
│   ├── suivi.md                    (vide)
│   └── corpus_textes/
│       ├── Augustin d'Hippone/     9 oeuvres
│       ├── Tertullien/             11 oeuvres
│       ├── Cyprien de Carthage/    6 œuvres
│       └── Passions/               8 oeuvres
├── journal/                        suivi daté du projet
└── prompts/                        prompts utilisés avec l’IA
```

# INFORMATIONS SPECIFIQUES AUX DONNEES POUR : [data/corpus_textes]

## Liste des variables/entêtes de colonne :
Le corpus est textuel et non tabulaire : les variables sont les éléments et attributs XML-TEI. Unités de mesure et séparateur décimal : non applicable
| Elément ou attribut | Nom lisible | Description | Valeurs ou format |
|---|---|---|---|
| `title`| Titre | Titre de l'oeuvre, de l'édition ou de la collection | Texte libre |
| `author`| Auteur | Auteur de la source | Texte libre |
| `publisher`, `pubPlace`| Editeur, lieu | Publication du fichier ou de l'édition source | Texte libre |
| `date`| Date | Date du fichier, de l'eouvre ou de l'édition | Année ou intervalle `AAAA-AAAA`(ex. `208-212) | 
| `licence/@target`| `Licence | Licence indiquée pour le fichier | URL CC BY-NC-SA 4.0 |
| `availability/@status`| Disponibilité | Statut de diffusion | `free`|
| `bibl/type`| Type de référence | Edition ou traduction utilisée | `editions, `translations`|
| `editor/@role`| Rôle | Rôle du contributeur| `translator`|
| `respStmt`, `resp` | Responsabilité | Personne responsable et nature de sa contribution | Texte libre |
| `series`, `biblScope` | Collection, volume | Collection et tomaison de l’édition | Texte libre ; `unit="volume"` |
| `div/@type` | Extrait | Unité de découpage du corpus | `section` |
| `head/@type` | Intitulé | Titre ou sous-titre d’un extrait | `title_section`, `subtitle` |
| `p/@xml:lang` | Langue | Langue du paragraphe | `la` (latin), `fr` (français) |
| `persName` | Nom de personne | Personne citée dans le texte ou les métadonnées | Texte libre |
| `emph` | Terme mis en évidence | Notamment le vocabulaire de la famille | Texte libre |
| `note/@n` | Note | Note numérotée | Nombre entier |
    

## Code des valeurs manquantes : 
Aucun code n’est défini : une information absente correspond à un élément ou un attribut non renseigné.

## Informations additionnelles : 
- Les passages coupés sont signalés par `(…)` ou `(...)`.
- Un extrait ne contient pas toujours le même nombre de paragraphes en latin et en français.
- Les fichiers Markdown rendent `emph` en italique et `persName` en gras.
  
# PARTAGE ET REUTILISATION
- Licence indiquée dans les fichiers XML : [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- Les éditions et traductions reproduites restent soumises aux droits de leurs auteurs et éditeurs.

