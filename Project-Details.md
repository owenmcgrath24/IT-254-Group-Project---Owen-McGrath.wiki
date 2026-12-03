# Fall 2026 IT 254 Group Project - Group 3 (The Dawgs)
## **Overview**
For our IT 254 Group Project we are using a sensor that we bought to make a working heartbeat sensor/radar that can detect people through walls and most objects and show the position and distance of any person in range. The sensor can detect up to 3 people at once. The results from the sensor are graphically displayed on a radar-like screen that is displayed in a pop-up window on the same monitor being used by the Raspberry Pi.

## **AI Integration**
For our AI integration we worked with Gemini to make a script which converted the unreadable hexadecimal values into values readable by humans. In order to make the data readable we had the script output via text the person's outward distance (from the sensor) and how far to the left or right of the sensor. While this was useful and is still included we eventually switched to the graphical display which didn't need the conversion. We also integrated AI by training an AI model to differentiate between three different states: an empty room, when a human is walking, and when a human is standing still.

We also decided to switch to using a Closed-Form Continuous Time (CfC) network instead of LiquidAI LFM models during our second meeting because we found it to be a more efficient use of resources and it made more sense for our specific project. We installed the CfC network through Torch.

## **Applications**
Some practical applications for our project are firefighting, police rescues (like with hostages), and for security (like detecting if a criminal breaks into a home or building). Because the radar can locate people through walls and behind objects it can be useful for identifying where people are and if there is anyone which is applicable to these real life scenarios.

## **My Contributions**
My contributions to the project include writing part of our progress documentation and assisting with setting up the AI script on the Raspberry Pi. I also helped with training the AI to do the differentiating between when a human is walking or standing still and setting up the display during our third meeting.

## **Hardware Used**
For this project we determined that the hardware that we need is a display to show if there is a human nearby or not, a 24Ghz mmWave human presence detector (sensor), a Raspberry Pi 5, and cables from our Arduino kit.

For the display we are planning on using a standard monitor as this is the most cost effective option. We ended up using the same monitor that was connected to the Raspberry Pi and displaying the graphical interface in a pop-up window.

For the sensor we are using the JMT HLK-LD2450 24GHz Trajectory Sensor which we bought from Amazon. This sensor has a range of 8 meters (about 26 feet), and for the detection angle it has an azimuth of +/- 60 degrees and a tilt of +/- 35 degrees. This range and detection zone was plentiful for our purposes. The Amazon link for the sensor is below:
[Link](https://www.amazon.com/dp/B0CGNMCTRC?lv=shuf&crid=9ADOJ38J4V9M&keywords=24%2Bghz%2Bmmwave%2Bpresence%2Bsensor&sprefix=24%2Bghz%2Caps%2C124&th=1&dib_tag=se&dib=eyJ2IjoiMSJ9.WHTfjclpe1YJVPHiE7t87HldwYrcNCaLtbl-6ToFctkhVAB1RuAnwuTZVsvUi8nUWWTbSWc_x0jsWAyGQ1r8LOTXOYlRs6kSA4GRgPII6VjZtUvt-DqPEm17jdklRiTAcXowa7wznQXIuSTgq4VOJeuikcDDsZAY772rJWMiZRSdXl3m-OulVd5DxGh0KeiO2GDQwwNERzxJuO8HgfaeAmNRcTaFQrRFzmgq25Drn18.H8XqLWKXP7U4hI8mJ_o33GPT1__0TEH48cyLCtG5GLU&qid=1792093985&sr=8-5&channelId=500&ref_=sr_1_5&plpRedirect=mhFallback)

To hold up the HLK-LD2450 sensor we modeled and printed a holder for the sensor. Its dimensions are 45.0 mm (height) x 20.0 mm (width) and the slot for the sensor is 2.0 mm thick. The stl file for this holder is included in the repository: [Link](https://github.com/owenmcgrath24/IT-254-Group-Project---Owen-McGrath/blob/main/The%20Dawgs%20stand.stl)

## **Raspberry Pi and Sensor Connections**
The connections between the sensor module and the Raspberry Pi in table form is included as a photo in this repository. Here is the link: [Link](https://github.com/owenmcgrath24/IT-254-Group-Project---Owen-McGrath/blob/main/Radar%20to%20Pi%20Connections.png)

## **Sensor Diagram**
A diagram of the sensor module which we got from the Amazon link is also included in this repository. It shows the dimensions of the sensor module, the interface type, and the ports included on the sensor. Here is the direct link to it. [Link](https://github.com/owenmcgrath24/IT-254-Group-Project---Owen-McGrath/blob/main/Sensor%20Diagram.png)

## **Note about Python files**
Also included in this repository is all the python files that we made and used during the time we worked on this project. As there are a lot I will not link them here. Refer to the Code tab to see all these files.

## **Running the script**
In order to run the main script used for our project, "finished_product.py", you need to type this into the Raspberry Pi command prompt:

`cd Desktop/`  
`python3 finished_product.py`