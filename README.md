What happens with Hall sensor → wireless alert (LED + buzzer) project,
• Magnet close (state = 1):
o LED turns solid ON.
o Buzzer is turned ON for 100 ms, then OFF for 200 ms, and this repeats while the magnet is near.
o So you hear a steady tick-tack rhythm.
• Magnet far (state = 0):
o LED is OFF.
o Buzzer is OFF.
o Only a short idle delay runs (no sound).
________________________________________
🔹 Why it works
• The delay(100) + delay(200) create a repeating 300 ms cycle.
• Every cycle gives a short pulse of sound followed by silence → this is what makes the “tick-tack” effect.
• Because the loop runs continuously while the magnet is near, the buzzer never goes solid ON, it only pulses.
________________________________________
🔹 Key point
This version is simple and effective for creating a tick-tack style sound without being loud.
The only thing you adjust is the ON time (first delay) and OFF time (second delay) to change the tick rhythm.
________________________________________
So the original “tick-tack” sketch is basically:
• Magnet near → LED solid ON + buzzer pulsing.
• Magnet away → both OFF.
What it is
• Normally, ESP-NOW sends data to a specific MAC address (peer-to-peer).
• But you can also send to a broadcast address → FF:FF:FF:FF:FF:FF.
• That means all ESP-NOW devices in range can receive the message, without needing to add each one as a peer.
How it works
1. You define the broadcast MAC:
2. uint8_t broadcastAddress[] = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF};
3. Add it as a peer with esp_now_add_peer().
4. Send messages using esp_now_send(broadcastAddress, ...).
5. Any ESP in range that is running ESP-NOW in receive mode will get the packet.
________________________________________
🔹 Why useful
• You don’t need to know or configure each receiver’s MAC.
• Works for 1-to-many communication (one transmitter → multiple receivers).
• Good for projects like multiple alarms, sensors, or displays reacting at the same time.
________________________________________
 So in short:
MAC broadcast with ESP-NOW lets you send one message to all devices in range, instead of just one specific peer.
