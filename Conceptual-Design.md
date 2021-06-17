# Problem Definition Version 1.3
Design an automatic petri-plate loading machine, which is user-friendly, portable and should be able to sterilize 100 plates per day. The machine should not exceed the weight of 5kg, should have dimensions of 0.68m*0.66m*0.34m and the cost of machine should be less than 5000rs. The machine should be automatic and should contain a on/off button, a buzzer to indicate after it’s work done. The machine should work on the electricity.

# List Of Functions
| Sl No. | Functions |
|--------|-----------|
|1.|Taking the petri plate|
|2.|Cleaning the petri plate|
|3.|Filling the petri plate|
|4.|Sensing the amount of media filled|
|5.|Indicating the end of the process|

# Function Tree

![Function tree block diagram](https://user-images.githubusercontent.com/83972135/122071685-92a6ba00-ce14-11eb-8e9f-b15103b8a1e0.jpeg)



# Morphological Chart

| **Sub functions** | **Means 1** | **Means 2** | **Means 3** | **Means 4** |
|---------------|---------|---------|---------|--------|
|Take the petri plate| Mechanical arm | Robotic arm |
|Move the petri plate| Conveyer belt| Robotic arm | Dc Motor | Stepper  motor |
|Hold the petri plate| Robotic arm| Mechanical arm | Griper belt | Clamping |
|Clean the petri plate| Spraying| Antimicrobial solutions | Wiping | 
|Filling of the media| Hydraulics | Piping|
|Sensing amount of media filled| IR sensors | Proximity sensors | Ultrasonic Sensor | Photoelectric sensor |


# Concept Design1:

![Concept Design1](https://user-images.githubusercontent.com/83972135/122343568-76fdf980-cf63-11eb-8ece-ca73346d7f9b.jpeg)


# Concept Design2:

![Concept Design2](https://user-images.githubusercontent.com/83972135/122343868-ccd2a180-cf63-11eb-86f8-e8918d417949.jpeg)
