```mermaid
classDiagram
    class SceneSwitcher{
        -Misc _parent
        -list[Frame] _scenes
        +addScene(Frame) int
        +getFrame(int) Frame
        +switchTo(int) None
    }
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
    mover<..MicroscopeStatus : Used by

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
```mermaid
classDiagram
    class Tkinter_Frame

    class referenceManager_GUI{
        -_takeReference(int referenceType) None
    }
    Tkinter_Frame--|>referenceManager_GUI
    class setSwitcher_GUI{
        -_updateButtons() None
        -_setPoints() None
        -_setAnchors() None
    }
    Tkinter_Frame--|>setSwitcher_GUI
    class sessionManager_GUI{
        -_statusUpdate() None
        -StringVar _point_status
        -StringVar _marker_status
        -StringVar _local_marker_status
    }
    Tkinter_Frame--|>sessionManager_GUI
    class mainScene_GUI{
        -referenceManager_GUI _ref_frame
        -setSwitcher_GUI _point_frame
        -sessionManager_GUI _bottom_frame
    }
    Tkinter_Frame--|>mainScene_GUI
    class anchors_GUI{
        -_confirm() None
        -_setAnchor() None
    }
    Tkinter_Frame--|>anchors_GUI
    class connection_GUI{
        -_connect() None
        -_disconnect() None
    }
    Tkinter_Frame--|>connection_GUI
    class sessionLoader_GUI{
        -_selectSession() None
        -_createSession() None
    }
    Tkinter_Frame--|>sessionLoader_GUI
    class pointDisplay_GUI{
        +displayPoints() None
    }
    Tkinter_Frame--|>pointDisplay_GUI
    class pointRecord_GUI{
        -_methodChange() None
    }
    Tkinter_Frame--|>pointRecord_GUI
    
```