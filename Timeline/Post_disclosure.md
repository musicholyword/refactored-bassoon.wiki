# Timeline post disclosure



```mermaid
flowchart TD
    %% ==================================
    %% 🎨 STYLE DEFINITIONS (Excalidraw-like)
    %% ==================================
    classDef WELS stroke:#2D4058,fill:#DBE3EC,stroke-width:2px,color:#2D4058,text-decoration:none
    classDef WELS_question stroke:#2D4058,fill:#DBE3EC,stroke-width:2px,color:#2D4058,font-style:italic
    classDef Anne stroke:#3E6867,fill:#E6F0F0,stroke-width:2px,color:#3E6867,text-decoration:none
    classDef Anne_question stroke:#3E6867,fill:#E6F0F0,stroke-width:2px,color:#3E6867,font-style:italic
    classDef UK stroke:#614058,fill:#EFE6EC,stroke-width:2px,color:#614058,text-decoration:none

    %% ==================================
    %% 🏛️ COLUMN: Anne/UK
    %% ==================================
    subgraph Col_Anne [Anne] 
    
        13-Jun-25[<span style='text-decoration:none;'>13-Jun-25<br>Anne first emails Larry</span>]:::Anne
        16-Jul-25[<span style='text-decoration:none;'>16-Jul-25<br>Meeting at St George's</span>]:::Anne
        
        %% Vertical Flow
        13-Jun-25 --> 16-Jul-25
    end

    %% ==================================
    %% 🏛️ COLUMN: UK
    %% ==================================
    subgraph Col_UK [UK] 
    

        18-Aug-25[<span style='text-decoration:none;'>18-Aug-25<br>Caroline's first email</span>]:::UK
        15-Sep-25[<span style='text-decoration:none;'>15-Sep-25<br>Caroline's 2nd email</span>]:::UK
        
        %% Vertical Flow
        18-Aug-25 --> 15-Sep-25
    end

    %% ==========================================
    %% 🏛️ COLUMN 2: WELS
    %% ==========================================
    subgraph Col_WELS [WELS]
        when_1[<u style='text-decoration:none;'>Any discussion following initial disclosure</u>]:::WELS
        when_2[<u style='text-decoration:none;'>Meeting, legal advice?</u>]:::WELS
        question_1(What is understood by WELS at this point? Caroline was asked for additional details, but no clarification of meaning. Why so focused on criminality? That's a weird boundary line for PASTORS!):::WELS_question
        25-Sep-25[<u style='text-decoration:none;'>September CICR meeting</u>]:::WELS

        when_1 --> when_2 ---> question_1 --> 25-Sep-25
    end

    %% ==========================================
    %% 🔗 INTER-COLUMN CONNECTIONS & LABELS
    %% ==========================================
    %% Connect dates to their tasks with descriptive text labels
    16-Jul-25 --- when_1
    18-Aug-25 --- when_2
    when_2 -- <span style='fill:none;'Prompts further questions</span> ---> 15-Sep-25

    %% ==========================================
    %% 🔏 FORCE COLUMNS TO STAY SIDE-BY-SIDE
    %% ==========================================
    %% This invisible connection forces Column 2 to align next to Column 1 
    %% instead of stacking vertically underneath it.
    18-Aug-25 ~~~ when_1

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

    style Col_Anne fill:#fff,stroke:#fff,color:#eee
    style Col_WELS fill:#fff,stroke:#eee
    style Col_UK fill:#fff,stroke:#eee
```