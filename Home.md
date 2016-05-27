# Welcome to the eventbus wiki!
## Eventbus allows abstracts objects in any mobile projects and makes them completely agnostic of each other.
It follows Post - Subscription protocol similar to RabbitmQ.
The framework is written in Swift with OBJ-C elements based on the market maturity.
## Schema of event bus internal communication
![](https://i.imgsafe.org/95b1bc4.png)

## Reactive Observers inside the framework diagram

![](https://i.imgsafe.org/40e0265.png)

**Example of using event bus**
**SWIFT**
import mobilefwsdk

to subscribe to events of the bus:

`NSNotificationCenter.defaultCenter().addObserver(self, selector:#selector(MainViewController.consumeMessage(_:)), name: "internal.<message routing key>", object: nil)`


to send message to a bus:

`let msg: Message = Message(routKey: "internal.apiresponse")
            msg.params = ["api":api, "data":responseObject]
            msg.passthruAPI = passThruAPI`