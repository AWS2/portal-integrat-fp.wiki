Per ficar Django a producció, primer, seguirme els passos que hi ha al (fins crear el superuser) [Readme](https://github.com/AWS2/BorsaDeTreball/blob/master/README.md)

Despres de crear el superusuari, anirem a la nostra carpeta del projecte (BorsaDeTreball), y canviarem el fitxer de settings.py

> (env)$ cd BorsaDeTreball

> (env)$ nano BorsaDeTreball/settings.py

I ficarem la seguent linea al final del fitxer

> STATIC_ROOT = os.path.join(BASE_DIR, "static/")

aprofitarem, i també cambiarem la linea de "ALLOWED_HOSTS", i ficarem el nostre domini, per exemple:

> ALLOWED_HOSTS = ['borsapp.cf']

Despres de fer aixo, utilitzarem la seguent comanda per crear una carpeta on estigui tot el contingut que es farà public

> python3 manage.py collectstatic

Una vegada tenim la carpeta static, anirem al fitxer de configuració de apache, i ficarem la nostra propia configuració

> sudo nano /etc/apache2/sites-available/000-default.conf

***
       Alias /static /home/ubuntu/BorsaDeTreball/static
       <Directory /home/ubuntu/BorsaDeTreball/static>
            Require all granted
       </Directory>

       <Directory /home/ubuntu/BorsaDeTreball/BorsaDeTreball>
         <Files wsgi.py>
            Require all granted
         </Files>
       </Directory>

       WSGIDaemonProcess myproject python-path=/home/ubuntu/BorsaDeTreball python-home=/home/ubuntu/BorsaDeTreball/env
       WSGIProcessGroup myproject
       WSGIScriptAlias / /home/ubuntu/BorsaDeTreball/BorsaDeTreball/wsgi.py

***

Una vegada tenim tot aixo configurat, donarem els permisos necessaris, i posarem que apache sigui l'owner del fitxer sqlite i la nostra carpeta

(D'es de fora de la carpeta)

> chmod 664 BorsaDeTreball/db.sqlite3

> sudo chown www-data BorsaDeTreball/db.sqlite3

> sudo chown www-data BorsaDeTreball

una vegada fet això, reiniciarem l'apache i podrem veure que tenim Django pujat
