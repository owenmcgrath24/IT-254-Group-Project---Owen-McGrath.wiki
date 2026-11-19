Before First Meeting:
* Discussed ideas for project
* Decided on Heartbeat Sensor/Motion Detector
* Jack ordered the HLK-LD2450 sensor
* Uriah researched the cable connections for the Raspberry PI and sensor

First Meeting:
* We tested the connectivity to the radar/sensor
* Used Gemini to help us create a script to verify the connection between the sensor and the PI
* Worked with Gemini to make the script data human readable since it just outputted values in hexadecimal
* We went through 4 different variations of the script before we arrived at one that showed the information in a concise and easy readable format
* Concluded the first meeting

Second Meeting:
* Connected the sensor to the Raspberry Pi 5
* Installed Ollama
* Uninstalled Ollama
* Installed Homebrew to install llama
* Installed llama
* Decided to use Closed-Form Continuous Time (CfC) network instead of LiquidAI LFM models because it is a more efficient use of resources for our specific project
* Installed torch
* Tested first AI script
* Tweaked some parts of the AI script to make the location of the object more understandable and presentable for demo
* Used Gemini to create a script that allows the sensor to collect data that the AI on the PI will be trained on
* Ran one iteration of the training data script and ran into a problem where we collected no data. We eventually found out that the sensor's connections to the PI had been wrong, causing it to not collect any data from the sensor
* After fixing the wiring problem with the sensor, we ran two iterations of the training data script. For this meeting we trained it on a human walking in an empty room
* Concluded the second meeting after getting desirable results and a text display in the Raspberry PI command prompt

Third Meeting:
* Connected the sensor to the Raspberry Pi 5
* Trained model on crawling, and falling
* Set up the visual display to go with the data and make it more presentable to people
