# 08 - FAQ (problemes courants)

## Je ne peux pas push sur main
Normal: main est protege.

## Push refuse (non-fast-forward)
Tu n'es pas a jour.
Fais UPDATE puis reessaie.

## Conflits de merge
Deux personnes ont modifie le meme fichier.
Il faut resoudre les conflits puis commit/push.

## Je suis sur la mauvaise branche
```bash
git branch
git switch sylvain
```

## Mettre a jour depuis main sans script
```bash
git fetch origin main
git merge origin/main
```