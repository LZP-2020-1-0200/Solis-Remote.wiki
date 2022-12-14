# GUI flowchart

This is the flowchart of how the user navigates the GUI and how it is structured.

- Dashed lines indicate that the user can transition from one scene to another
- Solid lines indicate hierarchical relationships

```mermaid
    graph TD
    subgraph M[main screen]
        M.MAIN[mainScene.py]
        M.MAIN-->M.SS[setSwitcher.py]
        M.MAIN-->M.SM[sessionManager.py]
        M.MAIN-->M.RM[referenceManager.py]
    end
    subgraph LCS[Load/Create a session]
        LCS.SL[sessionLoader.py]
    end
    subgraph PREC[Point recording]
        PREC.MAIN[pointRecord.py]
        PREC.DISPLAY[pointDisplay.py]
        PREC.SLOC[setLoc.py]
        PREC.SWITCH{Recording method switcher}
        PREC.LINE[lineRecord.py]
        PREC.MANUAL[manualRecord.py]
        PREC.RECT[rectangleRecord.py]
        PREC.MAIN-->PREC.DISPLAY & PREC.SLOC & PREC.SWITCH
        PREC.SWITCH-->PREC.LINE & PREC.MANUAL & PREC.RECT
    end
    subgraph ANCHORS[Anchor setting]
        ANCHORS.AN[anchors.py]
    end

    GUI[GUI]
    CONN[connection.py]
    GUI-->MAINSWITCH{Main scene switcher} & CONN
    MAINSWITCH-->LCS.SL & PREC.MAIN & M.MAIN & ANCHORS.AN
    M.SS<-.->ANCHORS.AN & PREC.MAIN
    LCS.SL-.->M.MAIN
```