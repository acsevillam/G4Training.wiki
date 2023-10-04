[[Home]]

Para este ejercicio vamos a tomar como punto de partida el código de _[Testing1](https://github.com/acsevillam/G4Training/tree/Testing1)_ descrito en la sección anterior. Con este propósito en mente abrimos una terminal en el directorio de trabajo, en nuestro caso `G4WORK=~/workspace/G4WORK`, clonamos de GitHub el código fuente y renombramos el directorio usando los comandos:

```shell
G4WORK=~/workspace/G4WORK
```

```shell
cd $G4WORK
git clone -b Testing1 https://github.com/acsevillam/G4Training
mv G4Training Testing1_1
```

Con el objetivo de verificar que todo funciona correctamente procedemos a compilar el código por defecto de _Testing1_:

```shell
cd $G4WORK
mkdir Testing1_1-build
cd Testing1_1-build
cmake ../Testing1_1
#make -jN
make -j2
```
donde N es el número de núcleos disponibles del equipo, por ejemplo nosotros utilizaremos N=2.

A continuación ejecutamos la simulación en modo de interfaz gráfica:

```shell
./Testing1
```
Una vez se inicialice la simulación, en la barra de comandos de la interfaz de G4 podemos correr 100 eventos por medio del comando:

```shell
/run/beamOn 100
```

Para cerrar la interfaz gráfica de G4 debemos escribir el comando:

```shell
exit
```

**Problema predefinido en Testing1**

<p align="center">
<img src="https://github.com/acsevillam/G4Training/assets/34175617/a7fa0342-f417-4fdf-b07e-ab6cdad5cd42" alt="drawing" width="800"/>
</p>

# ¡Manos a la obra!

El objetivo ahora es modificar el código de Testing1 para modelar la situación que se describe a continuación:

<p align="center">
<img src="https://github.com/acsevillam/G4Training/assets/34175617/e0942b07-11fe-43b2-a61b-5efa2f247ea2" alt="drawing" width="800"/>
</p>

***Pregunta problema: ¿Cómo es el deposito de dosis (energía por unidad de masa) en profundidad para un haz de protones de uso en radioterapia?***

En principio, podemos identificar que archivos de nuestra simulación debemos modificar. En este caso será: T1PrimaryGeneratorAction.cc y T1DetectorContruction.cc. Sin embargo, también será necesario incluir instrucciones adicionales con el objeto de colectar y almacenar los datos que son importantes para resolver la pregunta problema.

## Generador de primarios

**Particle Gun**  
Se define para todo un conjunto de eventos (run) una única posición, momentum, energía y tipo de partícula iniciales.

**Step 1. Cambiar el tipo de partícula a 'proton' y modificar su energía cinética (K)**  

_Testing1/src/T1PrimaryGeneratorAction.cc:28 => Step 1A_
>```c++  
> particleTable->FindParticle(particleName="gamma");
>```
> Cambiar por:
> ```c++  
> particleTable->FindParticle(particleName="proton");
> ```

_Testing1/src/T1PrimaryGeneratorAction.cc:33 => Step 1B_
>```c++  
> fParticleGun->SetParticleEnergy(1.*MeV);
>```
> Cambiar por:
> ```c++  
> fParticleGun->SetParticleEnergy(200.*MeV);
> ```

## Geometría

### Volúmenes geométrico, lógico y físico

En G4, la definición de la geometría a simular se realiza en tres niveles o tipo de volúmenes que deben ser definidos:

| Volumen    | Clase de G4       | Descripción |
| ------- | ----------------- | ------------- |
| Geométrico | G4VSolid | Forma, dimensiones, operaciones booleanas ([ver más](https://geant4-userdoc.web.cern.ch/UsersGuides/ForApplicationDeveloper/html/Detector/Geometry/geomSolids.html)) |
| Lógico     | G4LogicalVolume   | Volumen geométrico + Material ([ver más](https://geant4-userdoc.web.cern.ch/UsersGuides/ForApplicationDeveloper/html/Detector/Geometry/geomLogical.html)) |
| Físico     | G4VPhysicalVolume | Volumen lógico + Ubicación en volumen madre (Traslación y Rotación) ([ver más](https://geant4-userdoc.web.cern.ch/UsersGuides/ForApplicationDeveloper/html/Detector/Geometry/geomPhysical.html)) |

**Step 2. Modifique el tamaño del volumen sensible**

_Testing1/src/T1DetectorContruction.cc:111 => Step 2A_

>```c++  
> G4double sdCube_dx = (2./2.)*cm, sdCube_dy=sdCube_dx, sdCube_dz=sdCube_dx;
>```
> Cambiar por:
> ```c++  
> G4double sdCube_dx = (50./2.)*cm, sdCube_dy=sdCube_dx, sdCube_dz=sdCube_dx;
> ```

## Scoring

**Step 3. Guarde la información de la energía depositada en el volumen sensible:**

_Testing1/Testing1.cc:45 => Step 3A_

>Agregar:
>```c++  
> G4ScoringManager * scoringManager = G4ScoringManager::GetScoringManager();
> scoringManager->SetVerboseLevel(1);
>```

_Testing1/mac/init_vis.mac:17 => Step 3B_

>Agregar:
>```shell 
> /control/execute mac/scorers.mac
>```

_Testing1/mac/run1.mac:18 => Step 3C_

>Agregar:
>```shell 
> /control/execute mac/scorers.mac
>```

_Testing1/mac/run1.mac:30 => Step 3D_

>Agregar:
>```shell 
> /score/dumpQuantityToFile Mesh2 dose analysis/dose_profile.out
> /score/dumpQuantityToFile Mesh2 protonCellFlux analysis/dose_profile.out
>```

El listado completo de los primitive scorers disponibles en G4 se presenta en ([Geant4 Primitive Scorers](https://indico.cern.ch/event/866056/contributions/3648985/attachments/2110177/3551456/Scoring.pdf))

## Ejecución de la simulación

Previo al proceso de ejecución, es requerido compilar de nuevo la simulación con los cambios realizados, para ello utilizamos los comandos:

```shell 
cd $G4WORK/Testing1_1-build
#make -jN
make -j2
```
donde N es el número de núcleos disponibles del equipo, por ejemplo nosotros utilizaremos N=2.

y verificamos que todo esté funcionando bien simulando 1 evento a través de la interfaz gráfica de G4:

```shell 
./Testing1
```

cuando se abra la ventana de la aplicación, lanzamos un evento escribiendo la instrucción `/run/beamOn 1` en la línea de comandos de G4.

Para ejecutar una corrida larga de la simulación no es necesario activar la interfaz gráfica de G4, para ello vamos a ejecutar nuestra simulación en modo shell o consola utilizando el comando:

```shell 
 cd $G4WORK/Testing1_1-build
 ./Testing1 mac/run1.mac
```

## Análisis de datos

Resultado de la ejecución de la simulación fueron creados dos archivos en la ubicación `$G4WORK/Testing1/analysis` con los datos de salida de nuestra simulación. Para graficar estos resultados debemos acceder al siguiente notebook de python ([[Google colab | https://colab.research.google.com/github/acsevillam/G4Training/blob/plotting/PDD.ipynb]]), importar los archivos de salida y correr todas las celdas.

**Single proton vs proton beam**

<p align="center">
<img width="700" alt="single_proton" src="https://github.com/acsevillam/G4Training/assets/34175617/8d33a87b-616c-456b-bc4e-e80f664e372f">
</p>

<p align="center">
<img width="700" alt="proton_beam" src="https://github.com/acsevillam/G4Training/assets/34175617/12c98cff-f56d-48f6-8f1f-62b3672a0b60">
</p>

**Perfiles de dosis en profundidad para haces de protones**

<p align="center">
<img src="https://github.com/acsevillam/G4Training/assets/34175617/3ccb4813-2fa0-4efb-a98a-64630a2ca482" alt="img006" width="700"/>
</p>

**Conformación de la dosis en protonterapia**

<p align="center">
<img src="https://github.com/acsevillam/G4Training/assets/34175617/c16698bd-5193-4e51-aed6-b9fb8dbb1b61" alt="img006" width="700"/>
</p>

**Fluencia de protones en profundidad y rango proyectado**

<p align="center">
<img src="https://github.com/acsevillam/G4Training/assets/34175617/00f3e254-7cba-4c25-a1bb-42f461800032" alt="img006" width="680"/>
</p>

<p align="center">
<img src="https://github.com/acsevillam/G4Training/assets/34175617/4196b69e-3c32-4503-93ec-c76d1332742e" alt="img006" width="450"/>
</p>


