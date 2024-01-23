# Instal·lar git

Primer hauren de crear un compte a [GitHub](https://github.com/)

A la terminal escribim la comanda:
* `$ sudo apt install git`

I configurem el nostre usuari amb les comandes:
* $ `git config --global user.name "John Doe"`
* $ `git config --global user.email johndoe@example.com`

# Git a Visual Studio

Obrim una terminal (que sigui tipus bash)

![image](https://github.com/smorata1/CursBSDocs/assets/156090182/ca2d436d-9f8a-4f50-ba8f-f9f37eefd1e3)

I iniciem git:
* `$ git init` 

## Pujem els fitxers al repositori de github

A la terminal, afegim tots els fitxers per pujar-los a git
* `$ git add -A` 

Fem un commit dels fitxers afegits, per preparar-los per pujar. Als commits s'ha d'incloure un missatge, és convenient que sigui descriptiu ja que ens ajudarà a saber quins canvis s'han fet als fitxer. Amb git, podrem veure un historial de canvis i tornar a algun punt concret si ho volem.
* $ `git commit -m “Inici bootstrap”` 

Afegim la ruta del repositori remot que tenim a github:
* $`git remote add origin https://github.com/_elVostreUsuari_/_nomDelRepositori_.git`

Amb aquesta comanda podem veure si la ruta és correcta i si podem fer push i fetch (pujar i baixar a git)

* $ `git remote -v`

Ja podem pujar els nostres fitxers fent un push:
* $ `git push origin master `


