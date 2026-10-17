# Timeline post disclosure



```mermaid
flowchart TD
    %% ==================================
    %% 🎨 STYLE DEFINITIONS (Excalidraw-like)
    %% ==================================
    classDef WELS stroke:#2D4058,fill:#DBE3EC,stroke-width:2px,color:#2D4058,text-underline-offset:1px,text-decoration-thickness:2px
    classDef WELS_question stroke:#2D4058,fill:#DBE3EC,stroke-width:2px,color:#2D4058,font-style:italic
    classDef Anne stroke:#3E6867,fill:#E6F0F0,stroke-width:2px,color:#3E6867,text-underline-offset:1px,text-decoration-thickness:2px
    classDef Anne_question stroke:#3E6867,fill:#E6F0F0,stroke-width:2px,color:#3E6867,font-style:italic
    classDef UK stroke:#614058,fill:#EFE6EC,stroke-width:2px,color:#614058,text-underline-offset:1px,text-decoration-thickness:2px

    %% ==================================
    %% 🏛️ COLUMN: Anne/UK
    %% ==================================
    subgraph Col_Anne [Anne]; 
        directionTB;
        13-Jun-25["13-Jun-25<br>Anne first emails Larry"]:::Anne;
        16-Jul-25["16-Jul-25<br>Meeting at St George's"]:::Anne;
        
        %% Vertical Flow
        13-Jun-25 --> 16-Jul-25
    end

    %% ==================================
    %% 🏛️ COLUMN: UK
    %% ==================================
    subgraph Col_UK [UK]; 
        directionTB;
        18-Aug-25["18-Aug-25<br>Caroline's first email"]:::UK;
        15-Sep-25["15-Sep-25<br>Caroline's 2nd email"]:::UK;
        
        %% Vertical Flow
        18-Aug-25 --> 15-Sep-25
    end

    %% ==========================================
    %% 🏛️ COLUMN 2: WELS
    %% ==========================================
    subgraph Col_WELS [WELS]
        directionTB;
        when_1[Any discussion following initial disclosure]:::WELS
        when_2[Meeting, legal advice?]:::WELS
        question_1(What is understood by WELS at this point? Caroline was asked for additional details, but no clarification of meaning. Why so focused on criminality? That's a weird boundary line for PASTORS!):::WELS_question
        25-Sep-25[September CICR meeting]:::WELS

        when_1 --> when_2 --> question_1 --> 25-Sep-25
    end

    %% ==========================================
    %% 🔗 INTER-COLUMN CONNECTIONS & LABELS
    %% ==========================================
    %% Connect dates to their tasks with descriptive text labels
   

    when_2 -- Prompts further questions ---> 15-Sep-25

    %% ==========================================
    %% 🔏 FORCE COLUMNS TO STAY SIDE-BY-SIDE
    %% ==========================================
    %% This invisible connection forces Column 2 to align next to Column 1 
    %% instead of stacking vertically underneath it.
    %% 16-Jul-25 ~~~ 18-Aug-25 ~~~ when_1;

    subgraph row [ROW];
        direction LR;
        when_2
        18-Aug-25
    end


    %% ==========================================
    %% 🖱️ CLICKABLE LINK DEFINITIONS
    %% ==========================================
    click 13-Jun-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/13-Jun-25"
    click 16-Jul-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/16-Jul-25"
    click when_1 href "https://github.com/musicholyword/refactored-bassoon/wiki/unknown-date-1"
    click 18-Aug-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/18-Aug-25"
    click when_2 href "https://github.com/musicholyword/refactored-bassoon/wiki/unknown-date-2"
    click 15-Sep-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/15-Sep-25"
    click 25-Sep-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/25-Sep-25"
    click 26-Oct-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/26-Oct-25"
    click 27-Oct-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/27-Oct-25"

    style Col_Anne fill:#fff,stroke:#fff,color:#fff,filter:none
    style Col_WELS fill:#fff,stroke:#fff,color:#fff,filter:none
    style Col_UK fill:#fff,stroke:#fff,color:#fff,filter:none
    
    linkStyle 5 color:#2D4058,font-style:italic
    linkStyle 4 color:#2D4058,font-style:italic,fill:none
```