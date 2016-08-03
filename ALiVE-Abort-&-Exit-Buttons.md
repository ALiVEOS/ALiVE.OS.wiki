ALiVE overrides the BIS Abort button and adds two new mission exit buttons (Player Exit and Server Save & Exit).

The Abort hook extends the exit time by a couple of seconds which is necessary in order to capture player exit events on both client and server so the ALiVE Profile system can be updated.

Disconnect EventHandlers only fire server side and BI acknowlegde themselves that they are unreliable.

Player Exit and Server Save & Exit are used with the Data module to ensure player and server data is saved to the War Room.

If there's a better way of hooking the Abort button without using EH then we'd love to know.