  
```mermaid  
swimlane-beta TD;

classDef invisible stroke:#FFFFFF,fill:#FFFFFF,color:#FFFFFF

    subgraph col1 [Column 1]
        A1:::invisible
        B1[unknown-date-1]
        C1
        D1
        E1
        A1 ~~~ B1 ~~~ C1 ~~~ D1 ~~~ E1
    end

    subgraph col2 [Column 2]
        A2[13-Jun-25]
        B2[16-Jul-25]
        C2[18-Aug-25]
        D2[15-Sep-25]
        E2:::invisible
        A2 ~~~ B2 ~~~ C2 ~~~ D2 ~~~ E2
    end

    subgraph col3 [Column 3]
        A3:::invisible
        B3:::invisible
        C3[unknown-date-2]
        D3[What is understood by WELS at this point? Caroline was asked for additional details, but no clarification of meaning. Why so focused on criminality? That's a weird boundary line for PASTORS!]
        E3[25-Sep-25]
        A3 ~~~ B3 ~~~ C3 ~~~ D3 ~~~ E3
    end

    C3 -- triggered questions ---> D2
    E3 -- was communication appropriate ---> E2




```    