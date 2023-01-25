# GUI flow
This flowchart is a roughly translates to how GUIs change, where to and from.
```mermaid
flowchart LR
subgraph Tk
conn(connection)
sess_load(session_load)

sess_load-->main_scene
main_scene<-->point_recording & anchors
end

subgraph main_scene
direction LR
ref(reference_manager)
exp(experiment_launcher)
switch(set_switcher)
end

subgraph point_recording
direction LR
point_display(point_display)
set_loc(set_loc)
point_rec((point_recording))
point_rec-->rect(rectangle_record)
point_rec-->manual(manual_record)
point_rec-->line(line_record)
end

subgraph anchors
direction LR
point_display_2(point_display)
set_loc_2(set_loc)
end

Tk-.invoked.->med_sel["medium_select (TopLevel)"]

subgraph to_nth["go_to_nth (TopLevel)"]
point_display_3(point_display)
end
Tk-.invoked.->to_nth

Tk-.invoked.->to_anchor["go_to_acnhor (TopLevel)"]




```