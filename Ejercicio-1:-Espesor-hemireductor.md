## (Step 1) Modificar la geometría

```c++
// Get nist material manager 
G4NistManager* nist = G4NistManager::Instance();  
```

**Cambiar el material de el volumen "mundo" a aire**

```c++ title="/src/components/HelloCodeTitle.js"
// Define materials  
G4Material* Vacuum = nist->FindOrBuildMaterial("G4_Galactic");
```




[[Análsis de datos | https://colab.research.google.com/github/acsevillam/G4Training/blob/plotting/PDD.ipynb]]