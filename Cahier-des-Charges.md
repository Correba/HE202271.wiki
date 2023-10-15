# Présentation du client
La cliente **GERALDINE DURANT** est développeuse web full stack depuis plus de 10 ans. Elle réalise du développement a la demande avec des technologies comme du backend en Node JS, du frontend javascript, du Framework React, du Vue, du Angular ainsi que du Framework type Django en python. Elle travaille principalement pour des petites ou très petites entreprises. Un autre domaine de son travail est de la mise en production sur différent type d’hébergement comme des serveurs dédiés, des VPS ou autre hébergement de type cloud. Selon la demande du client, elle prend aussi en charge la maintenance, les mise à jour ainsi que les interventions nécessaires lors d’une panne sur un site. 


# Présentation du projet
* **Contexte**  
La cliente a besoin de développer un outil pour pouvoir optimiser le temps nécessaire à la bonne supervision de chacun des sites dont elle est la responsable.  Le faites que chaque site se trouve sur un hébergeur différent l’empêche de développer plus de projets pour d’autres clients potentiels. N’ayant pas le temps de développer ce programme elle au prestataire **MATEO VERBIEST** de développer cet outil a sa place.

* **Objectifs**  
Le projet doit permettre de gérer plusieurs sites différents. Il doit aussi permettre de voire les différents états dans lequel se trouve ces sites et dans l’éventualité qu’un de ces sites ne fonctionne pas il doit afficher des possibles raisons de ce problème. Cela permettra à la cliente de libérer son temps pour lui permettre de développer plus de projet pour ça clientèle. 


# Utilisateur
Le seul utilisateur de ce projet est la cliente **GERALDINE DURANT**. Elle possède déjà des connaissances dans plusieurs langage de programmation. L’utilisateur est capable de prendre en charge la maintenance et le possible débuggage après la fin du développement du projet.


# Spécifications fonctionnelles
* **Tableau de bord**  
L’utilisateur peut voire la liste des sites dont elle est responsable ainsi que l’état actuelle dans lequel il se trouve. Un message d’alerte s’affichera quand un des sites requiert une intervention de l’utilisateur. Cette fonctionnalité est importante pour ce projet.  

* **Ajout de sites**  
L’utilisateur peut ajouter de nouveaux sites à gérer, spécifier le type de site, le type de test à réaliser dessus et quel type de donnée est important de conserver. Cette fonctionnalité est cruciale pour la bonne réalisation de ce projet.  

* **Indicateur de performance**  
L’utilisateur pourra vérifier l’état de chaque site grâce à divers indicateurs que l’utilisateur aura choisi pour le site. Dans le cas ou un problème apparaitrait, le programme indiquera les possibles raison de ce problème et affichera les messages d’erreur basé sur les indicateurs choisi ainsi que le choix d’afficher tous les indicateurs. Cette fonctionnalité est indispensable pour le bon fonctionnement des sites sous la responsabilité de l’utilisateur.  

* **Notifications automatiques**  
L’utilisateur recevra des notifications automatiques immédiate lors d’un état ou un site ne fonctionne plus. Dans le cas ou un site continue à fonctionner mais beaucoup plus lentement, la notification de fera pendant des heures défini par l’utilisateur comme heures de travail. C’est notification arriveront sur le poste de travail de l’utilisateur et un par e-mail si l’utilisateur le défini. Cette fonctionnalité est très utile au bon fonctionnement des sites mais n’est pas une priorité.  

* **Accès aux sites via terminal**  
L’utilisateur pourra accéder aux différents sites depuis la ligne de commande et ainsi vérifier différente configuration des sites.  Ceci permettra aussi à l’utilisateur d’effectué différent correctif pour ramener le site a un état fonctionnel. Comme dernière utilité de cette fonctionnalité, l’utilisateur pourra accéder à toutes les informations du site directement sans devoir passé par l’indicateur de performance. Cette fonctionnalité est extrêmement importante pour ce projet.  

# Exigences non-fonctionnelles
* Interface utilisateur intuitives et ergonomique
* Compatibilité avec les différents types de site
* Configurabilité de la ligne de commande (police, taille du texte, couleur du fond, etc...)


# Contraintes
Pour assurer un bon fonctionne du projet même après son déploiement le projet se doit d'être coder en langage Python pour permettre a la cliente de pouvoir assurer la maintenance. Le projet doit aussi disposer d'une ligne de commande pour d'éventuelle débuggage effectué par la cliente.


# Gestion du projet
1.  **Modèle de développement**  
Le projet sera développer en suivant la méthode SCRUM de l'approche Agile. Une MVP sera développer durant la première semaine du projet qui aura comme objectif de montrer le fonctionnement du tableau de bord et de la ligne de commande. 
  
2.  **Plan du projet**
> * **Phase I (Semaine 1-3) :** Analyse des besoins et conception  
> * **Phase II (Semaine 4-8) :** Développement et test des itérations
> * **Phase III (Semaine 9-10) :** Déploiement et évaluation final du projet  
  
Chaque semaine nous proposons un résumé des activité réalisé et de leur viabilité dans le cadre du projet. 

3. **MVP**  
Pour la première itération, développement d'une fonctionnalité basique de suivi d'états de sites ou chaque site possède un statu. Ce statu très basique (ok ou en panne) s'actualise en temps réel sur base des informations envoyé par les sites.