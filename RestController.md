
# Erstellen 
Ein RestController ist eine Klasse welche mit der Annotation `@RestController` angegeben wird.
RestControllern wird ein [[Service|Services]]  übergeben welcher sich um die Verarbeitung der Daten kümmert.

# Path
`src/main/kotlin/com/example/atlasbackend/controller`

# Mapping 
In unseren RestControllern Mappen wir unsere Restful API.
Allen RestControllern wir die Annotation `@RequestMapping("/api/")` zugewiesen.

Für jede unsere Hauptrouten erstellen wir einen Controller welcher sich um diese Route kümmert.

Innerhalb der RestController wird Funktionen über Annotations eine Route zugewiesen : 
* `@GetMapping(/route/...)`
* `@PostMapping(/route/...)`
* `@PutMapping(/route/...)`
* `@DeleteMapping(/route/...)`

# Funktionen 
In den Funktionen werden die Daten der Request an die [[Services|Services]] weitergegeben.

In den Argumenten der Funktion kann man mit der Annotation `@RequestBody` den body der Request übergeben und mit `@PathVariable` die Pfadvariable übergeben.

## Security 
Um überprüfen zu können welche Rechte der Nutzer hat der gerade eine Request gesendet hat muss in jeder Funktion der principal / user übergeben werden, dies erfolgt über die Annotation `@AuthenticationPrincipal`. 

# API Documentation 
In den RestControllern wird außerdem die [[Swagger API Documentation|API Documentation]] für die einzelnen Routen angepasst.

# Unsere RestController
## ExerciseController
## ModuleController
## RatingController
## RoleController
## SettingsController
## SubmissionController
## TagController
## UserController








