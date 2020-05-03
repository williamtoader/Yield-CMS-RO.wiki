# Plugin-uri de backend
Locația fișierelor: `ncld_plugin_manager/plugins/folder_plugin`
### Format manifest
`manifest.json`
``` json
{
  "name": "nume-plugin",
  "actions": {
    "actiunea1": "comanda1 parametrii",
    "actiunea2": "comanda2 parametrii"
  }
}
```

## Auto API

### Adăugarea pluginurilor la API
Se va adăuga după ultimul `require` din `ncld_plugin_manager/auto_api.php` următoarea linie de cod:
`loadPluginFrom("plugins/folder_plugin");`

### Utilizarea API-ului  
---
⚠Important! Toate comenzile au un timeout implicit de 2 secunde după care procesul va fi terminat, pentru a nu supraîncărca serverul.  

Odată autentificat prin cookie, utilizatorul CMS-ului va avea acces la plugin-uri. Pentru apel se vor lua în calcul următoarii parametrii la un request HTTP de tip POST către `ncld_plugin_manager/auto_api.php`: obligatoriu `type`, `plugin`, `action`, opțional `data`.

---
**Cazul 1**  
`type` are valoarea `basic`  
Comanda specificată va primi următoarele date prin **stdin**:  
```
BASIC
```
Datele pe care programul le va afișa în **stdout** vor fi trimise ca răspuns pentru requestul HTTP.  

---
**Cazul 2**  
`type` are valoarea `basic` și are parametrul opțional `data` setat   
Comanda specificată va primi următoarele date prin **stdin**:  
```
BASIC_PUT
aici va fi conținutul parametrului data
```
Datele pe care programul le va afișa în **stdout** vor fi trimise ca răspuns pentru requestul HTTP.  

---
**Cazul 3**  
`type` are valoarea `file_upload` + parametru de tip fișier `file`  
Comanda specificată va primi următoarele date prin **stdin**:  
```
FILE
{"filename": "nume_fișier.extensie", "tmp": "/locatie/fișier/temporar"}
```
Datele pe care programul le va afișa în **stdout** vor fi trimise ca răspuns pentru requestul HTTP.  

---
**Cazul 4**  
`type` are valoarea `file_upload` și are parametrul opțional `data` setat + parametru de tip fișier `file`  
Comanda specificată va primi următoarele date prin **stdin**:  
```
FILE_PUT
{"filename": "nume_fișier.extensie", "tmp": "/locatie/fișier/temporar"}
aici va fi conținutul parametrului data
```
Datele pe care programul le va afișa în **stdout** vor fi trimise ca răspuns pentru requestul HTTP.

---