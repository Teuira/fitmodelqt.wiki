Introduction

Ce programme a pour but de permettre la visualisation des résultats obtenus grâce à FitModel (développé par M. Guindon Stéphane) et d’avoir accès à un système de requêtes pour mettre en évidence les changements de régime de sélection d’intérêt sur les arbres.

Cette interface graphique s’inscrit dans le cadre d’un projet du Master 2 Bio-informatique de l’Université de Lyon 1. 

Ce programme est disponible sur Windows, Mac et LINUX.

Prérequis

A ce jour, FitModelQt ne permet pas de lancer directement FitModel depuis l’interface. Cela pourra être implémenté ultérieurement. Il est donc impératif d’avoir au préalable généré les résultats de FitModel pour les visualiser dans l’interface graphique. 

La documentation pour l’installation de FitModel est disponible ici.

L’interface graphique prend en entrée un arbre au format Newick et génère les arbres directement dans son interface. A partir de ces données ainsi générées, il est possible de faire des requêtes sur ces arbres. Le lancement de l’interface graphique est disponible via un fichier exécutable (dossier "binary"). Une fenêtre s’ouvre, semblable à celle-ci

![](https://github.com/Teuira/fitmodelqt/blob/dev/doc/img/indexIG.png)

Spécificité MAC OS
A l'execution du fichier exécutable sur MAC OS, il vous sera peut être demandé, si vous le souhaitez, d'ouvrir cette application (car l'interface graphique n'est pas développée par MacOS). Cliquez sur ouvrir puis rendez vous dans les "préférences systèmes", cliquez sur "sécurité et confidentialité"". En bas de l'onglet général vous pouvez autoriser l'application FitModelGui a s'ouvrir. Une fois cela fait l'application s'ouvrira. 

De plus, il existe une spécifité si vous possédez la version Mojav de OSX. L'application ne fonctionnera correctement qu'avec le thème clair (onglet général dans les "préférence systèmes").

Processus

Lancer une visualisation :


Pour lancer une visualisation des arbres phylogénétiques, il faut cliquer sur « Viewer » lorsque vous vous trouvez sur la page principale. Le logiciel prend en entrée un fichier au format Newick, fournit par le logiciel FitModel. 

Optionnel : un fichier de statistiques peut aussi lui être fourni. 

![](https://github.com/Teuira/fitmodelqt/blob/dev/doc/img/tuto.png)
