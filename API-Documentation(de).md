# Einbindung
Einbindung mit Gradle dependencies in [[build.gradle.kts|https://github.com/THM-ATLAS/spring-backend/blob/development/build.gradle.kts]]:
```
dependencies {
    ...
    implementation("org.springdoc:springdoc-openapi-ui:1.5.9")
    ...
}
```

Die API Dokumentation wird nun automatisch gebaut.

# Aufrufen
Pfade in [[src/main/resources/application.properties|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/resources/application.properties]] angeben
```
springdoc.swagger-ui.path=/api/docs
springdoc.api-docs.path=/api/docs/raw
```
Dann kann sie unter zB. localhost:8080/api/docs aufgerufen werden.

# Erweitern und Bearbeiten
In den [[RestConrollern|RestController]] kann die API Dokumenatation erweitert und bearbeitet werden.
## API-Responses 
Mit der Annotation @ApiResponses erweitern wir die Responses um Statuscodes und Beschreibungen. 

``` 
import io.swagger.v3.oas.annotations.media.Content
import io.swagger.v3.oas.annotations.media.Schema
import io.swagger.v3.oas.annotations.responses.ApiResponse
import io.swagger.v3.oas.annotations.responses.ApiResponses

@ApiResponses(
            value = [
                ApiResponse(responseCode = "200", description = "OK - Returns ...."),
                ApiResponse(responseCode = "404", description = "...NotFoundException", content = [Content(schema = Schema(hidden = true))]),
            ])
```
Mit `content = [Content(schema = Schema(hidden = true))` geben wir an, dass in der Dokumentation kein Schema des zurückgegeben Datentyps angegeben werden muss.

## Parameter
Mit der Annotation @Parameter bearbeiten wir die Parameter in der Dokumentation.  
Wir benutzen dies um den AuthenticationPrincipal mit @Parameter(hidden = true ) zu verstecken, welcher Automatisch bei jeder Request geschickt wird und deswegen nicht in der Dokumentation enthalten sein muss. 
```
import io.swagger.v3.oas.annotations.Parameter

fun doSomething(@Parameter(hidden = true ) @AuthenticationPrincipal user: AtlasUser) someType {

}
```
