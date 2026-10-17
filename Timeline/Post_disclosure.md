# Timeline post disclosure

```mermaid
flowchart LR
    A[13-Jun-25] --> B[16-Jul-25]
    
    click A href "https://github.com/musicholyword/refactored-bassoon/wiki/13-Jun-25"
    click B href "https://github.com/musicholyword/refactored-bassoon/wiki/16-Jul-25"

```


```mermaid
flowchart TD
    %% ==================================
    %% 🎨 STYLE DEFINITIONS (Excalidraw-like)
    %% ==================================
    classDef clickableDate fill:#22c55e,stroke:#15803d,stroke-width:2px,color:#fff;
    classDef regularBox fill:#f3f4f6,stroke:#9ca3af,stroke-width:2px,color:#000;
    classDef noteBox fill:#fef08a,stroke:#ca8a04,stroke-width:1px,color:#000,stroke-dasharray: 5 5;

    classDef WELS stroke:#2D4058,fill:#DBE3EC,stroke-width:2px,color:#2D4058
    classDef Anne stroke:#3E6867,fill:#E6F0F0,stroke-width:2px,color:#3E6867
    classDef UK stroke:#614058,fill:#EFE6EC,stroke-width:2px,color:#614058

    %% ==================================
    %% 🏛️ COLUMN: Anne/UK
    %% ==================================
    subgraph Col_Anne [Anne]
        13-Jun-25["13-Jun-25<br>Anne first emails Larry"]:::Anne
        16-Jul-25["16-Jul-25<br>Meeting at St George's"]:::Anne
        18-Aug-25["18-Aug-25<br>Caroline's first email"]:::UK
        15-Sep-25["15-Sep-25<br>Caroline's 2nd email"]:::UK
        
        %% Vertical Flow
        13-Jun-25 --> 16-Jul-25 --> 18-Aug-25 --> 15-Sep-25
    end

    %% ==========================================
    %% 🏛️ COLUMN 2: WELS
    %% ==========================================
    subgraph Col_WELS [WELS]
        when_1[Any discussion following initial disclosure]:::WELS
        when_2[Meeting, legal advice?]:::WELS
        25-Sep-25[September CICR meeting]:::WELS

        when_1 --> when_2 --> 25-Sep-25
    end

    %% ==========================================
    %% 🔗 INTER-COLUMN CONNECTIONS & LABELS
    %% ==========================================
    %% Connect dates to their tasks with descriptive text labels
    16-Jul-25 --- when_1
    18-Aug-25 --- when_2
    when_2 -- Prompts further questions ---> 15-Sep-25

    %% ==========================================
    %% 🔏 FORCE COLUMNS TO STAY SIDE-BY-SIDE
    %% ==========================================
    %% This invisible connection forces Column 2 to align next to Column 1 
    %% instead of stacking vertically underneath it.
    18-Aug-25 ~~~ when_2

    %% ==========================================
    %% 🖱️ CLICKABLE LINK DEFINITIONS
    %% ==========================================
    click 13-Jun-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/13-Jun-25"
    click 16-Jul-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/16-Jul-25"
    click when_1 href "https://github.com/musicholyword/refactored-bassoon/wiki/unknown-date-1"
    click 18-Aug-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/18-Aug-25"
    click when_2 href "https://github.com/musicholyword/refactored-bassoon/wiki/unknown-date-2"
    click 15-Sep-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/15-Sep-25"
    click 26-Oct-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/26-Oct-25"
    click 27-Oct-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/27-Oct-25"

    style Col_Anne fill:#fff,stroke:#ccc

    style Col_WELS fill:#fff,stroke:#ccc
```