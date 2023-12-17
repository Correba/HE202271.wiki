# Fichier 1
## Collecte de symptômes
**Commande**  
* **Wireshark sur le serveur mail:** Utilisé pour vérifier la connectivité entre le client et le serveur ainsi que l'état des trames SMTP et IMAP.  
* **Envoie de mail depuis client-1:** Utilisé pour vérifier les réponses du serveur pour une requête SMTP depuis client-1.  
* **Envoie de mail depuis client-2:** Utilisé pour vérifier les réponses du serveur pour une requête SMTP depuis client-2.  
  
**Résultat**  
  
![SMTP_error_client-1](https://github.com/Correba/HE202271/assets/132346999/4a2c5c8e-b3bb-421b-9e7c-0d39f564d990)
![SMTP_error_client-2](https://github.com/Correba/HE202271/assets/132346999/92f4837d-ee87-40e8-944a-5e128f7a5445)
![IMAP-POP](https://github.com/Correba/HE202271/assets/132346999/05cf8a67-d53d-4580-b9a6-c508b662ec12)
![IMAP-POP_flux_TCP](https://github.com/Correba/HE202271/assets/132346999/2f8f8859-f68a-405f-a225-7a48f105d736)
  
**Conclusion**  
Le service POSTFIX refuse les requêtes SMTP provenant des clients du domaine formation.lab. Le problème le plus probables est une erreur de configuration des permissions du service POSTFIX.  
  
## Description du problème  
Les deux clients sont capables de recevoir et lire leur mail à travers mutt mais ne sont pas capable d'envoyé de mail a d'autres utilisateur. Le fichier de configuration accepte les requêtes du réseau 182.168.0.0 /24 alors que l'adresse correcte du réseau est 192.168.0.0 /24.  
  
![POSTFIX_config_error](https://github.com/Correba/HE202271/assets/132346999/3fbe6fca-bf4f-4604-ac2b-eeb166621fc5)
  
## Proposition de solution
**Solution**  
* **Modification du fichier de configuration main.cf:** Adresse permise 182.168.0.0 /24 --> 192.168.0.0 /24.  
  
**Résultat**  
  
![POSTFIX_config_correction](https://github.com/Correba/HE202271/assets/132346999/6c7fb2ed-5cdc-458e-9927-a85d001d085e)
![SMTP_correct_client-1](https://github.com/Correba/HE202271/assets/132346999/bab25f80-61ec-4cd9-a611-371054101ded)
![SMTP_correct_client-2](https://github.com/Correba/HE202271/assets/132346999/0243eed3-515c-4c6e-95bc-dc0349b7eec6)
![MUTT_correct](https://github.com/Correba/HE202271/assets/132346999/5a85475d-8e1e-4f54-82ae-47238085ad38)
  
# Fichier 2
## Collecte de symptômes
**Commande**  
* **Wireshark sur le serveur mail:** Utilisé pour vérifier la connectivité entre le client et le serveur ainsi que l'état des trames SMTP et IMAP.  
* **Envoie de mail depuis client-1:** Utilisé pour vérifier les réponses du serveur pour une requête IMAP depuis client-1.  
* **Envoie de mail depuis client-2:** Utilisé pour vérifier les réponses du serveur pour une requête IMAP depuis client-2.  
  
**Résultat**  
  
![DOVECOT_error_client-1](https://github.com/Correba/HE202271/assets/132346999/787544dc-f807-478b-8c8b-0cca63a6ac18)
![DOVECOT_error_client-2](https://github.com/Correba/HE202271/assets/132346999/0402b413-18b2-4c96-80b3-788e37cd6129)
![DOVECOT_listen](https://github.com/Correba/HE202271/assets/132346999/d057360b-99d2-4296-9fdc-94aca51c20df)
![DOVECOT_log](https://github.com/Correba/HE202271/assets/132346999/174f81e5-3cb1-4796-884c-acb756d3f7bd)

  
**Conclusion**  
Les deux clients sont capables de d'envoyé des mail à travers des requêtes SMTP mais n'arrive pas à recevoir leur mail stocké sur le serveur mail. Le serveur est à l'écoute sur le port 110 (POP) et 143 (IMAP) donc le problème le plus probables est une erreur d'accèss ou de permissions.  
  
## Description du problème
Le serveur mail n'a pas les permissions mail qui devrait lui permettre d'accéder au inbox de chacun des utilisateur et donc ne peut pas récupérer les mail stocké sur le serveur.  
  
![conf_error](https://github.com/Correba/HE202271/assets/132346999/962e5c19-6fe6-44e8-9223-bb46705bbf29)

  
## Proposition de solution
**Solution**  
* **Ajout des permissions mail pour le service DOVECOT:** mail_privileged_group = mail
  
**Résultat**  
  
![conf_correct](https://github.com/Correba/HE202271/assets/132346999/53ebb0ec-0e9a-4bd4-ae2a-c642420066b8)
![DOVECOT_correct_client-1](https://github.com/Correba/HE202271/assets/132346999/9925bc60-f83c-4394-922d-b74042ae4422)
![DOVECOT_correct_client-2](https://github.com/Correba/HE202271/assets/132346999/b6943acc-ff37-410e-8e88-d42741f79c06)
  