```mermaid
flowchart

SOLIS[SolisXYGUI.py]


subgraph ss[setSwitcher.py]
ss_toset>onmovetoset]
ss_toanchor>onmovetoanchor]
end

SOLIS-- "changes scene to point recording" -->ss_toset
SOLIS-- "changes scene to anchor recording" -->ss_toanchor


subgraph sl[sessionLoader.py]
sl_oncreate>oncreate]
sl_onload>onload]
sl_ontomenu>ontomenu]
end
SOLIS-- "changes scene to the main menu" -->sl_ontomenu

```