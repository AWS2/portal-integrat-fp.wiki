Per fer l'apartat de Digest (Envia correus de manera periòdica) haurem de fer:

> Configura el correu y configuració del projecte de django per a correus

> Una comanda de django

> Una tasca de crontab

Primer de tot farem registrarem un nou correu electrònic a Gmail (en cas de no voler utilitzar el personal).
Una vegada creat el correu tindrem que configurar-lo per tal que el nostre projecto el pugui fer servir, per això anirem a:
Compte de Google --> Seguretat --> Accés d’aplicacions menys segures.
Aquest apartat per defecte ens ve desactivat y no el podríem fer servir aquest correu, per això el hem d'activar.

Ara que tenim configurat el correu tindrem que configurar l'arxiu "settings.py"
Per el nostre cas tindrem que posar la següent informació:

***

EMAIL_HOST = <smtp.gmail.com>

EMAIL_PORT = <el_port_que_volem_utilitzar_per_enviar_el_correus>

EMAIL_HOST_USER = <el_correu_que_hem_creat_prèviament>

EMAIL_HOST_PASSWORD = <la_password_del_correu_que_hem_creat>

EMAIL_USE_TLS = <True>

EMAIL_USE_SSL = <False>

***

Ara mateix el nostre projecte ja te les dades per poder enviar correus, ara el que farem serà el mètode per crear aquest correu i enviar-lo.

Per això hem de crear la carpeta "management" i a dins d'aquesta la carpeta "commands", una vegada tenim la estructura feta, crearem un nou arxiu amb el nom de que li volem donar a la comanda.

Una vegada feta la comanda i que hagem comprovat que funciona correctament, haurem de crear una tasca al nostre crontab per tal de que es faci de manera per periòdica.
