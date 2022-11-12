# TP JUNIA 2022-2023


## Calculatrice

Use case

* Cas 1 : 11-1*3 => 8 (gestion priorité mathématique)
* Cas 2 : 10/0 => infinity mais on ne doit plus pouvoir saisir
* Cas 3 : On doit pas pouvoir chainer des opérateurs
* Cas 4 : Gestion du clavier est un plus
* Cas 5 : 0,3 - 1 => -0,7
* Cas 6 : effacement

---

## Elise Verhoest

### Meteo 17/20
* Tout est fonctionnel
* Bonne gestion de la casse
* Structure HTML: manque la balise form
* Display none pour masquer le git : aurait pu être fait en css
* Bien dans l’ensemble, certaines parties peuvent être refactorisé
* Assez peu de concepts de PF ont été utilisés

### Calculatrice 16/20
* Tout est fonctionnel, j’ai détecté une anomalie : on peut écrire plusieurs opérateurs à la suite
* Respect de priorité mathématique
* Lorsqu’on obtient infinity, on ne devrait plus pouvoir saisir

## HERBECQ Baptiste

### Meteo 16/20
* Tout est fonctionnel
* Mauvaise gestion de la casse
* Non utilisation du loader
* Bien dans l’ensemble, certaines parties peuvent être refactorisé
* Assez peu de concepts de PF ont été utilisés
* L’appel de getValue , mieux avec un addeventlistener

### Calculatrice	16/20
* Tout est fonctionnel
* On pourrait diminuer la duplication de code
* Non Respect de priorité mathématique
* Lorsqu’on obtient infinity, on ne devrait plus pouvoir saisir

## Ulysse DAHIEZ

### Meteo 15/20
* Bonne gestion de la casse
* Structure HTML: pas de gestion de la touche entrée (preventdefault)
* Switch unité ne fonctionne pas

### Calculatrice	16/20
* Utilisation de constructor Function ( = eval)
* Respect de priorité mathématique
* Lorsqu’on obtient infinity, on ne devrait plus pouvoir saisir
* Petit plus : utilisable partiellement au clavier mais défini sur window

## Ahmed BEN HADDOU

### Meteo 18/20
RAS

### Calculatrice	15/20
* Utilisation de constructor Function ( = eval)
* Non respect de priorité mathématique
* j’obtiens des NaN selon certaines opérations	
* Lorsqu’on obtient infinity, on ne devrait plus pouvoir saisir
* Duplication de code

## Habib BOUZGUENDA

### Meteo 18,5/20
RAS
Petit plus : animation et soumission clavier

### Calculatrice	19/20
RAS, Gestion clavier


## Yanis BENZIZOUN

### Meteo 16.5/20
Erreur calcul fahrenheit

### Calculatrice	16/20
* Non respect de priorité mathématique
* Duplication de code

## Matthieu LOUCHIE

### Meteo 16/20
Erreur calcul fahrenheit

### Calculatrice	20
* Non respect de priorité mathématique
* Duplication de code

## Ahmed ABOELNAGA

### Meteo 18,5/20
* Très bon découpage
* J’ai noté quelques mutations qui auraient pu être évitées
* Bonne gestion des cas d’erreur
* Concaténation => template string
* Bonne gestion du cas invite

### Calculatrice	19/20
Très bien

## Martin MILLE

### Meteo 17/20
* Spec ok
* Mutations

### Calculatrice	17/20
* Bon decoupage fonctionnel
* Non respect de priorité mathématique
* Dès qu’on efface la calc, le message d’erreur divide 0 s’affiche

## Bilal KADRI

### Meteo 19/20
* Specs ok
* Bon découpage

### Calculatrice	17/20
* Non respect de priorité mathématique
* Bonne gestion infinity
* On ne peut pas saisir de nombre décimaux sur le premier nombre

## Mathis VANDEVENNE

### Meteo 16/20
* Pas de soumission clavier (pas de balise form)
* Pas de gestion de la casse
* Conversion C <-> F  => OK
* Découpage perfectible
* Duplication code sur le fetch

### Calculatrice	17/20
* Cas	1 => ok
* Cas 2 : KO
* Cas 3 : KO mais l’erreur est gérée
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK


## Michelle Martin

### Meteo 17/20
* Anomalie sur l’affichage de l’erreur si vide
* Pas de gestion de la casse

### Calculatrice	17/20
* Cas 1 : KO
* Cas 2 : OK
* Cas 3 : OK
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Découpage perfectible
* Duplication de code


## Gabriel BURGHGRAVE

### Météo 19/20
* Spec ok
* Bon découpage
* Soumission clavier
* Gestion de la casse
* Gestion des erreurs (vide et introuvable)

### Calculatrice	17/20

* Cas 1 : ko
* Cas 2 : ok
* Cas 3 : ok
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK

## Marc BAYART

### Météo 19/20
* Spec ok
* Bon découpage
* Soumission clavier
* Gestion de la casse
* Gestion des erreurs (vide et introuvable)

### Calculatrice 16/20
* Cas 1 : ko
* Cas 2 : ok
* Cas 3 : ok
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Lors de la saisie d’un nombre puis d’un opérateur, le calcul se fait mais n’est pas visible

## Léonard CORRE

### Météo : 19/20
* Spec ok
* Bon découpage
* Soumission clavier
* Gestion de la casse
* Gestion des erreurs (vide et introuvable)

### Calculatrice : 17/20
Cas 1 : ko
Cas 2 : ok
Cas 3 : ko mais l’erreur est gérée
Cas 4 : KO
Cas 5 : OK
Cas 6 : OK

## César DUVAL

### Météo : 17/20
* Spec ok
* Bon découpage
* Soumission clavier
* Gestion de la casse : KO
* Gestion des erreurs (vide et introuvable)
* Conversion : OK

### Calculatrice : 16/20
* Cas 1 : ko
* Cas 2 : ok
* Cas 3 : ko 
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK

## Loïc CLEDELIN

### Météo 16/20
* Le bouton disparait au lieu d’être désactivé	
* Conversion : OK
* Gestion de la casse : KO
* Gestion des erreurs (vide et introuvable)

### Calculatrice : 16/20
* Cas 1 : ko
* Cas 2 : ok
* Cas 3 : ko 
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK

## Benjamin HAUTIER

### Météo : 18/20
* Découpage: OK
* Conversion : OK
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) OK

### Calculatrice 17/20
* Cas 1 : ok
* Cas 2 : ok mais on peut encore saisir
* Cas 3 : ko 
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK

## Hugo DUTOIT

### Météo : 20/20
* Découpage: OK
* Conversion :  OK
* Soumission clavier : OK
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : vide n’est pas vraiment géré
* Proposition d’autocomplétion
* Bonne utilisation de la PF

### Calculatrice 18/20
* Cas 1 : KO
* Cas 2 : KO, la division par zero devrait afficher Infinity et pas le nombre à diviser
* Cas 3 : KO
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité du code : +3


## Charles Chaudron

### Météo : 19/20
* Découpage: OK
* Conversion : OK
* Soumission clavier : OK
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 15/20
* Cas 1 : OK
* Cas 2 : KO
* Cas 3 : KO
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : utilisation	du constructeur Function

## Léonie WOLFCARIUS

### Météo : 16/20
* Découpage: OK
* Conversion : OK
* Soumission clavier : KO
* Gestion de la casse : KO
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 15/20
* Cas 1 : KO
* Cas 2 : OK
* Cas 3 : OK mais on ne peut écrire de formule complète car chaque saisie affiche la valeur de la touche
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : duplication de code dans la fonction main

## RONAN BALUSSON

### Météo : 19/20
* Découpage: OK
* Conversion : OK
* Soumission clavier : OK
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 18/20
* Cas 1 : OK
* Cas 2 : KO
* Cas 3 : OK
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : bon découpage, très lisible. Pourrait être amélioré avec un peu de refacto

## ETIENNE EL GUEDER

### Météo : 18/20
* Découpage: OK
* Conversion : OK
* Soumission clavier : OK
* Gestion de la casse : KO
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 16/20
* Cas 1 : KO
* Cas 2 : OK
* Cas 3 : KO => NaN
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : bonne

## CLEMENT ZAJAC

### Météo : 16/20
* Découpage: peu mieux faire
* Conversion : OK mais le calcul est faux
* Soumission clavier : OK
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 15/20
* Cas 1 : KO
* Cas 2 : OK
* Cas 3 : KO
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : de la complexité inutile

## MARTY HUGHES

### Météo : 16/20
* Découpage: on pourrait découper un peu mieux et factoriser certaines parties
* Conversion : OK mais le calcul est faux
* Soumission clavier : OK
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 14/20
* Cas 1 : KO
* Cas 2 : KO
* Cas 3 : KO
* Cas 4 : KO
* Cas 5 : KO
* Cas 6 : KO
* Qualité de code : duplication de code

## ISABELLA BACALAO

### Météo : 16/20
* Découpage: refacto possible sinon ok
* Conversion : OK mais erreur de calcul
* Soumission clavier : OK
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : OK (loader s’affiche dans tous les cas)

### Calculatrice 15/20
* Cas 1 : KO
* Cas 2 : KO
* Cas 3 : OK l’erreur est gérée mais on devrait bloquer l’utilisateur au moment de la saisie
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : duplication de code

## JULIEN LECAT

### Météo : 16/20
* Découpage: 
* Conversion : OK
* Soumission clavier : KO
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 15.5/20
* Cas 1 : KO
* Cas 2 : KO
* Cas 3 : OK 
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : duplication de code

## ALAN MATANGA LOVET

### Météo : 15/20
* Découpage: duplication de code dans la gestion des erreurs
* Conversion : OK
* Soumission clavier : KO
* Gestion de la casse : KO
* Gestion des erreurs (vide et introuvable) : OK
* Ano: le bouton se réactive uniquement sur le onblur et pas directement à la saisie

## Calculatrice 15/20
* Cas 1 : KO
* Cas 2 : KO
* Cas 3 : OK
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : beaucoup de duplication	

## MARINE DUTAILLY

### Météo : 16/20
* Découpage: code clair, bon découpage
* Conversion : OK
* Soumission clavier : KO
* Gestion de la casse : KO
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 15/20
* Cas 1 : KO
* Cas 2 : OK
* Cas 3 : KO
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : duplication

## MAELLE BIZOT

### Météo : 15/20
* Découpage: 
* Conversion : OK
* Soumission clavier : OK
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 15/20
* Cas 1 : OK
* Cas 2 : OK partiel on peut saisir mais pas valider
* Cas 3 : KO
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : utilisation du contracter Function, des consolelog, mutation, duplication

## Axel DERLY

### Météo : 10/20
* Découpage: KO
* Conversion : KO
* Soumission clavier : KO
* Gestion de la casse : KO
* Gestion des erreurs (vide et introuvable) : KO

### Calculatrice 0/20 non rendu

## ADAM OUALI

### Météo : 17/20
* Découpage: très bon découpage, code clair
* Conversion : OK mais le loader se lance
* Soumission clavier : KO
* Gestion de la casse : OK
* Gestion des erreurs (vide et introuvable) : OK

### Calculatrice 16/20
* Cas 1 : KO
* Cas 2 : OK erreur bien gérée
* Cas 3 : KO
* Cas 4 : KO
* Cas 5 : OK
* Cas 6 : OK
* Qualité de code : duplication