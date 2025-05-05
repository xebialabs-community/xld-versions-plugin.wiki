Phase aller : Changement CHG0000506624 le 14 janv. 2025 

Phase retour : Changement [CHG0000506640](https://groupebpce.service-now.com/change_request.do?sys_id=99e390e92b165214a259f662ce91bf2d&sysparm_record_target=change_request&sysparm_record_row=3&sysparm_record_rows=3&sysparm_record_list=assigned_to%3Dddb77b6887528910db5332e83cbb3508%5Eactive%3Dtrue%5EORDERBYstart_date%5EORDERBYsys_id) le 23 janv. 2025 

1/ Environnement de production :

L'environnement de production de l'application C3FO3 est constitué par 2 serveurs batchs :

1 serveur nominal sur SIRIUS : SLPCFRC3FO35837
1 serveur de backup sur VEGA : SLPCFRC3FO33735


2/ Contrôles avant PRA :

Vérification présence des fichiers envoyés par le host sur le serveur de backup slpcfrc3fo33735 (les fichiers sont envoyés sur les 2 serveurs batchs de l'application, nominal et backup) : 


=> Les fichiers ont bien été reçus sur le serveur de backup.

3/ Mise en place du PRA :

Le PRA de l'application C3FO3 s'appuie sur une unité de soumission en mode back up, pour tester le PRA, il suffit de suspendre l'agent VTOM du serveur nominal, VTOM exécutera automatiquement les jobs sur le serveur backup :



4/ Validation du PRA : 

Vérification que les traitements batchs se soient bien exécutés sur le serveur back-up (SLPCFRC3FO33735) :

traitements du 14/15 janvier :  


traitements du 15/16 janvier :




5/ retour en situation nominale (traitements exécutés sur le serveur sirius SLPCFRC3FO35837) : 

Remise en ligne de l'agent VTOM du serveur slpcfrc3fo35837 :





6/ Validation retour en situation nominale

Vérification que les traitements batchs se soient bien exécutés sur le serveur nominal SLPCFRC3FO35837 :