[[Home]]

Para este ejercicio vamos a tomar como punto de partida el código de _[Testing1](https://github.com/acsevillam/G4Training/tree/Testing1)_ descrito en la sección anterior. Con este propósito en mente abrimos una terminal en el directorio de trabajo, en nuestro caso `G4WORK=~/workspace/G4WORK`, clonamos de GitHub el código fuente y renombramos el directorio usando los comandos:

```shell
cd $G4WORK
git clone -b Testing1 https://github.com/acsevillam/G4Training
mv G4Training Testing1_2
```

Con el objetivo de verificar que todo funciona correctamente procedemos a compilar el código por defecto de _Testing1_:

```shell
cd $G4WORK
mkdir Testing1_2-build
cd Testing1_2-build
cmake ../Testing1_2
#make -jN
make -j2
```
donde N es el número de núcleos disponibles del equipo.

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
<img src="https://github.com/acsevillam/G4Training/assets/34175617/f3546a73-bd50-4b85-8968-95131c355181" alt="img003" width="800"/>
</p>

# ¡Manos a la obra!

El objetivo ahora es modificar el código de Testing1 para modelar la situación que se describe a continuación:

<p align="center">
<img src="https://github.com/acsevillam/G4Training/assets/34175617/cab6c269-552f-4897-80cc-a777bf943d3f" alt="img005" width="800"/>
</p>

***Pregunta problema: ¿Cuál es el espesor hemireductor equivalente en Pb para un haz de fotones de 662keV?***

En principio, podemos identificar que archivos de nuestra simulación debemos modificar. En este caso será: T1PrimaryGeneratorAction.cc (Energía del haz) y T1DetectorContruction.cc (Materiales, volumen geométrico, lógico y físico). Sin embargo, también será necesario incluir instrucciones adicionales con el objeto de colectar y almacenar los datos que son importantes para resolver la pregunta problema.

## Generador de primarios

**Particle Gun**  
Se define para todo un conjunto de eventos (run) una única posición, momentum, energía y tipo de partícula iniciales.

**Step 1. Cambiar la energía cinética (K) del haz de fotones**  

_Testing1/src/T1PrimaryGeneratorAction.cc:33 => Step 1A_
>```c++  
> fParticleGun->SetParticleEnergy(1.*MeV);
>```
> Cambiar por:
> ```c++  
> fParticleGun->SetParticleEnergy(662.*keV);
> ```

## Geometría

### Materiales

En G4 los materiales se definen a partir de instancias de las clases: _G4Material_ > _G4Element_ > _G4Isotope_. Sin embargo, los materiales utilizados comúnmente en aplicaciones como detectores, blindajes, bioquímica, HEP, entre otros; se encuentran predefinidos y pueden ser construidos por medio del método _FindOrBuildMaterial("NombreClave")_ de la clase _G4NistManager_, así:

```c++
// Get nist material manager 
G4NistManager* nist = G4NistManager::Instance();
G4Material* Water = nist->FindOrBuildMaterial("G4_WATER");  
```

El listado completo de los materiales que pueden ser construidos mediante la clase _G4NistManager_ se presenta en ([Geant4 Material Database](https://geant4-userdoc.web.cern.ch/UsersGuides/ForApplicationDeveloper/html/Appendix/materialNames.html))

**Step 2. Modifique el material del volumen "mundo" a aire**  

_Testing1/src/T1DetectorContruction.cc:41 => Step 2A_
>```c++  
>G4Material* Vacuum = nist->FindOrBuildMaterial("G4_Galactic");
>```
> Cambiar por:
> ```c++  
> G4Material* Air = nist->FindOrBuildMaterial("G4_AIR");
> ```

_Testing1/src/T1DetectorContruction.cc:59 => Step 2B_

>```c++  
>auto world_log = new G4LogicalVolume(world_geo,Vacuum,"world_log");
>```  
>Cambiar por:
>```c++  
>auto world_log = new G4LogicalVolume(world_geo,Air,"world_log");
>```

**Step 3. Modifique el material del volumen "sensible" a NaI**  

***

### Volúmenes geométrico, lógico y físico

En G4, la definición de la geometría a simular se realiza en tres niveles o tipo de volúmenes que deben ser definidos:

| Volumen    | Clase de G4       | Descripción |
| ------- | ----------------- | ------------- |
| Geométrico | G4VSolid | Forma, dimensiones, operaciones booleanas ([ver más](https://geant4-userdoc.web.cern.ch/UsersGuides/ForApplicationDeveloper/html/Detector/Geometry/geomSolids.html)) |
| Lógico     | G4LogicalVolume   | Volumen geométrico + Material ([ver más](https://geant4-userdoc.web.cern.ch/UsersGuides/ForApplicationDeveloper/html/Detector/Geometry/geomLogical.html)) |
| Físico     | G4VPhysicalVolume | Volumen lógico + Ubicación en volumen madre (Traslación y Rotación) ([ver más](https://geant4-userdoc.web.cern.ch/UsersGuides/ForApplicationDeveloper/html/Detector/Geometry/geomPhysical.html)) |

**Step 4. Agregue un nuevo volumen al setup**

_Testing1/src/T1DetectorContruction.cc:95 => Step 4A_

>Agregar:
>```c++  
>G4Material* Pb = nist->FindOrBuildMaterial("G4_Pb");
>```

***Volumen geométrico:***

_Testing1/src/T1DetectorContruction.cc:105 => Step 4B_

>Agregar:
>```c++
>G4double leadLayer_dx = (10./2.)*mm, leadLayer_dy=(50./2.)*cm, leadLayer_dz=leadLayer_dy;
>auto leadLayer_geo = new G4Box("leadLayer_geo", leadLayer_dx, leadLayer_dy, leadLayer_dz);
>```

***Volumen lógico:***

_Testing1/src/T1DetectorContruction.cc:120 => Step 4C_

>Agregar:
>```c++
>auto leadLayer_log = new G4LogicalVolume(leadLayer_geo,Pb,"leadLayer_log");
>
>G4VisAttributes* leadLayerVisAtt;
>leadLayerVisAtt= new G4VisAttributes(G4Colour(1.0,1.0,0.0,1.0));
>leadLayerVisAtt->SetVisibility(true);
>
>leadLayer_log -> SetVisAttributes(leadLayerVisAtt);
>```

***Volumen físico:***

_Testing1/src/T1DetectorContruction.cc:148 => Step 4D_

>Agregar:
>```c++
> new G4PVPlacement(0,              //no rotation
>    G4ThreeVector(0,0,0),          //at (0,0,0)
>    leadLayer_log,                 //its logical volume
>    "leadLayer_phys",              //its name
>    motherVolume,                  //its mother  volume
>    false,                         //no boolean operation
>    0,                             //copy number
>    true);                         //overlaps checking
>```

_Testing1/src/T1DetectorContruction.cc:161 => Step 4E_
>```c++  
>    G4ThreeVector(0,0,0),   	    //at (0,0,0)
>```
> Cambiar por:
> ```c++  
>    G4ThreeVector(100*cm,0,0),     //at (100,0,0) cm
> ```

## Scoring

Step 5. Guarde la información de los eventos que depositan energía en el volumen sensible

_Testing1/src/T1ActionInitialization.cc:19 - 28 => Step 5A - Step 5B_

>Agregar:
>```c++  
> auto runAction = new T1RunAction;
> SetUserAction(runAction);
>```

_Testing1/src/T1ActionInitialization.cc:32 => Step 5C_

>Agregar:
>```c++  
> auto eventAction = new T1EventAction(runAction);
> SetUserAction(eventAction);
>```

_Testing1/src/T1ActionInitialization.cc:36 => Step 5D_

>Agregar:
>```c++  
> SetUserAction(new T1SteppingAction(eventAction));
>```

_Testing1/src/T1DetectorConstruction.cc:141 => Step 5E_

>Agregar:
>```c++  
> fScoringVolumeVector.push_back(sdCube_log);
>```


## Ejecución de la simulación

Step 6. Guarde la información de los eventos que depositan energía en el volumen sensible

_Testing1/mac/run1.mac:24 => Step 6A_

>Agregar:
>```c++  
> /run/beamOn 100000
> /run/beamOn 100000
> /run/beamOn 100000
> /run/beamOn 100000
>```

Previo al proceso de ejecución, es requerido compilar de nuevo la simulación con los cambios realizados, para ello utilizamos los comandos:

```
cd $G4WORK/Testing1_2-build
#make -jN
make -j2
````

donde N es el número de núcleos disponibles del equipo, por ejemplo nosotros utilizaremos N=2.

y verificamos que todo esté funcionando bien simulando 1 evento a través de la interfaz gráfica de G4:

```
./Testing1
```

cuando se abra la ventana de la aplicación, lanzamos un evento escribiendo la instrucción `/run/beamOn 1` en la línea de comandos de G4.

Para ejecutar una corrida larga de la simulación no es necesario activar la interfaz gráfica de G4, para ello vamos a ejecutar nuestra simulación en modo shell o consola utilizando el comando:

```
 cd $G4WORK/Testing1_2-build
 ./Testing1 mac/run1.mac
```

## Análisis de datos

Resultado de la ejecución de la simulación se imprime en la terminal la facción de eventos que fueron detectados (o depositaron energía en el volumen sensible). Ahora ejecute la simulación para diferentes espesores de Pb entre 1 - 10 mm y registre los datos en el arreglo disponible en el siguiente notebook de python ([Google colab](https://colab.research.google.com/github/acsevillam/G4Training/blob/plotting/HVL.ipynb)). Luego de registrar los datos resultado de la simulación debemos correr todas las celdas.

<p align="left">
<img src="https://github.com/acsevillam/G4Training/assets/34175617/8ea75594-9575-460a-aa15-7d4a5f81d69a" alt="img007" width="450"/>
</p>


