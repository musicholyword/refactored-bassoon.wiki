  
```mermaid  
flowchart TD;

    subgraph col1 [Column 1]
        direction TB;
        13-Jun-25[Anne emails Larry]
        16-Jul-25[Meeting in London]
        when_1[Events post disclosure]
    end

    subgraph col2 [Column 2]
        direction TB;
        18-Aug-25[Caroline's first email]
        when_2[Events following email]
        15-Sep-25[Caroline's second email]
        25-Sep-25[September CICR]
    end

    subgraph row1 [Row 1]
        direction LR;
        when_1
        18-Aug-25
    end



    click 13-Jun-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/13-Jun-25"
    click 16-Jul-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/16-Jul-25"
    click when_1 href "https://github.com/musicholyword/refactored-bassoon/wiki/unknown-date-1"
    click 18-Aug-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/18-Aug-25"
    click when_2 href "https://github.com/musicholyword/refactored-bassoon/wiki/unknown-date-2"
    click 15-Sep-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/15-Sep-25"
    click 25-Sep-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/25-Sep-25"
    click 26-Oct-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/26-Oct-25"
    click 27-Oct-25 href "https://github.com/musicholyword/refactored-bassoon/wiki/27-Oct-25"

```    