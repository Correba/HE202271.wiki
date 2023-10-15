# Présentation du client
La cliente, **GÉRALDINE DURANT**, possède une expertise étendue en tant que développeuse web full stack, cumulant plus de 10 ans d'expérience dans le domaine. Elle excelle dans le développement sur demande, en utilisant diverses technologies telles que le backend en Node.js, le frontend en JavaScript, les frameworks React, Vue et Angular, ainsi que le framework Django en Python. Son champ d'expertise s'étend principalement aux petites et très petites entreprises.

En plus du développement, elle est également spécialisée dans la mise en production sur différents types d'hébergement, notamment les serveurs dédiés, les VPS et les hébergements de type cloud. Selon les exigences du client, elle prend en charge la maintenance continue, les mises à jour régulières ainsi que les interventions nécessaires en cas de panne sur un site. Sa polyvalence et son expérience lui permettent d'assurer un service complet et adapté aux besoins spécifiques de ses clients.


# Présentation du projet
### **Contexte**  
La cliente a exprimé le besoin de développer un outil permettant d'optimiser le temps nécessaire à la supervision efficace de chacun des sites dont elle est responsable. La diversité des hébergeurs sur lesquels sont situés ces sites constitue un obstacle majeur, l'empêchant de développer d'autres projets pour d'autres clients potentiels. Étant donné ses contraintes de temps, elle a confié la tâche de développer cet outil au prestataire **MATEO VERBIEST** en son nom.

### **Objectifs**  
Le projet doit avoir la capacité de gérer plusieurs sites distincts. Il devrait offrir une fonctionnalité permettant de visualiser les différents états dans lesquels se trouvent ces sites. En cas de dysfonctionnement de l'un de ces sites, le système doit afficher les raisons possibles du problème. Cette fonctionnalité est cruciale car elle permettra à la cliente de consacrer son temps à développer davantage de projets pour sa clientèle, tout en assurant une surveillance efficace de ses sites existants.


# Utilisateur
L'unique utilisatrice de ce projet est **GÉRALDINE DURANT**. Elle possède déjà des connaissances approfondies dans plusieurs langages de programmation. En tant qu'utilisatrice, elle est capable d'assurer la maintenance du projet ainsi que d'effectuer tout débogage éventuel après la fin du développement.


# Fonctionnalité
* **Tableau de bord**  
L'utilisateur a la possibilité de visualiser la liste des sites dont elle est responsable, ainsi que leur état actuel. En cas de nécessité d'intervention de la part de l'utilisateur sur l'un des sites, un message d'alerte s'affichera automatiquement. Cette fonctionnalité revêt une importance capitale dans le cadre de ce projet, garantissant ainsi une gestion proactive et efficace des sites sous sa responsabilité.  

* **Ajout de sites**  
L'utilisateur a la possibilité d'ajouter de nouveaux sites à gérer en spécifiant le type de site, le type de test à réaliser ainsi que les données importantes à conserver. Cette fonctionnalité revêt un caractère crucial pour la bonne réalisation du projet, car elle permet une adaptation dynamique aux besoins changeants de l'utilisateur, assurant ainsi une gestion flexible et complète des sites sous sa responsabilité.  

* **Indicateur de performance**  
L'utilisateur aura la capacité de vérifier l'état de chaque site grâce à divers indicateurs qu'elle aura sélectionnés pour chaque site. En cas d'apparition d'un problème, le programme indiquera les raisons possibles de ce dysfonctionnement. Il affichera les messages d'erreur basés sur les indicateurs choisis ainsi que l'option d'afficher tous les indicateurs disponibles. Cette fonctionnalité est indispensable pour assurer le bon fonctionnement des sites placés sous la responsabilité de l'utilisateur, lui permettant ainsi de réagir rapidement et efficacement en cas de difficultés.  

* **Notifications automatiques**  
L'utilisateur recevra des notifications automatiques immédiates en cas de dysfonctionnement d'un site ou d'un changement d'état. Si un site continue à fonctionner mais à un rythme significativement ralenti, les notifications se feront durant les heures de travail définies par l'utilisateur. Ces notifications seront envoyées sur le poste de travail de l'utilisateur et par e-mail, si elle le configure ainsi. Bien que cette fonctionnalité soit extrêmement utile pour garantir le bon fonctionnement des sites, elle n'est pas considérée comme une priorité absolue dans le cadre du projet.  

* **Accès aux sites via terminal**  
L'utilisateur aura la possibilité d'accéder aux différents sites via la ligne de commande, lui permettant ainsi de vérifier diverses configurations des sites. Cette fonctionnalité lui offrira également la possibilité d'apporter différents correctifs pour ramener le site à un état fonctionnel en cas de dysfonctionnement. En outre, cette fonctionnalité permettra à l'utilisateur d'accéder directement à toutes les informations du site, sans avoir besoin de passer par l'indicateur de performance. Cette capacité revêt une importance capitale dans le cadre de ce projet, offrant à l'utilisateur un accès rapide et efficace aux données nécessaires pour maintenir les sites en état de fonctionnement optimal.  

# Exigences non-fonctionnelles
* Le projet mettra en avant une interface utilisateur à la fois intuitive et ergonomique, offrant ainsi à l'utilisateur une expérience utilisateur fluide et conviviale.

* Il sera conçu pour être compatible avec divers types de sites, assurant ainsi une gestion efficace quel que soit l'hébergeur ou le type de site en question.

* De plus, le système offrira une grande configurabilité de la ligne de commande, permettant à l'utilisateur de personnaliser des éléments tels que la police, la taille du texte, la couleur du fond, etc. Cette flexibilité garantira une utilisation adaptée aux préférences individuelles de l'utilisateur, améliorant ainsi son confort d'utilisation et son efficacité lors de l'interaction avec l'outil.


# Contraintes
Afin d'assurer un fonctionnement optimal du projet même après son déploiement, il est impératif que le code soit rédigé en langage Python. Cette décision permettra à la cliente d'assurer la maintenance du projet de manière efficace. De plus, le projet doit être équipé d'une interface en ligne de commande, facilitant ainsi d'éventuelles opérations de débogage effectuées par la cliente.


# Gestion du projet
1.  **Modèle de développement**  
Le projet sera développé en suivant la méthodologie SCRUM de l'approche Agile. Au cours de la première semaine du projet, une version minimale viable (MVP) sera élaborée. Cette étape a pour objectif de démontrer le fonctionnement du tableau de bord ainsi que de la ligne de commande. 
  
2.  **Plan du projet**  
Le projet sera découpé en trois phases distinctes pour assurer un processus de développement structuré et méthodique :

> **Phase I (Semaines 1-3) : Analyse des besoins et Conception**  
Durant cette phase initiale, l'équipe se concentrera sur l'analyse approfondie des besoins de l'utilisateur. Cette analyse approfondie permettra de définir les fonctionnalités spécifiques requises et d'élaborer une conception détaillée du système, garantissant ainsi une compréhension claire des objectifs du projet.

> **Phase II (Semaines 4-8) : Développement et Test des Itérations**  
Dans cette phase centrale, le développement effectif de l'outil débutera. Les fonctionnalités définies dans la phase de conception seront mises en œuvre et testées de manière itérative. Des itérations fréquentes permettront de garantir la qualité du code et de s'assurer que le produit final répond aux exigences de l'utilisateur. Des tests rigoureux seront effectués à chaque étape pour identifier et résoudre rapidement les éventuels problèmes.

> **Phase III (Semaines 9-10) : Déploiement et Évaluation Finale du Projet**  
Au cours de cette phase finale, le projet sera déployé dans l'environnement de production. Les performances, la stabilité et la convivialité de l'outil seront évaluées de manière approfondie. Tout problème résiduel sera traité, et des ajustements finaux seront effectués si nécessaire pour garantir une expérience utilisateur optimale. Cette étape inclura également une évaluation finale du projet avec l'utilisateur pour s'assurer que toutes les exigences ont été satisfaites.  
  
Chaque semaine, un résumé détaillé des activités réalisées sera présenté, mettant en lumière leur pertinence et leur impact dans le contexte du projet. Ceci garantira une transparence totale sur l'avancement du projet et facilitera une communication fluide entre l'équipe de développement et l'utilisateur.

3. **MVP**  
Pour la première itération, une fonctionnalité élémentaire de suivi des états des sites sera développée. Chaque site disposera d'un statut de base qui peut être soit "opérationnel" (OK) soit "en panne". Ce statut sera mis à jour en temps réel en fonction des informations envoyées par les sites.