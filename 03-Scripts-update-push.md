# 03 - Scripts Update et Push

On utilise des scripts pour eviter les erreurs Git.

## UPDATE (mettre a jour ta branche)
Ca fait:
- se met sur ta branche
- git pull (ta branche)
- git fetch origin
- merge origin/main dans ta branche

## PUSH (envoyer ton travail)
Ca fait:
- git add -A
- demande un message de commit
- commit
- push sur ta branche

## Windows PowerShell
Update:
```powershell
.\scripts\windows\ps1\update_sylvain.ps1
```

Push:
```powershell
.\scripts\windows\ps1\push_sylvain.ps1
```

## Windows CMD
Update:
```bat
scripts\windows\cmd\update_sylvain.cmd
```

Push:
```bat
scripts\windows\cmd\push_sylvain.cmd
```

## Linux/Mac
Une fois:
```sh
chmod +x scripts/linux/*.sh
```

Update:
```sh
./scripts/linux/update_sylvain.sh
```

Push:
```sh
./scripts/linux/push_sylvain.sh
```