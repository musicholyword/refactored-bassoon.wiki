  
```mermaid  
flowchart TD;

    subgraph col1 [Column 1]
        direction TB;
        A1
        B1
        C1
        D1
        A1 --- B1 --- C1 --- D1
    end

    subgraph col2 [Column 2]
        direction TB;
        A2
        B2
        C2
        D2
        A2 --- B2 --- C2 --- D2
    end

    subgraph col3 [Column 3]
        direction TB;
        A3
        B3
        C3
        D3
        A3 --- B3 --- C3 --- D3
    end

    C1 ~~~ A2
    D1 ~~~ B2 ~~~ A3
    C2 ~~~ B3
    D2 ~~~ C3
    





```    