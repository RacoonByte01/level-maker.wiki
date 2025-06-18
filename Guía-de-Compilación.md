# 📦 Guía de Compilación - Level Maker

El proyecto al usar el lenguaje `java` se compila como cualquier proyecto en este lenguaje.

## 🐧 UNIX

### Crear los binarios de java _(`.class`)_:

1. Clonar el repositorio:
    ```sh
    git clone https://github.com/RacoonByte01/level-maker.git
    ```
2. Deberemos compilar el programa en java:

    ```sh
    cd level-maker/src
    mkdir ../bin
    javac -d ../bin -cp "libs/mysql-connector-j-8.0.33.jar:" main/Main.java
    ```

    > Esto creará los archivos `.class` del proyecto.

3. Ejecutar el programa en esta forma **opcional**:

    ```sh
    cp -r assets ../bin
    cp db/db.cfg ../bin/db
    cd ../bin
    java -cp "../src/libs/mysql-connector-j-8.0.33.jar:" main/Main
    ```

### Crear el ejecutable de java _(`.jar`)_:

1. Si se ha ejecutado el binario de java con anterioridad habrá que limpiar el proyecto para que pese menos **opcional**:

    ```sh
    cd ../bin
    rm -rf assets
    rm db/db.cfg
    ```

2. Comprimir los binarios en un ejecutable de java `.jar`:
    ```sh
    cd ../bin
    mkdir -p ../build/db
    cp -r ../src/libs ../build
    cp -r ../src/assets ../build
    cp ../src/db/db.cfg ../build/db
    jar -cvfm ../build/lever-maker.jar ../MANIFEST.MF *
    ```

---

## 🪟 DOS

> [!note]
> Se realiza de forma idéntica al de los sistemas UNIX con la diferencia de sustituir el caracter `:` por `;`.

### Crear los binarios de java _(`.class`)_:

1. Clonar el repositorio:
    ```sh
    git clone https://github.com/RacoonByte01/level-maker.git
    ```
2. Deberemos compilar el programa en java:

    ```sh
    cd level-maker/src
    mkdir ../bin
    javac -d ../bin -cp "libs/mysql-connector-j-8.0.33.jar;" main/Main.java
    ```

    > Esto creará los archivos `.class` del proyecto.

3. Ejecutar el programa en esta forma **opcional**:

    ```sh
    cp -r assets ../bin
    cp db/db.cfg ../bin/db
    cd ../bin
    java -cp "../src/libs/mysql-connector-j-8.0.33.jar;" main/Main
    ```

### Crear el ejecutable de java _(`.jar`)_:

1. Si se ha ejecutado el binario de java con anterioridad habrá que limpiar el proyecto para que pese menos **opcional**:

    ```sh
    cd ../bin
    rm -rf assets
    rm db/db.cfg
    ```

2. Comprimir los binarios en un ejecutable de java `.jar`:
    ```sh
    cd ../bin
    mkdir -p ../build/db
    cp -r ../src/libs ../build
    cp -r ../src/assets ../build
    cp ../src/db/db.cfg ../build/db
    jar -cvfm ../build/lever-maker.jar ../MANIFEST.MF *
    ```

## [Usar el compilado](https://github.com/RacoonByte01/level-maker/releases)
