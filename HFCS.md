__High Frequency Control/Status__ (or _HFCS_) is a packet-based protocol for transmitting and receiving information packets send every several milliseconds. It is meant to be used for transmitting _control_ or _status_ information between _FlashLib instances_.

Nodes connected via _HFCS_ are normally divided into _controllers_, which send _control_ information (e.g. Human Interface Device information) and _clients_ which receive _control_ information and send _status_ information (e.g. execution state).

_HFCS_ is based on _FlashLib_'s messaging protocol with a UDP backend. Meaning, data-loss is expected, thus each information packet cannot rely on the successful transmission of previous ones, but rather be independent with its data, sending it in its entirety. _HFCS_ may be configured for _unicast_/_multicast_ or _broadcast_ transmissions, affecting which nodes take part in the network. The functionality of the protocol may be seen as analogous to a data bus (such as a CAN bus).

_FlashLib_ comes with several built-in packet types:
- `HfcsHid` provides packets for an `HidInterface`
- `HfcsRobotState` provides information packets about a robot instance
- `HfcsRobotControl` provides control packets for a robot instance