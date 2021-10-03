OLD VERSION - REVISE AND REWORK

# Overview
The undertaken research into the domain of household energy consumption identified one main problem, being the existing attitudes and habits of consumers. Addressing the opportunity this problem presents will be the main focus of this project, as this problem provides the opportunity to design a technology that is able to force consumers out of these attitudes and habits of unconscious energy consumption and into a more actively thinking and conscious habit of conserving energy. The proposed technology will be mobile application and utilise the energy consumption information typically sent to electricity providers, as well as the consumption averages for typical appliances in the household to relay more detailed information about how energy is being consumed in the household, as well as other features that aim to encourage household members to take responsibility and accountability for their individual energy consumption. The proposed technology design aims to assist in understanding how providing users with their energy usage data in an understandable and interactive manner may help to change the attitudes and habits of consumers.

## Problem Statement
From within the typical household, consumers lack awareness and receive little to no feedback on how they are consuming energy, so motivating consumers to conserve energy especially for the long term, would require some level of behavioural, and attitude change in order for consumers to become more consciously aware of their energy consumption, and to take active steps to minimise consumption (i.e. developing more conservative habits). 

While there are several energy saving technologies readily available such as lighting control systems and smart thermostats, there is a lack of readily available technologies that address or attempt to change the deeply embedded, unconscious behaviours and attitudes of consumers. Most readily available technologies do not focus on bringing awareness to energy consumption, rather, they exist simply to reduce energy cost as they are convenient to consumers but do not promote conscious energy conservation (i.e. LED over generic light bulbs).


# Requirements
### System Concept Statement
The proposed technology will aim to reduce energy consumption and increase levels of energy conservation in the household. 


- Use location services on your phone to determine if you are at home, and which members of the household are home.
- Using one account, household members can add themselves to the account to see how their consumption compares to other members of the household, and record their efforts to minimise consumption. 
- High fidelity prototype will likely use phone usage as a simulation for household electricity usage.

### Interaction Paradigms
- Graphical display
- Mobile devices (i.e. phones, laptops, iPad).
- Users can access the information anywhere, making it convenient, easy, and efficient in being able to monitor household energy usage. For example, parents being able to check the current energy consumption of the household in case their kids have too many appliances turned on while they are not home. Additionally, turning the TV on and checking the difference in energy usage from where you are sitting on your phone).

### Interaction Modes
The mobile application will utilise several touch controls for user interaction, including:
- Tapping:
Will be used to engage with prompts and options presented on screen (e.g. interacting with the tabs bar such as clicking on the settings tab). 
- Scrolling:
Will be used where information expands beyond the screen (e.g. the breakdown screen where there is usually a lot of information provided on one screen).
- Pinching:
Will be used to zoom in on certain information (e.g. zooming in on energy consumption graphs)

### Interaction Metaphors
- Using a mechanical gear icon for the setting tab
- Using a statistical graph icon for the historical data tab
- Using a lightning strike icon for the daily usage tab
- Using a pie graph icon for the breakdown tab
- Using an avatar icon for the profile button
- Using red, yellow, and green as the main colours on daily usage charts (i.e. red when there is a usage spike).
- Using + and - when adding or removing household members to/from the account


## System Requirements
### Main Feature - Daily Usage
**Feature Description:** Graph which displays the current energy usage (in kilowatts) of the household as a whole, as well as the energy usage for a 24 hour period. Kilowatt data will also be converted to a dollar value and display the daily cost of energy used in that 24 hour period.

**Rationale:** There is a need to provide energy usage data in a way that is clearly understandable and easy to interpret for users, a graph which displays real time energy usage including spikes and periods of low usage will be highly useful in conveying this type of information.

### Main Feature - Recommendations
**Feature Description:**
**Rationale:**

**Supporting Justifications:** From the undertaken research and particularly conducted interviews, multiple participants explained that they did not have access to energy usage data that was meaningful or significant to them, and they did not understand their electricity bill when it provided details of kilowatt usage, nor does their electricity company provide visual data such as graphs to display this data in a way that is understandable.

### Main Feature - Breakdown Usage
**Feature Description:** Graph/Pie chart that provides a breakdown of usage by appliance. This will include the percentage use of each appliance out of 100% of total energy use. The graph will provide breakdowns over 24 hours, 1 week, and 3 months. 

**Rationale:** The purpose of the breakdown feature is to provide users with a clear understanding of which appliances use the most energy, or which appliances are used the most, and hence use a large portion of energy. Additionally, the chart will provide useful insights into where energy is being most wasted (i.e. if lights account for 10% of the total energy consumption, it likely means that unused lights are not being turned off around the household. 

**Supporting Justifications:** From the undertaken interviews it was seen that when participants were asked: "What features or what types of data would you like to see when viewing your household energy consumption?" Multiple participants responded saying that they would like to see a breakdown of individual appliance energy use, so that they are more aware of how certain appliances impact their energy consumption and therefore the price of their electricity bill.

### Main Feature - Historical Data
**Feature Description:** Graphical data over a longer period of time which displays the energy usage over the course of the week, month, of year depending on what users would like to look at. Users will be able to compare their usage throughout these periods, identifying days where energy consumption may have spiked, or periods where energy usage was minimal. 

**Rationale:** There is a need to be able to provide comparative data to users where they are able to track their progress or see the differences in their energy usage, by providing historical data in the form of graphs, statistics, or other forms of comparative data, users are easily able to see how their energy usage has been tracking over an extended period of time, not just a 24 hour period. 

**Supporting Justifications:** From both undertaken research and conducted interviews it has been identified that the ability to compare energy usage over a set period has a positive influence on consumer habits. Additionally, the historical data feature was a heavily requested feature in the conducted interviews.

### Main Feature - Household Member Profiles - Work in Progress
**Feature Description:** Providing a personalised profile section for each member of the household, this will provide information such as: If the household member is home or not, personal energy use trends based on inputs such as: "What are your most used appliances", and "Are you currently using the TV?"

**Rationale:** By adding household members to a single account within the application, they are able to check the same household energy usage, identify who is home, and where the most amount of energy is coming from. Additionally, personal accounts will allow the application to send notifications to specific household members, prompting them to enter their main appliances, as well as asking if certain appliances are in active use based off energy spikes and the location of the energy consumption within the household (i.e. detecting when the TV is currently on and prompting users if they are using it or not).

**Supporting Justifications:**

## Design Guidelines
### Layout 
The layout needs to be minimalistic and contemporary design style, clean lines, sophisticated appearance. Utilising negative space to draw the eye toward important focal points.

### Iconography 
Using simplistic but familiar iconography for buttons, so users can easily be made aware of what the buttons do (Metaphors to relevant real-life objects or other highly familiar icons i.e. mechanical gear for settings).

### Navigation 
Navigation should be simple and straight-forward to allow users ease of use, this will speed up familiarity with the app and will encourage users to check the app on a regular basis due to its ease of use and quick energy consumption checking ability through coordinated navigation efforts. An overly complex app will detract users from wanting to utilise the app.
Icons at the bottom of the screen so users can easily switch tabs (different sections/pages of the app).

### Colour 
Colours need to be consistent across all screens, as well as aesthetically pleasing, no clashing of background and foreground colours.
Use of negative space/blank space particularly surrounding features such as graphs and other visual elements.
