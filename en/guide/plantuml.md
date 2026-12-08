# PlantUML source blocks

Suntory displays `plantuml` fences as syntax-highlighted source in Expressive Code. Rendering is disabled by default and the blocks do not send requests to a rendering service.

In `src/config/plantumlConfig.ts`, the shipped defaults are `enable: false`, `server: ""`, `lightTheme: ""`, and `darkTheme: "cyborg"`. An external endpoint is rejected with `PLANTUML_EXTERNAL_SERVICE_FORBIDDEN`; the error omits the configured address. Enabling rendering raises `PLANTUML_LOCAL_RENDERER_UNAVAILABLE` because this version has no local renderer.

## Example

````md
```plantuml
@startuml
Alice -> Bob: Hello
Bob --> Alice: Hi
@enduml
```
````
