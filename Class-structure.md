# Classes
```mermaid
classDiagram-v2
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
    class MicroscopeMover{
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
        +converse(Callable[[MicroscopeMover],Any|None]) bool
    }
    class MicroscopeStatus{
        <<enum>>
        CONNECTED
        DISCONNECTED
        STAGE_UNRESPONSIVE
        SOLIS_UNRESPONSIVE
    }
    MicroscopeMover<|..MicroscopeStatus

    class Logger{
        -logging.Logger _logger 
        +get_logger() logging.Logger
    }

    class CustomEvent{
        -List[Callable[[],None]] _bound_functions
        +bind(Callable[[],None] func) None
        +CustomEvent() None
    }

    class SockEventType{
        <<enum>>
        SET_DIR
        CAPTURE
    }

    class EventSocket{
        <<Singleton>>
        -__socket:socket
        -__acceptor:Thread
        -__accept_cons:bool
        -__out_sockets:list[socket]
        -__accept():None
        -__instance:EventSocket
        -__generated:bool
        +broadcast(bytes msg):None
        +send_event(SockEventType event)
    }
    EventSocket<|..SockEventType

    class SessionDataPoint{
        +coordinate:Coordinate
        +filename:str
        +pack(): dict
        +unpack(dict dictionary)$ SessionDataPoint

    }
    SessionDataPoint<|..Coordinate

    class SessionDataExperiment{
        +folder:str
        +name:str
        +timestamp:str
        +white_index:int
        +dark_index:int
        +d4w_index:int
        +img_dir:str
        +pack(): dict
        +unpack(dict dictionary)$ SessionDataExperiment
    }
    class SessionDataReference{
        +file:str
        +type:str
        +timestamp:str
        +pack(): dict
        +unpack(dict dictionary)$ SessionDataReference
    }

    class SessionData{
        <<Singleton>>
        +dir:str
        +points_set:bool
        +anchors_set:bool
        +local_anchors_set:bool
        +points:list[SessionDataPoints]
        +experiments:list[SessionDataExperiment]
        +references:list[SessionDataReference]
        +anchors:list[Coordinate]
        +local_points:list[SessionDataPoint]
        +local_anchors:list[Coordinate]
        +last_anchors:list[Coordinate]
        +onstatuschange:CustomEvent
        +onpointchange:CustomEvent
        unpack(dict dictionary): bool
        pack(): dict

    }
    SessionData<|..CustomEvent
    SessionData<|..Coordinate
    SessionData<|..SessionDataPoint
    SessionData<|..SessionDataExperiment
    SessionData<|..SessionDataReference
```
These are the main classes that are used throughout the project
## Logger
- Configures a Logger from the Python `logging` module
- Used almost everywhere 
- Writes to a timestamped file
- Message changes depending on which module creates the instance
## Coordinate
- Used for coordinate storage and manipulation
- Contains methods for vector math
## EventSocket
- Used for communication through the local network
- Acts as a server on port `56123`
- Broadcasts messages to all connections, removes unresponsive connections
- Does not receive data
## SessionData
- Holds all data relating to the currently ongoing session
- Synchronizes with a `session.json` file