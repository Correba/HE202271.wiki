# Fichier 1
## Collecte de symptômes
**Commande**  
* **dig www.google.com :** Cette commande est utilisé pour vérifier le bon fonctionnement des requêtes DNS.  
* **ping 192.168.0.1 :** Cette commande est utilisé pour vérifier que le résolveur est contactable par client-1.  
* **Wireshark sur le résolveur:** Wireshark est utilisé pour vérifier que client-1 arrive à communiquer avec le résolveur et que la requête DNS fonctionne correctement.  
* **Wireshark sur le client:** Wireshark est utilisé pour regarder le contenu d'une communication DORA entre client-1 et le serveur DHCP.  
  
**Résultat**  
* dig et ping vers www.google.com  
  
Un ping et un dig vers www.google.com sont effectué depuis client-1 dans le but de vérifier le fonctionnement du résolveur pour des requêtes vers internet. Aucune de ces deux commandes aboutisse renvoyant un message d'erreur qui semble indiquer que le client n'arrive pas a atteindre un serveur DNS. Un ping est effectué vers 192.168.0.1 (le résolveur) qui réussis indiquant que le résolveur est bien joignable.  
  
![dns_unknown_error](https://github.com/Correba/HE202271/assets/132346999/adfd05ab-9317-4a86-8396-fa6ba6525415)
  
* Wireshark sur le serveur DHCP
  
Une requête DHCP est envoyé depuis le client-1 et en utilisant wireshark. La réponse envoyé par le serveur DHCP ne semble pas contenir d'information sur un serveur DNS a utilisé lors de requêtes DNS de la part du client-1.  
  
![DORA_error](https://github.com/Correba/HE202271/assets/132346999/0f5d9ca7-1826-4987-a8b3-3a834e3d1860)
  
**Conclusion**  
Le client-1 sait contacter le résolveur mais lors d'une requête DNS il ne semble pas savoir à quel adresse il doit communiquer ça demande. Le résolveur ne reçois jamais aucune requête et le client-1 affiche un message d'erreur indiquant qu'aucun serveur n'est joignable. Ce message d'erreur vient du fait que le serveur DHCP ne communique jamais l'adresse du résolveur au client-1.  
  
## Description du problème  
Le client-1 ne semble pas identifier le résolveur comme étant le serveur à contacter lors d'une requête DNS. Ce problème vient du fait que le serveur DHCP n'a pas communiquer l'adresse du résolveur. En regardant le contenu du fichier de configuration du serveur DHCP on peut voir que la commande permettant d'indiquer l'adresse d'un serveur DNS est manquante.
  
![dhcp_error](https://github.com/Correba/HE202271/assets/132346999/b5f87e94-c2a8-4054-9d86-fd3c102e9752)
  
## Proposition de solution
**Solution**  
* Ajout de "option domain-name-servers 192.168.0.1;" dans le fichier de config du DHCP  
* Test dig www.google.com pour assurer que client-1 envoie les requêtes DNS au résolveur  
* Wireshark sur le résolveur pour vérifier que le résolveur reçois et réponds à la requête DNS  
  
![dhcp_correct](https://github.com/Correba/HE202271/assets/132346999/48751f6b-0cfd-46e5-88ca-539efbcfd044)
  
**Résultat**  
* Nouvelle requête DHCP
  
Une nouvelle requête DHCP est faite depuis client-1 et cette fois ci l'adresse du résolveur (192.168.0.1) fait partie de la réponse envoyé par le serveur DHCP.
  
![dns_unknown_correction](https://github.com/Correba/HE202271/assets/132346999/b2684b34-629c-4726-9174-b5530bf4f33f)
  
* dig www.google.com et trace wireshark
  
Une requête DNS est effectué vers www.google.com et arrive correctement au résolveur. Le résolveur ne connais pas l'adresse de www.google.com et donc démarre une requête recursive vers un serveur root (.) en utilisant le protocole UDP. La réponse venant du serveur root est trop grande pour le protocole UDP et donc le résolveur démarre une connection TCP (three-way handshake). Cette fois-ci il reçois la réponse complète et connais maintenant les adresse de serveur google.com. Le résolveur effectue la même requête avec le serveur google.com jusqu'à obtenir l'adresse de www.google.com et ainsi répondre au client-1 avec l'adresse demander.
  
![dig_correct](https://github.com/Correba/HE202271/assets/132346999/713337c4-1a4e-4e74-8875-90ee604bfdff)
![dig_full_request](https://github.com/Correba/HE202271/assets/132346999/957c9c81-2bc5-467c-acd0-5e627ad0e112)
  
# Fichier 2
## Collecte de symptômes
**Commande**  
* **dig www.google.com :** Test du fonctionnement d'une requête DNS vers le résolveur.  
* **dig resolver.formation.lab :** Test du fonctionnement d'une requête DNS sur le domaine formation.lab (interne).  
* **dig dhcpd.formation.lab :** Deuxième test pour vérifier que le problème ne vient pas seulement de une adresse.  
* **Wireshark sur le résolveur :** Wireshark est utilisé pour vérifier l'état complet des requêtes client-serveur (client-1 vers résolveur).  
  
**Résultat**  
  
![internet](https://github.com/Correba/HE202271/assets/132346999/0466e1b7-556a-4c6a-8712-d4949c849861)
![dig_error](https://github.com/Correba/HE202271/assets/132346999/15b73e18-5cd8-4892-a49d-e7643b405797)
  
**Conclusion**  
Le client sait contacter le résolveur et sait effectué des requêtes DNS cependant si la requête est pour le domaine formation.lab (interne) le résolveur ne trouve pas la réponse.  
  
## Description du problème
Le résolveur ne semble pas savoir que le SOA est responsable des information sur la zone formation.lab. Le plus probable est que le résolveur est mal configuré.  
  
![resolver_conf_error](https://github.com/Correba/HE202271/assets/132346999/5242a4f1-7b64-44ee-8110-84d7c381125c)
  
## Proposition de solution
**Solution**  
Ajout des lignes suivante dans le fichier de configuration du résolveur:  
  
`zone "formation.lab." IN {`  
`type forward;`  
`forwarders { 192.168.0.2; };`  
`forward only;`  
`};`  
`zone "0.168.192.in-addr.arpa." IN {`  
`type forward;`  
`forwarders { 192.168.0.2; };`  
`forward only;`  
`};`  
  
Test dig resolver.formation.lab et dig dhcpd.formation.lab pour vérifier le bon fonctionnement des requêtes DNS pour le domaine formation.lab.
  
**Résultat**  
  
![resolver_conf_correct](https://github.com/Correba/HE202271/assets/132346999/4728148c-2f0d-49ef-8360-0bc8ecc47aa7)
![dig_correct](https://github.com/Correba/HE202271/assets/132346999/3dfc768e-9585-4713-a0ad-db44c48a5804)
  
# Fichier 3
## Collecte de symptômes
**Commande**  
* **dig resolver.formation.lab :** Test pour vérifier le fonctionnement des requêtes DNS.  
* **Wireshark sur le résolveur :** Wireshark est utilisé vérifier la commmunication client-serveur et la réponse renvoyé.  
* **Log SOA :** Les log du SOA sont utilisé pour trouver le message d'erreur renvoyé au démarage du service DNS.  
  
**Résultat**  
  
![internet](https://github.com/Correba/HE202271/assets/132346999/d4244393-832d-4c09-8eff-00e2b990dd73)
![dig_error](https://github.com/Correba/HE202271/assets/132346999/cb1de165-7112-4edd-b5fe-eb5fa440eb6e)
![resolv_conf](https://github.com/Correba/HE202271/assets/132346999/e37b435c-f467-46f5-ac69-189cfe3938fb)
![soa_conf](https://github.com/Correba/HE202271/assets/132346999/2cd7d87b-48dd-45b5-bf9a-f310c8ed7a2c)
![soa_log_error](https://github.com/Correba/HE202271/assets/132346999/72767d90-20d2-459f-83cd-a3dd4091c4b5)
  
**Conclusion**  
Le résolveur reçois bien la requête et contacte bien le SOA pour obtenir une réponse sur le domaine formation.lab mais reçois un message d'erreur de la part du SOA.  
  
## Description du problème  
Le SOA ne semble pas pouvoir chargé la zone formation.lab au démarrage du service DNS. L'erreur la plus probable est une mauvaise configuration du fichier de zone de formation.lab.  
  
![forward_error](https://github.com/Correba/HE202271/assets/132346999/5ca312bb-7e4a-4514-aed8-7108f81c8b86)
  
## Proposition de solution
**Solution**  
Le problème était que la zone ne finissais pas avec un . ce qui causait le service d’ajouter formation.lab a la fin de chaque adresse (soa.formation.lab.formation.lab). Ajout d’un  . a la fin de l'adresse du domaine (soa.formation.lab → soa.formation.lab.).
  
**Résultat**  
  
![forward_correct](https://github.com/Correba/HE202271/assets/132346999/8f481065-4cae-4a92-a80a-0dd440f9ee07)
![soa_log_correct](https://github.com/Correba/HE202271/assets/132346999/c11d1e82-68e2-4f1e-b56f-37eea133516c)
![dig_correct](https://github.com/Correba/HE202271/assets/132346999/d09816c2-9447-4c00-843b-7fbbfcb9f65a)

  