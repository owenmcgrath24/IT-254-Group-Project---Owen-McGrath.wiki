Fall 2026 IT 254 Group Project - Group 3 (The Dawgs)

For our IT 254 Group Project we are using a sensor that we bought to make a working heartbeat sensor/radar that can detect people through walls and most objects and show the direction of the person in range. The results from the sensor will be visually displayed on a radar-like screen on the monitor being used by the Raspberry Pi. For our AI integration we worked with Gemini to make a script which converted the unreadable hexadecimal values into values readable by humans. In order to make the data readable we had the script output via text the person's outward distance (from the sensor) and how far to the left or right of the sensor. While this was useful and is still included we eventually switched to the graphical display which didn't need the conversion. We also integrated AI by training an AI model to differentiate between three different states: an empty room, when a human is walking, and when a human is standing still.

Some practical applications for our project are firefighting, police rescues (like with hostages), and for security (like detecting if a criminal breaks into a home or building). Because the radar can locate people through walls and behind objects it can be useful for identifying where people are and if there is anyone which is applicable to these real life scenarios.

For this project we determined that the hardware that we need is a display to show if there is a human nearby or not, a 24Ghz mmWave human presence detector (sensor), a Raspberry Pi 5, and cables from our Arduino kit.

For the display we are planning on using a standard monitor as this is the most cost effective option.

For the sensor we are using the JMT HLK-LD2450 24GHz Trajectory Sensor which we bought from Amazon. The link is below:
[Link](https://www.amazon.com/dp/B0CGNMCTRC?lv=shuf&crid=9ADOJ38J4V9M&keywords=24%2Bghz%2Bmmwave%2Bpresence%2Bsensor&sprefix=24%2Bghz%2Caps%2C124&th=1&dib_tag=se&dib=eyJ2IjoiMSJ9.WHTfjclpe1YJVPHiE7t87HldwYrcNCaLtbl-6ToFctkhVAB1RuAnwuTZVsvUi8nUWWTbSWc_x0jsWAyGQ1r8LOTXOYlRs6kSA4GRgPII6VjZtUvt-DqPEm17jdklRiTAcXowa7wznQXIuSTgq4VOJeuikcDDsZAY772rJWMiZRSdXl3m-OulVd5DxGh0KeiO2GDQwwNERzxJuO8HgfaeAmNRcTaFQrRFzmgq25Drn18.H8XqLWKXP7U4hI8mJ_o33GPT1__0TEH48cyLCtG5GLU&qid=1792093985&sr=8-5&channelId=500&ref_=sr_1_5&plpRedirect=mhFallback)

To hold up the HLK-LD2450 sensor we modeled and printed a holder for the sensor. The stl file for this holder is included in the repository: [Link](https://github.com/owenmcgrath24/IT-254-Group-Project---Owen-McGrath/blob/main/The%20Dawgs%20stand.stl)

The connections between the sensor module and the Raspberry Pi in table form is included as a photo in this repository: [Link](https://github.com/owenmcgrath24/IT-254-Group-Project---Owen-McGrath/blob/main/Radar%20to%20Pi%20Connections.png)

A diagram of the sensor module is also included: [Link](https://github.com/owenmcgrath24/IT-254-Group-Project---Owen-McGrath/blob/main/Sensor%20Diagram.png)

My contributions to the project include writing part of our progress documentation and assisting with setting up the AI script on the Raspberry Pi. I also helped with training the AI to do the differentiating between when a human is walking or stading still and setting up the display.