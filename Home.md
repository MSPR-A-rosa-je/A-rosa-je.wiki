#  TITRE PROFESSIONNEL CONCEPTEUR, DÉVELOPPEUR D’APPLICATIONS (CDA) RNCP 31678

*BLOC E6.1 – Concevoir et tester des solutions applicatives*

*Cahier des Charges de la MSPR « Développement et déploiement d'une application dans le respect du cahier des charges Client »*

*Réalisé dans le cadre d'une évaluation formative*

## **COMPÉTENCES ÉVALUÉES :**

- CDA 1.1 Maquetter une application.

- CDA 1.3 Développer des composants d’accès aux données.

- CDA 1.4 Développer la partie Front-End d’une interface utilisateur.

- CDA 1.5 Développer la partie Back-End d’une interface utilisateur.

- CDA  3.1  Collaborer  à  la  gestion  d’un  projet  informatique  et  à  l’organisation  de  l’environnement  de développement

- CDA 3.2 Concevoir une application

- CDA 3.4 Construire une application organisée en couches

- CDA 3.5 Développer une application mobile

- CDA 3.6 Préparer et exécuter les plans de tests d’une application

- CDA 3.7 Préparer et exécuter le déploiement d’une application

    - Installer et configurer son environnement de travail en fonction du projet

    - Contribuer à la mise en production dans une démarche DevOps

    - Collaborer à la gestion d'un projet informatique et à l'organisation du développement

## **PHASE 1 : PRÉPARATION DE CETTE MISE EN SITUATION PROFESSIONNELLE RECONSTITUÉE**

- Durée de préparation :

*20 heures*

- Mise en oeuvre :

*Travail d’équipe constituée de 4 apprenants-candidats (5 maximum si groupe impair)* Résultat attendu :

*Une application et infrastructure d’intégration continue correspondant au sujet.*

## **PHASE 2 : PRÉSENTATION ORALE COLLECTIVE + ENTRETIEN COLLECTIF**

**Durée totale par groupe** : 30 mn se décomposant comme suit :

- 10 mn de soutenance orale par l’équipe.

- 20 mn d’entretien collectif avec le jury (questionnement complémentaire).

- Objectif : mettre en avant et démontrer que les compétences visées par ce bloc sont bien acquises.

**Jury  d’évaluation**  :  2  personnes  (binôme  d’évaluateurs)  par  jury  –  Ces  évaluateurs  ne  sont  pas intervenus durant la période de formation et ne connaissent pas les apprenants à évaluer.

## **I - PRÉSENTATION DE L’ENTREPRISE / CLIENT À L’ORIGINE DU BESOIN**

*Préambule* : L’entreprise choisie pour cette MSPR est fictive, les prénoms sont fictifs, toute ressemblance à un cas réel serait purement fortuite.

L’entreprise “A’rosa-je” aide les particuliers à prendre soin de leurs plantes.

Fondée  en  1984  elle  a  tout  d’abord  été  composée  d’une  petite équipe de  botanistes  dans  une  seule  ville  et  est  maintenant composée de plus de 1500 botanistes répartis sur toute la France qui rendent service aux propriétaires de plantes de deux façons :

En  allant  garder  leurs  plantes  lorsque  les  propriétaires  sont absents

En prodiguant des conseils d’entretien afin que les propriétaires s’occupent de mieux en mieux de leurs plantes.

À la suite de la pandémie, elle subit une forte hausse des demandes à laquelle elle n’a pas la capacité de répondre. Pour cela elle a besoin de développer une option communautaire et automatique.

L’entreprise  a  donc  fait  appel  à  une  équipe  de  design  et  de  marketing  qui  a  proposé  de  faire  une application permettant aux utilisateurs de faire garder leurs plantes avec un partage de photo et de conseils.

Dans l’application seul les botanistes pourront donner des conseils.

Bonne Nouvelle !

Votre équipe a été sélectionné pour aider A’rosa-je dans le développement de sa nouvelle offre !

## **II – DESCRIPTION DU FONCTIONNEMENT DE L’APPLICATION**

A’rosa-je n’étant pas encore une entreprise numérique, les responsables vous laissent libres concernant la charte graphique et le design de l’application.

### **APPLICATION**

L’application doit permettre à un utilisateur de faire garder ses plantes par un autre.

Pour cela elle donne la possibilité à cet utilisateur de prendre en photo avec son smartphone les plantes qu’il souhaite faire garder.

Cette photo permet à des botanistes, de fournir les conseils les plus appropriés à l’utilisateur qui gardera les plantes.

Afin  de  s’assurer  que  les  plantes  gardées  sont  en  bon  état  lorsqu’un  autre  utilisateur  s’en  occupe, l’utilisateur gardant les plantes devra prendre des photos après chaque séance d’entretien.  

Les photos permettront deux choses :

- Les botanistes pourront prévenir d’éventuels problèmes de santé ou d’entretiens des plantes.

- Les propriétaires des plantes pourront garder une tranquillité d’esprit en sachant que leurs plantes sont bien entretenues.

Les  utilisateurs  (propriétaires  et  gardiens)  pourront  disposer  d’un  moyen  de  se  contacter  afin  de  se coordonner pour la garde des plantes.

L’application permet aux utilisateurs de consulter leurs profils contenant les photos des plantes qu’ils ont gardées ou fait garder.

Elle  permet  aux  botanistes  de  chercher  les  plantes  suscitant  leur  intérêt  afin  d’écrire  des  conseils d’entretiens pour les plantes.

Le projet a été découpé en trois lots, qui seront livrés au fur et à mesure, permettant à l’entreprise de faire adopter leur application par les botanistes.

## **III – EXPRESSION DE LA DEMANDE**

Le  premier  work-package  concerne  l’application  contenant  les  fonctionnalités  minimales  pour  un utilisateur.

## **IV – BESOINS FONCTIONNELS**

Les besoins de l’application sont les suivants :

- Affichage des plantes à faire garder

- Prise en photo de plantes et partage

- Ajout et visualisation de conseils concernant l’entretien d’une plante à faire garder.

## **IV – BESOINS FONCTIONNELS**

L’application  devra  permettre  l’utilisation  de  l’appareil  photo,  un benchmark des outils et technologies est important.  

Elle  permettra  à  l’utilisateur  d’enregistrer  ses  plantes  avec  leurs localisations afin de pouvoir entrer en contact avec un botaniste.  

L’application pourra communiquer avec une application web afin de soumettre des données et d’en récupérer.

## **VI – APPLICATION WEB**

La partie web va demander un choix de technologie back-end afin de stocker les données des utilisateurs et permettre au front-end de fonctionner.

Il est important de pouvoir abstraire la base de données pour la faire évoluer suivant les évolutions de l’application dans les MSPR suivantes. Pour ce sujet, utiliser une base SQLITE.

L’utilisation d’un ORM est préconisée.

La partie mobile/front-end communiquera avec la base de données en utilisant une API. Il est important que celle-ci soit spécifiée et qu’une veille sur les standards soit effectuée.

## **VI – TESTS FONCTIONNELS**

Afin de garantir ces fonctionnalités durant les évolutions de l’application, des tests de non-régressions sont attendus. Ces tests peuvent être :

- Des tests unitaires

- Des tests d’intégrations

- Des tests système

- Des tests d’acceptance

Si l’application contient un modèle de machine Learning, il est possible de spécifier les sorties attendues de celui-ci pour certains cas, afin de s’assurer d’une évolution positive.

## **VII – CONTAINERISATION DE L’APPLICATION**

Les parties de l’application ne s’exécutant pas sur une machine de l’utilisateur (smartphone, ordinateur...) devront être containerisées afin de simplifier le déploiement.

Il est recommandé d’utiliser docker, et un outil comme docker-compose, afin de décrire la pile logicielle au mieux.

## **VIII – LIVRABLES ATTENDUS**

### **L’application fonctionnelle**

- **Dans un document :**

  - Maquettage de l’application

  - Résultats des benchmarks

  - Documentation sur les tests fonctionnels mis en oeuvre

- **Compétences évaluées lors de cette MSPR :**

- **Vous aurez à démontrer les compétences suivantes :**

    - CDA 1.1 Maquetter une application.

    - CDA 1.3 Développer des composants d’accès aux données.

    - CDA 1.4 Développer la partie Front-End d’une interface utilisateur.

    - CDA 1.5 Développer la partie Back-End d’une interface utilisateur.

    - CDA 3.1 Collaborer à la gestion d’un projet informatique et à l’organisation de l’environnement de développement

    - CDA 3.2 Concevoir une application

    - CDA 3.4 Construire une application organisée en couches

    - CDA 3.5 Développer une application mobile

    - CDA 3.6 Préparer et exécuter les plans de tests d’une application

    - CDA 3.7 Préparer et exécuter le déploiement d’une application

        - Installer et configurer son environnement de travail en fonction du projet

        - Contribuer à la mise en production dans une démarche DevOps

        - Contribuer à la gestion d'un projet informatique et à l'organisation du développement
