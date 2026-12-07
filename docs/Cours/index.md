## Chronologie du cours

[page d'accueil](https://ineskkk.github.io/mp2i-pv/)

[exercices de cours](exocours.pdf), [réponses aux exercices de cours](repexocours.pdf)

### septembre
#### 2 septembre 2026

* présentation rapide de ce qu'est l'informatique;
* introduction à la ligne de commande
* introduction au SGF
* commandes liées au SGF : `pwd`, `cd`, `ls`, `mkdir`, `rmdir`, `cp`,
  `mv`, `rm`
* i-nœuds, commande `ls -i`
* répertoires comme entité structurante pour le passage du tableau
  d'i-nœuds à l'arborescence du SGF
* liens physiques et liens symboliques; commandes `ln` et `ln -s`

#### 3 septembre 2026

* exemple de création d'un faux gros fichier; code: [bigfile.c](code/bigfile.c)
* espace d'adressage
* droits sur les fichiers : consultation, signification et modification
* caractérisation d'un langage de programmation: paradigmes
  (POO/impératif/fonctionnel)
* graphe de flot de contrôle d'un programme
* compilation vs. interprétation
* types : définition, taille, conversions explicite et implicite, typage fort vs. typage faible

#### 7 septembre 2026

* types : typage statique vs. typage dynamique
* identifiants dans les langages de programmation
* bases de `C` : compilation
* bases de `C` : flot d'un programme `C` et rôle de la fonction `main`
* identifiants en `C` : règles
* variables en `C` : déclaration, affectation, portée; code :
  [reutilisation_identifiant.c](code/reutilisation_identifiant.c)
* constantes littérales en `C`

#### 9 septembre 2026

* constantes symboliques en `C`
* fonctions en `C`: invocation/appel, syntaxe
* fonctions en `C`: passage par valeurs, variables locales, valeur de
  retour; code : [passage_par_valeurs.c](code/passage_par_valeurs.c)
* types en `C`: `int`, `unsigned int`, `int8_t`, `int32_t`, `int64_t`,
  `uint8_t`, `uint32_t`, `uint64_t`
* bit de poids fort / bit de poids faible
* complément à 2
* opérations sur les entiers
* structures de contrôle de `C`: conditionnelles, boucles
  conditionnelles, boucles inconditionnelles

#### 12 septembre 2026

* norme IEEE 754 pour les nombres à virgule flottante en double
  précision
* opérations sur les doubles, problèmes de précision et erreurs d'arrondi
* opérations entre doubles et entiers
* booléens
* introduction à l'algorithmique
* conception d'un algorithme: entrée, sortie, problème de décision
* correction: terminaison, correction partielle et totale; code :
  [plus_grande_puissance_de_2.c](code/plus_grande_puissance_de_2.c) /
  [plus_grande_puissance_de_2.ml](code/plus_grande_puissance_de_2.ml)
* efficacité: complexité temporelle, complexité spatiale
* indécidabilité du problème de l'arrêt
* terminaison : définition des variants de boucle

#### 14 septembre 2026

* preuve de terminaison par variant de boucle et par variant d'appel; 
  code : [factorielle.c](code/factorielle.c) /
  [factorielle.ml](code/factorielle.ml) /
  [nb_chiffres_base10.c](code/nb_chiffres_base10.c) /
  [nb_chiffres_base10.ml](nb_chiffres_base10.ml) / [dichotomie.c](code/dichotomie.c)
* correction : définition des invariants de boucle
* preuve de correction par invariant de boucle
* preuve de correction par récurrence

#### 16 septembre 2026

* gestion de la mémoire en `C` : tableau (déclaration, initialisation)
* définition des pointeurs
* valeur, contenu et déréférencement d'un pointeur
* obtenir une valeur de type pointeur : `NULL`, adresse d'une variable

#### 21 septembre 2026

* obtenir une valeur de type pointeur : allocation mémoire avec `malloc`
* libération mémoire avec `free`
* pile d'appel d'un processus; code :
  [pile_tas1.c](code/pile_tas1.c) / [pile_tas2.c](code/pile_tas2.c) [pile_tas3.c](code/pile_tas3.c)
* bloc d'activation d'un appel
* tas d'un processus; code : [pile_tas4.c](code/pile_tas4.c)
* passage d'un pointeur en paramètre; code :
  [mise_a_42.c](code/mise_a_42.c)
* tableaux et fonctions; code :
  [parametre_tableau.c](parametre_tableau.c) / [retour_tableau.c](retour_tableau.c)


#### 23 septembre 2026

* tableaux et pointeurs (unidimensionnels et multidimensionnels) comme
  paramètres d'une fonction; code :
  [tableaux_multidim.c](code/tableaux_multidim.c),
  [pb_tableaux_pointeurs.c](code/pb_tableaux_pointeurs.c),
  [dimensions_incompatibles.c](code/dimensions_incompatibles.c)
* arguments du `main`; code :
  [arguments_du_main.c](code/arguments_du_main.c)
* * types structurés en `C` : définition (`struct`), déclaration,
  initialisateur

#### 30 septembre 2026

* compter des opérations en itératif et en récursif
* ordres de grandeurs : grand O

### octobre (distanciel)

#### 6 octobre 2026

* ordres de grandeurs : $\Theta$, $\Omega$
* comparaisons et calculs des ordres de grandeurs habituels
* comment définir les tailles des entrées; code : [tri_bulle.c](code/tri_bulle.c)

#### 8 octobre 2026

* types structurés et fonctions; code :
  [quadrilatere.c](code/quadrilatere.c)
* structures auto-référencées : listes chaînées; code :
  [liste_chainee1.h](code/liste_chainee1.h) / [liste_chainee1.c](code/liste_chainee1.c)
* listes chaînées en `C` avec une tête; code :
  [liste_chainee2.h](code/liste_chainee2.h) / [liste_chainee2.c](code/liste_chainee2.c)

#### 12 octobre 2026

* complexités dans le pire et le meilleur des cas (définition)
* Schéma général de calcul d'une complexité
* étude de la complexité temporelle du tri bulle: meilleur des cas et
  pire des cas; code : [tri_bulle.c](code/tri_bulle.c)
* étude de la complexité temporelle de la recherche dichotomique: meilleur des
  cas et pire des cas; code : [dichotomie.c](code/dichotomie.c)


#### 15 octobre 2026

* mot-clef `typedef` en `C`

### novembre

#### 2 novembre 2026

* étude de la complexité temporelle du tri fusion; code : [tri_fusion.c](code/tri_fusion.c)
* introduction à `OCaml` : immuabilité, expressions
* compilation et exécution `OCaml` : `OCamlc`, `OCamlopt`, REPL
* types primitifs `OCaml`
* définitions de variables
* expressions conditionnelles

#### 4 novembre 2026

* expressions `let` et portée
* annotation de types
* fonctions anonymes
* fonctions permettant de passer d'un type à un autre


#### 9 novembre 2026

* définition d'une fonction
* sémantiques dynamique et statique des fonctions
* curryfication
* fonctions récursives; code : [factorielle.ml](code/factorielle.ml) /
  [pair_impair.ml](code/pair_impair.ml) / [compte.ml](code/compte.ml)
  / [compte_rt.ml](code/compte_rt.ml)
* polymorphisme

#### 16 novembre 2026

* constructeur de liste (`::`), listes littérales; code : [longue_liste.ml](code/longue_liste.ml)
* filtrage par motifs de listes
* fonctionnement du filtrage

#### 18 novembre 2026

* filtrage profond, disjonction de motif
* exemples filtrage par motifs de listes; code :
  [pattern_matching.ml](code/pattern_matching.ml)
* types algébriques: types énumérés sans valeur; code : [mois.ml](code/mois.ml)
* portée des constructeurs des types énumérés

#### 23 novembre 2026

* motifs de filtrage pour les types énumérés
* enregistrements et leurs motifs

#### 25 novembre 2026

* $n$-uplets et leurs motifs
* types énumérés embarquant des données
* motifs de filtrage des types énumérés embarquant des données;
  code : [figure.ml](code/figure.ml) / [liste_entiers_flottants.ml](code/liste_entiers_flottants.ml)

#### 30 novembre 2026

* début des structures de données
* interface des tableaux de taille variable; code :
  [vartab.h](code/vartab.h) /
  [main_tableaux_de_taille_variable.c](code/main_tableaux_de_taille_variable.c)
  /
  [tableaux_de_taille_variable.h](code/tableaux_de_taille_variable.h)
  / [tableaux_de_taille_variable.c](code/tableaux_de_taille_variable.c)
* interface des piles; code : [stack.h](code/stack.h) / [main_stack.c](code/main_stack.c) / [stack_array.h](code/stack_array.h) / [stack_array.c](code/stack_array.c) / [stack_list.h](code/stack_list.h) / [stack_list.c](code/stack_list.c)

### décembre

#### 2 décembre 2026

* exemple d'utilisation de pile : calculatrice en polonaise inverse;
  code : [polonaise.ml](code/polonaise.ml)
* interface d'une file; code : [queue.h](code/queue.h) /
  [main_queue.c](code/main_queue.c) /
  [queue_list.h](code/queue_list.h) /
  [queue_list.c](code/queue_list.c)
