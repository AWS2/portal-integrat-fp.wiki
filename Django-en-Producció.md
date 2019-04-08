Per ficar Django a producció, primer, seguirme els passos que hi ha al (fins crear el superuser) [Readme](https://github.com/AWS2/BorsaDeTreball/blob/master/README.md)

Despres de crear el superusuari, anirem a la nostra carpeta del projecte (BorsaDeTreball), y canviarem el fitxer de settings.py

_(env)$ nano BorsaDeTreball/settings.py_

I ficarem la seguent linea al final del fitxer

_STATIC_ROOT = os.path.join(BASE_DIR, "static/")_

Despres de fer aixo, utilitzarem la seguent comanda per crear una carpeta on estigui tot el contingut que es fara public

_python3 manage.py collectstatic_

Una vegada tenim la carpeta static, 