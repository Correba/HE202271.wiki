# Introduction au protocole  
  
### TCP  
  
Le protocole TCP (Transmission Control Protocol) est un protocole de communication utilisé dans les réseaux informatiques pour assurer un transfert fiable et ordonné de données entre des dispositifs. Voici une brève description de ses caractéristiques principales :

1. **Fiabilité :** TCP garantit la fiabilité des données en utilisant des mécanismes de contrôle d'erreur, de retransmission des données perdues, et de détection des duplicatas.

2. **Connexion orientée :** Avant d'échanger des données, une connexion est établie entre les deux parties (client et serveur). Cette connexion est ensuite fermée une fois que la transmission est terminée.

3. **Contrôle de flux :** TCP gère le contrôle de flux pour éviter la congestion du réseau. Les dispositifs s'ajustent dynamiquement pour optimiser le débit en fonction de la capacité du réseau.

4. **Numéros de séquence et d'acquittement :** Chaque octet de données est numéroté séquentiellement, facilitant la reconstruction correcte des données à la réception. Les accusés de réception (ACK) confirment la réception des données.

5. **Segmentation :** Les données sont divisées en segments plus petits pour le transfert efficace sur le réseau. Chaque segment contient un en-tête avec des informations de contrôle, de séquence et d'acquittement.

6. **Mécanisme de Handshake :** Avant l'échange de données, un processus de poignée de main à trois étapes (handshake) est effectué pour établir une connexion fiable entre les parties.

7. **Orienté octet :** TCP traite les données comme un flux d'octets, assurant une transmission continue sans considération de la structure des messages.

En résumé, TCP offre une communication fiable, ordonnée et orientée connexion dans les réseaux, adapté aux applications nécessitant une transmission précise des données, telles que les transferts de fichiers, les connexions web et les applications sensibles à la latence.

### UDP  
  
Le protocole UDP (User Datagram Protocol) est un protocole de communication plus léger et moins complexe que TCP. Voici une brève description de ses caractéristiques principales :

1. **Non fiable :** Contrairement à TCP, UDP ne garantit pas la livraison des données ni l'ordre de réception. Il ne met en place aucun mécanisme de retransmission ni de contrôle d'erreur.

2. **Sans connexion :** UDP est un protocole sans état, ce qui signifie qu'aucune connexion n'est établie avant le transfert de données. Chaque datagramme UDP est traité de manière indépendante.

3. **Transmission rapide :** UDP est souvent privilégié dans les situations où la vitesse de transmission prime sur la fiabilité, car il a moins de surcharge que TCP en raison de son approche légère.

4. **Taille fixe des datagrammes :** Les données sont transmises sous forme de datagrammes de taille fixe. Cela offre une simplicité au protocole, mais nécessite que les applications gèrent la segmentation et la réassemblage des données si elles dépassent la taille d'un datagramme.

5. **Pas de contrôle de flux :** UDP ne gère pas de mécanismes de contrôle de flux pour éviter la congestion du réseau. Les applications doivent gérer cela au niveau applicatif si nécessaire.

6. **Utilisation commune pour le streaming et la voix sur IP :** UDP est souvent utilisé dans des applications telles que la diffusion en continu (streaming) et la voix sur IP, où la latence est plus critique que la garantie de la livraison totale des données.

7. **Pas de mécanisme de Handshake :** Contrairement à TCP, UDP ne met pas en place de processus de poignée de main (handshake) avant la transmission de données.

En résumé, UDP offre une communication plus légère et rapide, adaptée aux applications où une perte occasionnelle de données n'est pas critique, et où la réduction de la latence est primordiale. Cependant, cela nécessite une gestion plus poussée au niveau des applications pour garantir la fiabilité si nécessaire.

# Fichier  

* **Trace TCP:** [Trace_Perso/TCP](https://github.com/Correba/HE202271/blob/main/Trace_Perso/Capture_TCP_HTTP_v2.pcapng)  
* **Trace UDP:** [Trace_Perso/UDP](https://github.com/Correba/HE202271/blob/main/Trace_Perso/Trace_UDP.pcapng)  

# Analyse trace TCP  

La trace suivante est une communication http entre un serveur web et un client. Le client commence par envoyé une requête http en utilisant le protocole TCP au serveur. Comme toute communication TCP, cette requête commence par un processus appelé three-way handshake que l'ont peut voir dans les trois premiers paquets de la trace wireshark.  
  
**Paquet n°1 (Client vers Serveur) :**
   - **Objectif :** Initialisation de la connexion.
   - **Contenu :** Flag SYN, numéro de séquence initial à 0, numéro d'acquittement à 0, taille de segment à 0.
   - **Explication :** La phase d'initialisation, le client annonce sa volonté de se connecter au serveur (SYN).

**Paquet n°2 (Serveur vers Client) :**
   - **Objectif :** Réponse du serveur au client.
   - **Contenu :** Flags ACK et SYN, numéro de séquence initial à 0, numéro d'acquittement à 1.
   - **Explication :** Le serveur confirme avoir reçu la demande de connexion du client (ACK) et exprime sa volonté de se connecter également (SYN). Le numéro d'acquittement est à 1 pour indiquer au client que sa demande (SYN du paquet n°1) a été reçue.

**Paquet n°3 (Client vers Serveur) :**
   - **Objectif :** Acquittement du client au serveur.
   - **Contenu :** Flag ACK, numéro de séquence à 1 (suivant la valeur d'acquittement du serveur), numéro d'acquittement à 0, taille de segment à 0.
   - **Explication :** Le client confirme avoir reçu la réponse du serveur. Le numéro de séquence est à 1 pour suivre la valeur d'acquittement du serveur, et ainsi assurer la synchronisation.

![TCP_Trace_1](https://github.com/Correba/HE202271/assets/132346999/53eb576b-65ce-43ad-b245-972eb712b544)  
  
La connexion TCP étant établie, nos deux hôtes vont pouvoir échanger des données via le protocole TCP. Puisque le client accède au serveur Web, il souhaite obtenir le contenu de la page Web. Au sein de notre trace ouverte dans Wireshark, cela correspond aux paquets n°4 à n°7.  
  
**Paquet n°4 :**

- **Objectif :** Requête HTTP du client au serveur pour obtenir le contenu d'une page Web.
  
- **Contenu :** 
  - Numéros de séquence et d'acquittement inchangés côté client.
  - Taille du segment TCP égale à 368 octets.

- **Explication :** Le client émet une demande de contenu au serveur en utilisant le protocole HTTP. Les numéros de séquence et d'acquittement restent constants, mais la taille du segment TCP indique la quantité de données à transférer.

**Paquet n°5 :**

- **Objectif :** Réponse du serveur au client, confirmant la réception de la demande.
  
- **Contenu :**
  - Numéro de séquence inchangé à 1.
  - Numéro d'acquittement passe de "ACK = 1" à "ACK = 369" pour refléter la réception de 368 octets du client.

- **Explication :** Le serveur confirme au client la réception de la demande. Le numéro de séquence reste à 1, mais le numéro d'acquittement est ajusté pour indiquer la quantité de données reçues du client.

**Paquet n°6 :**

- **Objectif :** Envoi des données (contenu de la page Web) du serveur au client.
  
- **Contenu :** 
  - Reprend les numéros de séquence et d'acquittement précédents.
  - Taille du segment TCP égale à 426 octets.

- **Explication :** Le serveur envoie les données demandées par le client. Les numéros de séquence et d'acquittement précédents sont utilisés pour maintenir la synchronisation, et la taille du segment indique la quantité de données envoyées.

**Paquet n°7 :**

- **Objectif :** Réponse du client au serveur, confirmant la réception des données.
  
- **Contenu :**
  - Nouveau numéro de séquence "369" côté client.
  - Numéro d'acquittement égal à 427 (1 + 426) pour confirmer la réception de toutes les données.
  - Taille du segment TCP égale à 0 en tant qu'acquittement.

- **Explication :** Le client confirme la réception des données en utilisant un nouveau numéro de séquence. Le numéro d'acquittement indique au serveur que toutes les données ont été reçues. La taille du segment est de 0 car il s'agit d'un acquittement sans données supplémentaires.  
  
![image](https://github.com/Correba/HE202271/assets/132346999/d2c59bf8-0366-4e0a-b56d-a2e8bb8f6f5c)  
  
Les données sont transmises et le serveur souhaite fermer la connexion TCP avec le client, la fermeture de la connexion TCP correspond aux paquets n°8 à 11.  

**Paquet n°8 :**

- **Objectif :** Demande de fermeture de la connexion TCP émise par le serveur vers le poste client.
  
- **Contenu :**
  - Flags TCP "FIN" et "ACK".
  - Numéro de séquence "427" utilisé dans la continuité des échanges.
  - Numéro d'ACK inchangé, car le serveur n'a pas reçu d'octet supplémentaire du client.
  - Taille du segment égale à 0, indiquant une demande de fermeture de connexion TCP.

- **Explication :** Le serveur émet une demande de fermeture de connexion TCP vers le client en utilisant les flags "FIN" et "ACK". Les numéros de séquence et d'acquittement suivent la continuité des échanges, et la taille du segment est nulle car il s'agit d'une demande de fermeture.

**Paquet n°9 :**

- **Objectif :** Réponse du client confirmant la réception de la demande de fermeture de connexion TCP.
  
- **Contenu :**
  - Numéro d'acquittement passe de 427 à 428 (+1) malgré l'absence de données envoyées par le serveur.
  - Utilisation du flag "FIN" en accord avec le principe d'incrémentation du numéro d'acquittement lors de la réception du flag "FIN".

- **Explication :** Le client confirme la réception de la demande de fermeture en incrémentant son numéro d'acquittement malgré l'absence de données. L'utilisation du flag "FIN" implique cette incrémentation, suivant le principe d'accord lors de la fermeture de la connexion TCP.

**Paquet n°10 :**

- **Objectif :** Le client indique au serveur son accord pour fermer la connexion TCP.
  
- **Contenu :**
  - Flags "FIN + ACK", confirmant l'accord pour la fermeture de la connexion.

- **Explication :** Le client envoie un paquet avec les flags "FIN + ACK" pour indiquer au serveur son accord pour fermer la connexion TCP. Cette action est nécessaire pour une fermeture correcte de la connexion, nécessitant l'accord des deux parties.

**Paquet n°11 :**

- **Objectif :** Confirmation de la fermeture de la connexion TCP par le serveur.
  
- **Contenu :**
  - Numéro de séquence passe à "428" pour suivre le numéro d'acquittement du client.
  - Numéro d'acquittement du serveur passe de 369 à 370 en réponse au flag "FIN" du client.

- **Explication :** Le serveur confirme la fermeture de la connexion TCP des deux côtés en ajustant les numéros de séquence et d'acquittement en fonction des échanges précédents. Le numéro d'acquittement du serveur est incrémenté en réponse au flag "FIN" du client.  
  
![image](https://github.com/Correba/HE202271/assets/132346999/d0ea6f92-eb30-4195-b95b-dee6b0b438d3)  
  
# Analyse trace UDP  
  
La trace suivante est une requête DNS entre un serveur DNS et un client. Le client commence par envoyé une requête DNS en utilisant le protocole UDP au serveur. L’en-tête du protocole UDP est relativement simple comparer a celui de TCP et donc ne contient pas autant de champ. Dans cette trace wireshark on peut voir les ports source et destination ainsi que le champ checksum et length du protocole UDP.

**Paquet n°1 :**  
- **Objectif :** Demande l'addresse ipv4 pour l'addresse portail.ephec.be
- **Contenu :**
  - **port source :** Le port du client est 64992
  - **port destination :** Le port du serveur est 53 (port standard pour un serveur DNS)
  - **length :** Ce champ indique la longueur du segments et ne peut pas dépassé 64k octets. Dans ce cas si la requête DNS a une longueur de 42 octets.
  - **checksum :** Ce champ permet de vérifier que les données ne soit pas corrompue lors de la transmission mais n'assure pas l'arriver des données.
- **Explication :** Le client envoie une requête courte au serveur demandant d'obtenir l'addresse ipv4 de portail.ephec.be. Cette requête ne nécessite aucune connectivité ou de fiabilité et n'est pas de grande taille d'où le choix du protocole UDP.
  
![UDP_Trace_1](https://github.com/Correba/HE202271/assets/132346999/a9642d8a-b961-48ff-b9b9-52613a5eb308)  
  
- **Objectif :** Réponse a la requête DNS du client
- **Contenu :**
  - **port source :** Le port du serveur est 53 (port standard pour un serveur DNS)
  - **port destination :** Le port du client est 64992
  - **length :** Ce champ indique la longueur du segments et ne peut pas dépassé 64k octets. Dans ce cas si la requête DNS a une longueur de 215 octets.
  - **checksum :** Ce champ permet de vérifier que les données ne soit pas corrompue lors de la transmission mais n'assure pas l'arriver des données.
- **Explication :** Le serveur DNS réponds avec les informations correspondante à la requête, 3 alias de portail.ephec.be (CNAME) et l'addresse ipv4 demandé (40.112.93.201). Comme la requête n'était pas plus grande que 64k elle a pu être transmise en utilisant le protocole UDP.
  
![UDP_Trace_2](https://github.com/Correba/HE202271/assets/132346999/0b8998e9-3383-4a05-9a2c-84d89e896e0e)  
  