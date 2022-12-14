# `./classes` folder
Here you can find classes that are not related to handling the GUI
```mermaid
classDiagram
    class SceneSwitcher{
        -Misc _parent
        -list[Frame] _scenes
        +addScene(Frame) int
        +getFrame(int id) Frame
        +switchTo(int id) None
    }
    link SceneSwitcher "https://github.com/LZP-2020-1-0200/Solis-Remote/wiki/SceneSwitcher" "Link to file"
    class Coordinate{
        +float|int x
        +float|int y
        +mag() float
        +mag_sq() float
        +rounded() Coordinate
        +dot(Coordinate other) Coordinate
        +asComponentOf(Coordinate other) float
        +toDict(bool rounding) dict[str,float|int]
        +toTuple(bool rounding) tuple[float|int,float|int]
        +fromDict(dict[str,float|int])$ Coordinate
    }
    class mover{
        <<singleton>>
        +connect(str com_port) bool
        -_ping_all() MicroscopeStatus
        +ping() MicroscopeStatus
        +get_coordinates() Coordinate
        +set_coordinate(Coordinate coord) None
        +reset_coordinates() None
        +set_relative_coordinates(Coordinate coord) None
        +set_speed(float speed) None
        +set_output_directory(str directory) None
        +take_capture(str filename) None
        +close_connection() None
        +send_custom_command(bytes cmd) bytes
    }
    class MicroscopeStatus{
        <<enum>>
        CONNECTED
        DISCONNECTED
        STAGE_UNRESPONSIVE
        SOLIS_UNRESPONSIVE
    }
    MicroscopeStatus ..>mover: Used by
    Coordinate..>mover: Used by
    class Logger{
        <<singleton>>
        -logging.Logger _logger 
        +get_logger() logging.Logger
    }

    class CustomEvent{
        -List[Callable[[],None]] _bound_functions
        +bind(Callable[[],None] func) None
        +CustomEvent() None
    }
```
# GUI classes (`./tkinterGUIS`)
These classes all inherit from `tkinter.Frame` and mainly interact with the regular classes or with each other through `CustomEvent`s
## `./tkinterGUIS`
```mermaid
classDiagram
    class anchors_GUI{
        -_confirm() None
        -_setAnchor() None
    }
    class connection_GUI{
        -_connect() None
        -_disconnect() None
    }
    link connection_GUI "https://github.com/LZP-2020-1-0200/Solis-Remote/wiki/connection.py" "Link to file"
    class sessionLoader_GUI{
        -_selectSession() None
        -_createSession() None
    }
    
```
## `./tkinterGUIS/mainMenu`
```mermaid
classDiagram

    class referenceManager_GUI{
        -_takeReference(int referenceType) None
    }
    class setSwitcher_GUI{
        -_updateButtons() None
        -_setPoints() None
        -_setAnchors() None
    }
    class sessionManager_GUI{
        -_statusUpdate() None
        -StringVar _point_status
        -StringVar _marker_status
        -StringVar _local_marker_status
    }
    class mainScene_GUI{

    }
    
```
## `./tkinterGUIS/PointRecording`
```mermaid
classDiagram
    class pointDisplay_GUI{
        +displayPoints() None
        -Canvas _canvas
        -Label _sizeLabel
    }
    class pointRecord_GUI{
        -_methodChange() None
        -IntVar _regMethod
        -SceneSwitcher _rec_scene_switcher
    }
    class setLoc_GUI{
        -_relMove(int x, int y) None
        -_setLocationHandler(int x, int y) None
        -_validator(str value_if_allowed) bool
        -StringVar _stepValue
    }
    
```
## `./tkinterGUIS/PointRecording/recordingMethods`
```mermaid
classDiagram
    class lineRecord_GUI{
        -_counterUpdate() None
        -StringVar _pointCounter
        -int_ptCount
    }
    class manualRecord_GUI{
        -_regPoint() None
        -_unregPoint() None
        -_submit() None
    }
    class rectangleRecord_GUI{
        -_regPoint(int ind) None
        -_rcounterUpdate() None
        -_ccounterUpdate() None
        -_recalculate() None
        -_submit() None
        -list[Coordinate|None] _points
        -StringVar _rowCounter
        -StringVar _colCounter
        -int _rCount
        -int _cCount
    }
    
```