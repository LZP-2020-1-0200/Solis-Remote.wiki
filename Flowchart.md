```mermaid
classDiagram
    class SceneSwitcher{
        -Misc _parent
        -list[Frame] _scenes
        +addScene(Frame) int
        +getFrame(int) Frame
        +switchTo(int) None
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
    class MicroscopeMover{
        <<enum>>
        CONNECTED
        DISCONNECTED
        STAGE_UNRESPONSIVE
        SOLIS_UNRESPONSIVE
    }
    mover<..MicroscopeMover : Used by

    class Logger{
        -logging.Logger _logger 
        +get_logger() logging.Logger
    }

    class CustomEvent{
        -List[Callable[[],None]] _bound_functions
        +bind(Callable[[],None] func) None
        +CustomEvent() None
    }

    

    class mainScene_GUI{
        -referenceManager_GUI _ref_frame
        -setSwitcher_GUI _point_frame
        -sessionManager_GUI _bottom_frame
    }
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
    }
    mainScene_GUI<..referenceManager_GUI : Used by
    mainScene_GUI<..setSwitcher_GUI : Used by
    mainScene_GUI<..sessionManager_GUI : Used by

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



```