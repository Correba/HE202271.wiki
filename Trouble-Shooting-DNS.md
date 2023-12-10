# Fichier 1
## Collecte de symptômes
**Commande**  
* **dig www.google.com :** Cette commande est utilisé pour vérifier le bon fonctionnement des requêtes DNS.  
* **Wireshark sur le résolveur :** Wireshark est utilisé pour vérifier que client-1 arrive à communiquer avec le résolveur et que la requête DNS fonctionne correctement.  
* **ping 192.168.0.1 :** Cette commande est utilisé pour vérifier que le résolveur est contactable par client-1.  
  
**Résultat**  
  
![essai1](https://github.com/Correba/HE202271/assets/132346999/c8ebb3a3-a541-4d7b-b1c2-73d37ef05efa)
  
**Conclusion**  
Le client-1 sait contacter le résolveur mais lors d'une requête DNS il ne semble pas savoir à quel adresse il doit communiquer ça demande. Le résolveur ne reçois jamais aucune requête et le client-1 affiche un message d'erreur indiquant qu'aucun serveur n'est joignable.
  
## Description du problème  
Le client-1 ne semble pas identifier le résolveur comme étant le serveur à contacter lors d'une requête DNS. L'erreur la plus probable est que le serveur DHCP ne connais pas l'adresse du résolveur dut à une mauvaise configuration.  
  
## Proposition de solution
**Solution**  
* Ajout de "option domain-name-servers 192.168.0.1;" dans le fichier de config du DHCP  
* Test dig www.google.com pour assurer que client-1 envoie les requêtes DNS au résolveur  
* Wireshark sur le résolveur pour vérifier que le résolveur reçois et réponds à la requête DNS  
  
**Résultat**  
  
![result1](https://github.com/Correba/HE202271/assets/132346999/03a8591d-efcc-4b9b-b50c-4a6377f5d88a)
  
# Fichier 2
## Collecte de symptômes
**Commande**  
* **dig www.google.com :** Test du fonctionnement d'une requête DNS vers le résolveur.  
* **dig resolver.formation.lab :** Test du fonctionnement d'une requête DNS sur le domaine formation.lab (interne).  
* **dig dhcpd.formation.lab :** Deuxième test pour vérifier que le problème ne vient pas seulement de une adresse.  
* **Wireshark sur le résolveur :** Wireshark est utilisé pour vérifier l'état complet des requêtes client-serveur (client-1 vers résolveur).  
  
**Résultat**  
  
![essai2](https://github.com/Correba/HE202271/assets/132346999/b3f8a45d-e64c-4620-b06f-fdbc7285e718)
  
**Conclusion**  
Le client sait contacter le résolveur et sait effectué des requêtes DNS cependant si la requête est pour le domaine formation.lab (interne) le résolveur ne trouve pas la réponse.  
  
## Description du problème
Le résolveur ne semble pas savoir que le SOA est responsable des information sur la zone formation.lab. Le plus probable est que le résolveur est mal configuré.  
  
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
  
![result2](https://github.com/Correba/HE202271/assets/132346999/f6770fa4-19ba-4929-aee5-d097050a5c86)
  
# Fichier 3
## Collecte de symptômes
**Commande**  
* **dig resolver.formation.lab :** Test pour vérifier le fonctionnement des requêtes DNS.  
* **Wireshark sur le résolveur :** Wireshark est utilisé vérifier la commmunication client-serveur et la réponse renvoyé.  
* **Log SOA :** Les log du SOA sont utilisé pour trouver le message d'erreur renvoyé au démarage du service DNS.  
  
**Résultat**  
  
![essai3](https://github.com/Correba/HE202271/assets/132346999/3fc724e9-3fd0-4ff4-961b-dc5e7f6abd11)
  
**Conclusion**  
Le résolveur reçois bien la requête et contacte bien le SOA pour obtenir une réponse sur le domaine formation.lab mais reçois un message d'erreur de la part du SOA.  
  
## Description du problème  
Le SOA ne semble pas pouvoir chargé la zone formation.lab au démarrage du service DNS. L'erreur la plus probable est une mauvaise configuration du fichier de zone de formation.lab.  
  
## Proposition de solution
**Solution**  
Le problème était que la zone ne finissais pas avec un . ce qui causait le service d’ajouter formation.lab a la fin de chaque adresse (soa.formation.lab.formation.lab). Ajout d’un  . a la fin de l'adresse du domaine (soa.formation.lab → soa.formation.lab.).
  
**Résultat**  
  
![result3](https://github.com/Correba/HE202271/assets/132346999/dde55869-a40f-4c20-b744-b0ece9c52515)
  