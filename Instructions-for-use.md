**Extended-Inputbox** est une extension MediaWiki qui enrichit les balises de l'extension [InputBox](https://mediawiki.org/wiki/Extension:InputBox) (les balises `<inputbox>`). Elle permet de créer des formulaires en fenêtre modale comportant plusieurs champs (InputBox ne permettait qu'une entrée), dont les valeurs sont réutilisables dans le nom de la page, le préchargement ou le résumé.

**Fonctionnalités clés :**

- Génération de formulaires OOUI en fenêtre modale
- Champs de plusieurs types : texte, zone de texte, liste déroulante, boutons radio, cases à cocher
- Champs obligatoires et affichage conditionnel de certains champs
- Remplacement des variables (`$1`, `$2`, etc.) dans `page`, `preload`, `default` et `summary`
- Publication automatique via l'API, sans passer par l'interface d'édition (`skip-edit=yes`)
- Personnalisation de l'apparence du bouton (couleur de fond, couleur de bordure) façon Codex/OOUI
- Page spéciale `Spécial:Extended-Inputbox` : un constructeur visuel qui génère le code à votre place

## Prérequis

- MediaWiki 1.39 ou supérieur
- L'extension [InputBox](https://www.mediawiki.org/wiki/Extension:InputBox) installée et activée

## Exemple minimal

Cet exemple ouvre un formulaire, demande le titre de la nouvelle page et la crée sous le préfixe `Brouillon:`. Le premier champ correspond à `$1` ; `page=$1` est donc remplacé par sa valeur.

```wikitext
<inputbox>
type=create
prefix=Brouillon:
page=$1
buttonlabel=Créer un brouillon
popup-title=Créer un brouillon
popup-field=titre|text|Titre du brouillon|||yes
</inputbox>
```

> **Attention** : la valeur des champs n'est pas interprétée par MediaWiki dans `page=` : utilisez `$1`, `$2`, etc. ou définissez l'ordre avec `preload-params`.

## Syntaxe des paramètres

Toutes les options d'origine d'InputBox (`type`, `page`, `prefix`, `preload`, `buttonlabel`, `default`, `summary`, etc.) **restent fonctionnelles**. Les paramètres propres à l'extension utilisent le préfixe `popup-` (pour le formulaire) ou `button-` (pour l'apparence du bouton).

| Paramètre | Requis | Description |
|---|---|---|
| `popup-title` | Non | Titre affiché dans l'en-tête de la fenêtre. |
| `popup-text` | Non | Texte d'introduction affiché au-dessus des champs. Il doit être associé à `popup-title` ou à au moins un `popup-field`. |
| `popup-field` | Non | Déclaration d'un champ du formulaire (voir [ci-dessous](#structure-dun-champ-popup-field)). Peut être répété. |
| `preload` | Non | Modèle à charger comme *trame* de contenu (paramètre standard d'InputBox). `popup-preload` est obsolète. |
| `preload-params` | Non | Liste **ordonnée** de noms de champs séparés par des virgules (ex. : `titre,categorie`) qui détermine le remplacement de `$1`, `$2`… Alias : `popup-preload-params`, `preloadparams`. Si ce paramètre est absent, l'ordre des `popup-field` est utilisé. |
| `skip-edit` ou `popup-skip-edit` | Non | Si la valeur est `yes`, la page est publiée immédiatement via l'API à la validation de la fenêtre. Nécessite une fenêtre (au moins `popup-title` ou un `popup-field`). |
| `required-marker` | Non | Remplace le marqueur visuel des champs obligatoires (ex. : `(obligatoire)`). Laissez la valeur vide pour ne pas l'afficher ; le défaut dépend de la traduction du wiki. Alias : `popup-required-marker`. |
| `button-bgcolor` (ou `button-bg`) | Non | Couleur de **fond** du bouton (voir [Personnalisation du bouton](#personnalisation-du-bouton)). |
| `button-border-color` (ou `button-border`) | Non | Couleur de **bordure** du bouton (voir [Personnalisation du bouton](#personnalisation-du-bouton)). |

## Structure d'un champ (popup-field)

Chaque ligne `popup-field` accepte jusqu'à 6 arguments séparés par des barres verticales (`|`) :

```text
popup-field=nom|type|libellé|options|show-if|required
```

Seuls `nom`, `type` et `libellé` sont obligatoires. Conservez les séparateurs vides (`||`) pour atteindre un argument situé plus loin dans la liste.

| Position | Nom | Description |
|---|---|---|
| 1 | `nom` | Identifiant du champ ; il sert dans `show-if` et `preload-params`. Évitez les doublons. |
| 2 | `type` | `text` (ligne simple), `textarea` (zone multi-lignes), `select` (liste déroulante), `radio` (boutons à choix unique) ou `checkbox` / `checkboxes` (cases à cocher à choix multiples). |
| 3 | `libellé` | Intitulé affiché au-dessus du composant. |
| 4 | `options` | Valeurs séparées par des virgules pour `select`, `radio` et `checkbox` ; valeur initiale (texte simple) pour `text` et `textarea`. |
| 5 | `show-if` | *(optionnel)* Condition de visibilité, sous la forme `show-if:champ=valeur`. `&` signifie ET, `,` signifie OU. |
| 6 | `required` | *(optionnel)* `yes` rend le champ obligatoire. Toute autre valeur (ou l'absence de segment) le laisse facultatif. |

> **Attention** : les virgules séparent les options et les barres verticales séparent les arguments : une option ne peut donc pas contenir ces caractères.

Ce format volontairement court n'offre pas de valeur présélectionnée pour `select`/`radio`/`checkbox`, ni de texte indicatif (« placeholder »), d'aide contextuelle ou de contrainte de longueur :

- un `select` ou un `radio` s'ouvre toujours sur son premier choix ;
- un `checkbox` démarre toujours sans case cochée ;
- les valeurs cochées d'un `checkbox` sont toujours jointes avec `, `.

## Traitement des variables ($1, $2, ...)

L'ordre des noms dans `preload-params` détermine le numéro des variables :

- la valeur du 1er champ remplace `$1` ;
- la valeur du 2e champ remplace `$2`, et ainsi de suite.

Les substitutions s'effectuent dans le nom de la page (`page`), dans le corps du texte (`preload`), ainsi que dans le résumé de modification (`summary`) et le titre de section (`default`). Elles se font en une seule passe : une valeur contenant elle-même `$2` n'est pas re-substituée, et `$10` et suivants sont gérés.

> **Attention** : un champ `checkbox` renvoie la liste des cases sélectionnées séparées par une virgule et une espace : `case 1, case 2, …`

## Exemple avec liste, condition et préchargement

Le modèle `Modèle:Préchargement fiche` peut employer `$1` et `$2`. Ici, ils reçoivent respectivement `titre` et `categorie`, car cet ordre est déclaré explicitement.

```wikitext
<inputbox>
type=create
page=$1
preload=Modèle:Préchargement fiche
preload-params=titre,categorie
buttonlabel=Créer la fiche
popup-title=Nouvelle fiche
popup-text=Renseignez les informations ci-dessous.
popup-field=titre|text|Titre|||yes
popup-field=categorie|select|Catégorie|Histoire,Géographie,Sciences||yes
popup-field=periode|text|Période||show-if:categorie=Histoire|non
</inputbox>
```

Le dernier champ n'est visible que lorsque « Histoire » est sélectionné.

## Exemple avec cases à cocher

```wikitext
<inputbox>
type=create
page=$1
buttonlabel=Signaler un problème
popup-title=Signaler un problème
popup-field=titre|text|Titre du signalement|||yes
popup-field=categories|checkbox|Catégories concernées|Contenu,Mise en forme,Source
popup-field=details|textarea|Détails
</inputbox>
```

## Publication directe (sans écran d'édition)

Ajoutez `skip-edit=yes` pour publier la page dès la validation de la fenêtre. Il est recommandé de fournir un `preload` : son contenu est récupéré, puis les variables `$1`, `$2`, etc. y sont remplacées avant l'enregistrement.

```wikitext
<inputbox>
type=create
page=$1
preload=Modèle:Préchargement annonce
preload-params=titre,texte
skip-edit=yes
buttonlabel=Publier l'annonce
popup-title=Nouvelle annonce
popup-field=titre|text|Titre|||yes
popup-field=texte|textarea|Texte|||yes
</inputbox>
```

Sans `skip-edit=yes`, l'utilisateur est redirigé vers l'éditeur MediaWiki, avec le préchargement et les paramètres fournis par le mécanisme standard d'InputBox.

**Garde-fous de la publication directe :**

- une page déjà existante n'est **jamais remplacée** (création uniquement ; un message l'indique) ;
- une confirmation est demandée, avec l'affichage de la page cible ;
- les pages de l'espace `MediaWiki:` et les pages en `.js`, `.css` ou `.json` sont refusées.

## Exemple : signalement avec publication directe

```wikitext
<inputbox>
type=commenttitle
page=Vikidia:Alerte/{{CURRENTYEAR}}_{{CURRENTMONTH}}
buttonlabel=Demander un blocage
default=Demande de blocage de {{u|$1}}
skip-edit=yes
popup-title=Signalement d'utilisateur
popup-text=Remplis le formulaire ci-dessous pour poster automatiquement la demande.
preload=User:Célian/Brouillon/Preload-Alertes
preload-params=user,motif
popup-field=user|text|Nom de l'utilisateur|||yes
popup-field=motif|textarea|Motif du signalement|||yes
</inputbox>
```

## Prise en charge de la signature (`~~<noinclude></noinclude>~~`)

Dans les modèles de préchargement, l'usage de `~~<noinclude></noinclude>~~` évite que le modèle ne signe lors de sa propre création.

Lorsqu'une publication directe est exécutée (`skip-edit=yes`), le script nettoie automatiquement les balises `<noinclude></noinclude>` avant la soumission de la requête API. Le texte transmis contient alors `~~<noinclude></noinclude>~~` brut, ce qui permet à MediaWiki d'insérer la signature de l'utilisateur actif.

## Mots magiques dans preload et default

Les mots magiques `{{CURRENTYEAR}}`, `{{CURRENTTIME}}`, etc. sont toujours exprimés en UTC, comme dans MediaWiki natif. Les variantes `{{LOCALYEAR}}`, `{{LOCALTIME}}`, etc. reflètent le fuseau horaire configuré par `$wgLocaltimezone` sur le wiki, et non celui du navigateur de la personne qui remplit le formulaire.

## Personnalisation du bouton

Le bouton du formulaire (généré par InputBox) peut être personnalisé pour reprendre l'apparence des boutons Codex/OOUI de Wikipédia, avec une couleur de fond et/ou de bordure au choix.

| Paramètre | Alias | Effet |
|---|---|---|
| `button-bgcolor` | `button-bg` | Couleur de fond du bouton. |
| `button-border-color` | `button-border` | Couleur de la bordure du bouton (2px). |

**Points importants :**

- La couleur du **texte du bouton n'est volontairement pas configurable** : elle est choisie automatiquement pour rester lisible sur la couleur de fond définie.
- Les couleurs acceptées sont : les codes hexadécimaux (`#3366cc`), `rgb()`/`rgba()`, `hsl()`/`hsla()` (y compris la syntaxe moderne, ex. `rgb(0 0 0 / 50%)`), ou les noms de couleur CSS (`teal`, `transparent`…).
- Si une valeur de couleur n'est pas reconnue comme valide, elle est ignorée et un message d'erreur s'affiche sous le formulaire pour prévenir l'éditeur de la page.
- Il est possible de ne définir que `button-bgcolor` (bouton plein), que `button-border-color` (bouton avec juste un contour), ou les deux ensemble.

**Exemple :**

```wikitext
<inputbox>
type=create
buttonlabel=Proposer un article
button-bgcolor=#1d9e75
button-border-color=#085041
default=Nouvelle page
</inputbox>
```

## Constructeur visuel : Spécial:Extended-Inputbox

La page spéciale `Spécial:Extended-Inputbox` (accessible aux utilisateurs disposant du droit de modification) permet de construire un bloc `<inputbox>` sans écrire le wikicode à la main, puis de l'insérer dans une page.

**Déroulé :**

1. **Construction** : renseignez les paramètres généraux (`type`, `page`, `buttonlabel`, `preload`, couleurs…) et ajoutez des champs avec « Ajouter un champ ». Les champs se réordonnent par glisser-déposer (via la poignée). Le wikicode est généré en direct.
2. **Chargement de la page cible** : saisissez le titre d'une page et cliquez sur « Charger la page ». Si elle n'existe pas, elle sera créée à la publication.
3. **Insertion** : placez le curseur dans la zone d'édition puis cliquez sur « Insérer ici ».
4. **Prévisualisation et publication** : « Prévisualiser » affiche le rendu de la page ; « Publier » l'enregistre.

**Fonctions utiles :**

- **Aperçu de la popup** : reproduit l'apparence de la fenêtre (champs, conditions, marqueur) sans rien publier.
- **Options avancées** (repliées par défaut) : marqueur de champ obligatoire, `hidden`, `skip-edit` et couleurs du bouton.
- **Mettre à jour / annuler après insertion** : après « Insérer ici », une barre permet de mettre à jour le bloc avec l'état actuel du constructeur, d'annuler l'ajout, ou de la fermer en gardant le bloc.
- **Modifier un formulaire existant** : les `<inputbox>` de la page chargée sont listés ; « Modifier dans le constructeur » les charge pour les éditer. Les lignes non gérées par le constructeur (`width=`, `break=`…) sont conservées.
- **Validation en direct** : avertissement pour une couleur invalide, un nom de champ dupliqué, un champ sans nom ou sans libellé, ou une barre verticale saisie dans un champ.
- **Copier le wikitexte** : bouton de copie dans le presse-papiers, utilisable sans avoir chargé de page.
- **Garde-fous** : avertissement avant de quitter avec du texte non publié, confirmation avant de remplacer le formulaire en cours, bouton « Réinitialiser le formulaire ».

Les vérifications propres à la page cible (protection, blocage, conflit de modification…) restent appliquées par MediaWiki lors de la publication et sont signalées dans l'interface.

## Migration depuis la version 2

Depuis la version 2.5, le format de `popup-field` passe de 12 à 6 segments : les segments `default`, `separator`, `placeholder`, `maxlength`, `minlength` et `help` ont été retirés.

```text
# v2
popup-field=nom|type|libellé|options|show-if|default|separator|required|placeholder|maxlength|minlength|help

# v2.5 et suivantes
popup-field=nom|type|libellé|options|show-if|required
```

`required` change donc de position (8e segment en v2, 6e depuis la v2.5). Pour mettre à jour une InputBox existante :

1. repérez la valeur du 8e segment (`required`) ;
2. reconstruisez la ligne avec les 6 premiers segments ;
3. la présélection d'un `select`/`radio`/`checkbox` n'est plus possible ;
4. déplacez dans `popup-text` ou dans le libellé les indications autrefois données par `placeholder`, `help`, `minlength` ou `maxlength` ;
5. le séparateur des cases cochées est désormais toujours `, `.

Après une mise à jour, purgez les pages qui utilisent l'extension et testez en particulier les InputBox générées par des modèles ainsi que les pages comportant plusieurs InputBox (la correspondance se fait dans l'ordre d'apparition).

---