## (Step 1) Modificar la geometría

```c++
// Get nist material manager 
G4NistManager* nist = G4NistManager::Instance();  
```

**Cambiar el material de el volumen "mundo" a aire**

<p style="font-size: 9pt; padding-bottom: 0px; margin-bottom: 0;">Testing1/src/T1DetectorContruction.cc:27-28</p>  

```c++ 
// Define materials  
G4Material* Vacuum = nist->FindOrBuildMaterial("G4_Galactic");
```




[[Análsis de datos | https://colab.research.google.com/github/acsevillam/G4Training/blob/plotting/PDD.ipynb]]