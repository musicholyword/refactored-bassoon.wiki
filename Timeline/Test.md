  
```mermaid  
swimlane-beta TD;
    %% ==================================
    %% 🎨 STYLE DEFINITIONS (Excalidraw-like)
    %% ==================================
    classDef WELS stroke:#2D4058,fill:#DBE3EC,stroke-width:2px,color:#2D4058,text-underline-offset:1px,text-decoration-thickness:2px
    classDef WELS_question stroke:#2D4058,fill:#DBE3EC,stroke-width:2px,color:#2D4058,font-style:italic
    classDef Anne stroke:#3E6867,fill:#E6F0F0,stroke-width:2px,color:#3E6867,text-underline-offset:1px,text-decoration-thickness:2px
    classDef Anne_question stroke:#3E6867,fill:#E6F0F0,stroke-width:2px,color:#3E6867,font-style:italic
    classDef UK stroke:#614058,fill:#EFE6EC,stroke-width:2px,color:#614058,text-underline-offset:1px,text-decoration-thickness:2px
    classDef invisible stroke:#FFFFFF,fill:#FFFFFF,color:#FFFFFF,filter:none

    subgraph col1 [Column 1]
        A1:::invisible
        B1(What occurred in response to this disclosure?):::WELS
        C1:::invisible
        D1:::invisible
        E1:::invisible
        A1 ~~~ B1 ~~~ C1 ~~~ D1 ~~~ E1
    end

    subgraph col2 [Column 2]
        A2[13-Jun-25]:::Anne
        B2[16-Jul-25]:::Anne
        C2[19-Aug-25]:::UK
        D2[15-Sep-25]:::UK
        E2(Were the UK pastors and charity adequately informed of any decisions made?):::WELS_question
        A2 --- B2 ~~~ C2 --- D2 ~~~ E2
    end

    subgraph col3 [Column 3]
        A3:::invisible
        B3:::invisible
        C3(What occurs in response to this?):::WELS
        D3[What is understood by WELS at this point?]:::WELS_question
        E3[25-Sep-25]:::WELS
        A3 ~~~ B3 ~~~ C3 ~~~ D3 ~~~ E3
    end

    C3 -- triggered questions ---> D2
    E3 -- was communication appropriate ---> E2

    B2 --- B1
    C2 --- C3

    %% ==========================================
    %% 🖱️ CLICKABLE LINK DEFINITIONS
    %% ==========================================
    click A2 href "https://github.com/musicholyword/refactored-bassoon/wiki/13-Jun-25"
    click B2 href "https://github.com/musicholyword/refactored-bassoon/wiki/16-Jul-25"
    click B1 href "https://github.com/musicholyword/refactored-bassoon/wiki/unknown-date-1"
    click C2 href "https://github.com/musicholyword/refactored-bassoon/wiki/19-Aug-25"
    click C3 href "https://github.com/musicholyword/refactored-bassoon/wiki/unknown-date-2"
    click D2 href "https://github.com/musicholyword/refactored-bassoon/wiki/15-Sep-25"
    click E3 href "https://github.com/musicholyword/refactored-bassoon/wiki/25-Sep-25"
    click 26-Oct-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/26-Oct-25"
    click 27-Oct-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/27-Oct-25"

    style col1 fill:#ffffee,stroke:#fff,color:#fff,filter:none
    style col2 fill:#ffeeff,stroke:#fff,color:#fff,filter:none
    style col3 fill:#eeffff,stroke:#fff,color:#fff,filter:none
    
    linkStyle 5 color:#2D4058,font-style:italic
    linkStyle 4 color:#2D4058,font-style:italic,fill:none
```    