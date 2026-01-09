# 01 - Installation rapide

Ce qu'il faut:
- Git
- Java JDK 23
- NetBeans 24 (ou autre IDE)
- Maven: deja inclus dans le projet (Maven Wrapper: mvnw)

## Cloner le projet
```bash
git clone https://github.com/NiavlySDev/ParkingProjetS2.git
cd ParkingProjetS2
```

## Build (Maven Wrapper)

Windows:
```bat
mvnw.cmd -DskipTests clean package
```

Linux/Mac:
```sh
chmod +x mvnw
./mvnw -DskipTests clean package
```

Si ca build, c'est bon.