# Commande git

## Récupérer le repository 
git clone https://github.com/MelvinC9/formation-git.git

## Déplacer dans le dossier
cd formation-git (nom du dossier)

## Etat des modifications du dossier
git status

## Ajout en mémoire des fichiers
git add .


## Pré envoi des modifications
git commit -m "Mon premier commit"

## Annuler
git checkout -- .

## Envoi 
git push

## Créer un branche
git checkout -b nom_de_la_branche

## Synchroniser la branche master
git checkout master
git fetch
git pull

## Synchroniser la branche master sur une autre branche
git merge master
git push


