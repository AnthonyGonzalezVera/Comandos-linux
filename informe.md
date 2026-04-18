#  Informe – Práctica No. 1: Comandos de Linux

---

## 1. Título

**Creación y manipulación de archivos en Linux usando la terminal**

---

## 2. Tiempo de duración

Tiempo estimado: **45 minutos**

---

## 3. Fundamentos

Los sistemas operativos basados en Linux permiten la administración de archivos y directorios mediante el uso de comandos en la terminal. Esta práctica se centra en el uso de comandos básicos para crear, modificar, copiar, mover y eliminar archivos, así como en la redirección de información.

El comando `mkdir` se utiliza para crear carpetas, mientras que `cd` permite navegar entre ellas y `ls` visualizar su contenido. Estas herramientas son fundamentales para organizar la estructura de archivos.

Para trabajar con archivos se emplean comandos como `touch` para crearlos, `cp` para copiarlos y `mv` para moverlos o renombrarlos. Además, Linux permite redireccionar información usando `>` para sobrescribir archivos y `>>` para agregar contenido sin borrar lo anterior.

También se utilizan tuberías (`|`) para conectar comandos, como en el caso de `history`, que permite guardar el historial de comandos ejecutados en un archivo.

Finalmente, el comando `rm` permite eliminar archivos y `rmdir` eliminar carpetas vacías, siendo importante utilizarlos con precaución.

---

## 4. Conocimientos previos

* Comandos básicos de Linux
* Uso de terminal (Git Bash)
* Navegación en el sistema de archivos
* Uso básico de GitHub

---

## 5. Objetivos a alcanzar

* Crear estructuras de carpetas
* Manipular archivos correctamente
* Aplicar redirección de datos
* Utilizar tuberías (`|`)
* Comprender el uso de la terminal

---

## 6. Equipo necesario

* Computador con Windows/Linux
* Git Bash 
* Cuenta en GitHub
* Editor de código (Visual Studio Code)

---

## 7. Material de apoyo

* Documentación oficial de Linux
* Cheat sheet de comandos
* Guía de la asignatura

---

## 8. Procedimiento

###  Paso 1: Crear estructura de carpetas

```bash
mkdir proyecto_comandos
cd proyecto_comandos
mkdir documentos imagenes scripts
```

 **Captura: Estructura de carpetas creada**
![Paso 1](img/paso1.jpeg)

---

###  Paso 2: Crear archivo y agregar contenido

```bash
cd documentos
touch notas.txt
echo "Primera linea de notas" > notas.txt
echo "Segunda linea de notas" >> notas.txt
echo "Tercera linea de notas" >> notas.txt
cat notas.txt
```

 **Captura mostrando contenido del archivo notas.txt**
![Paso 2](img/paso2.jpeg)

---

###  Paso 3: Copiar y mover archivo

```bash
cp notas.txt ../scripts/backup_notas.txt
mv ../scripts/backup_notas.txt ../imagenes/
ls ../imagenes
```

 **Captura: Archivo copiado y movido correctamente**
![Paso 3](img/paso3.jpeg)

---

###  Paso 4: Redirección y edición de archivo

```bash
touch resumen.txt
cat notas.txt > resumen.txt
echo "Nueva linea agregada al resumen" >> resumen.txt
cat resumen.txt
```

 **Captura mostrando contenido del archivo resumen.txt**
![Paso 4](img/paso4.jpeg)

---

###  Paso 5: Eliminación y registro del historial

```bash
rm ../imagenes/backup_notas.txt
rmdir ../imagenes
history | cat > tarea-s1-Anthony_Gonzalez.txt
ls
```

 **Captura: Eliminación realizada y archivo de historial creado**
![Paso 5](img/paso5.jpeg)

---

## 9. Resultados esperados

Al finalizar la práctica se logró:

* Crear correctamente una estructura de carpetas
* Manipular archivos (crear, copiar, mover y eliminar)
* Aplicar redirección de contenido
* Generar un archivo con el historial de comandos

Las capturas de pantalla evidencian el correcto desarrollo de cada paso.

---

## 10. Bibliografía

* Red Hat. (2023). *Introducción a la línea de comandos en Linux*. Recuperado de https://www.redhat.com/es/topics/linux/what-is-linux *
* Proyecto GNU. (2023). *Manual de Bash*. Recuperado de https://www.gnu.org/software/bash/manual/bash.html  *



