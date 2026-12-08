# PlantUML 源码块

Suntory 使用 Expressive Code 高亮展示 `plantuml` 围栏中的源码。默认关闭渲染，不向渲染服务发送请求。

`src/config/plantumlConfig.ts` 的默认值为 `enable: false`、`server: ""`、`lightTheme: ""` 和 `darkTheme: "cyborg"`。配置外部服务会触发 `PLANTUML_EXTERNAL_SERVICE_FORBIDDEN`，诊断不含服务地址。此版本没有本地渲染器，开启渲染会触发 `PLANTUML_LOCAL_RENDERER_UNAVAILABLE`。

## 示例

````md
```plantuml
@startuml
Alice -> Bob: Hello
Bob --> Alice: Hi
@enduml
```
````
