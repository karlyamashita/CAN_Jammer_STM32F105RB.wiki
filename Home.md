Welcome to the CAN_Jammer_STM32F105RB wiki!

## Description
The CAN Jammer is a CAN hacking device that acts as a gateway between the Target Node and the rest of the Nodes in a CAN bus network. Usually with other CAN sniffers, you would be tapping into the CAN bus and monitoring all CAN messages. If you don't know which CAN ID the nodes are sending, then you can't determine what CAN messages the Target Node is sending. 

What this CAN Jammer will help with:
* It displays which side the CAN messages are coming from, CAN1 or CAN2.
* It can block certain CAN ID's from passing through.
  * Or you can block all CAN ID's except for the ID's that you do want to pass through.
* You can mask which bits of certain bytes that you want to either toggle, set high or set low.
* You can override certain bytes with hardcoded bytes.
* You can send CAN messages to either CAN1 or CAN2 side, isolated from the opposite side.


<img width="800" height="476" alt="Image" src="https://github.com/user-attachments/assets/4630f861-c643-40c4-b6f8-72c802f6ca54" />