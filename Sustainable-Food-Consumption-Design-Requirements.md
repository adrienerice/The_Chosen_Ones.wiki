# Overview
Through research conducted in the area of food waste in shared house/apartment, the main problem is that consumers' unconscious behavioural habits often lead to the creation of expired food. The visual presentation of the food data already available, in the form of reminders and reflections, can enable consumers to reduce unnecessary purchases and help them make subsequent food disposal decisions to reduce the rate of food waste in the home. The design aims to help users record and present reminders in the form of a food status list, and to provide one or more follow-up methods/suggestions, with the whole operating model adapted to the food consumption cycle. 

Through the use of this application, consumer behaviour may be motivated and prompted to change to achieve the final design goal - reducing food waste.

For the consideration of adaptability and universality, mobile applications will be used as the presentation method of prototyping, and the data in the applications will involve the following aspects:
1. Food code (production date and shelf life)
2. Camera-scan barcode to record data
3. Location positioning-location sharing with friends 

The information on the food list will include the date of manufacture, the expiration date, and the date when it was added to the food. Different types of food and preservation methods will affect the remainder of the app, such as freezing and cold storage of meat, and whether snacks are sealed or not. Visual data helps users understand better, so in addition to basic numbers, designing an intelligent timeline that reminds users of the food status by changing colors may have a better effect.

The food list can be created manually or by scanning a barcode. The food that has been added will provide storage recommendations based on the type of food and the remaining shelf life. Users can also add storage methods to obtain more accurate data records.

In addition, the app can help users make decisions to help deal with food that may have been over-purchased before and may expire soon. By sliding a specific item on the food list, users can choose to cook or share it with friends in need before it expired. As the latter is not only about privacy and security, but also related to food safety issues, communication and sharing are limited to trusted acquaintances and friends added by the user.

# Requirements
### Concept
The technology used in the design approach aims to increase the awareness of food saving by reminder functions and providive suggestion as well as practical solutions to change people’s negative habits and reduce food waste when in a shared house. 

### Problem Statement
Design and develop an mobile application to help people record food information include produced and expired dates by scanning as well as remind them to consume on time or share with others to reduce food waste caused by unawareness.

### Interaction Paradigms
- Data logging and display
- Mobile devices

### Interaction Modes
The mobile application will utilise several touch controls for user interaction, including:
- Tapping:
Will be used to engage with prompts and options presented on the screen (e.g. interacting with the tabs bar such as clicking on the settings tab). 
- Scrolling:
Will be used where information expands beyond the screen (e.g. the breakdown screen where there is usually a lot of information provided on one screen).

### Interaction Metaphors
- Using a mechanical gear icon for the setting tab
- Using a statistical graph icon for the historical data tab
- Using an avatar icon for the profile button
- Using red, yellow, and green as the main colours on daily usage charts (i.e. red when there is a usage spike).
- Using + and - when adding or removing household members to/from the account

## System Requirements
### Main Feature - Daily Usage
**Feature Description:** Graph which displays the current energy usage (in kilowatts) of the household as a whole, as well as the energy usage for a 24 hour period. Kilowatt data will also be converted to a dollar value and display the daily cost of energy used in that 24 hour period.

**Rationale:** There is a need to provide energy usage data in a way that is clearly understandable and easy to interpret for users, a graph which displays real time energy usage including spikes and periods of low usage will be highly useful in conveying this type of information.

**Supporting Justifications:** From the undertaken research and particularly conducted interviews, multiple participants explained that they did not have access to energy usage data that was meaningful or significant to them, and they did not understand their electricity bill when it provided details of kilowatt usage, nor does their electricity company provide visual data such as graphs to display this data in a way that is understandable. Additionally, research has seen that monetary value is an effective motivator to conserving energy.

### Main Feature - Recommendations
**Feature Description:** Ideas presented to the user which would be an alternative and more efficient to current activities being performed. Ideas would be generated from weather data, time of day, appliances in use, and appliance use trends. For example, if users typically undertake laundry in the late evening and opt to use the dryer for quick drying, the technology would identify a day and respective time where weather would allow for quick drying, and recommend for laundry to be undertaken at that particular day and time, and the utilisation of air drying as opposed to using a dryer. 

**Rationale:** On top of the need for more energy visibility for more effective energy conservation, there is a need to present users with alternative actions that can be undertaken to reduce their consumption. Simply displaying energy consumption in a more understandable way is not an effective way to reduce energy consumption. Additionally, there is a need to increase collaboration and communication among share house members, and so by presenting ideas to users which provide ways of collaborating (i.e. preparing meals together rather than using cooking appliances multiple times throughout the evening), would add to the effectiveness of energy conservation within the household.
 
**Supporting Justifications:**
(Strengers, 2011), explains that: "Disinterest occurs due to the disconnection between resource consumption data and perceived non-negotiability of everyday practices", implying that simply providing feedback without also providing learning opportunities or effective recommendations for alternatives would lead to a technology that is ultimately ineffective. Technologies should be developed so that they challenge current sociocultural expectations and trends by encouraging users to change their energy conservation habits and routines, and the goal of the recommendations/ideas feature aims to do just this. Additionally, this feature along with the location awareness of household members will assist in generating appropriate ideas (i.e. if the stove is typically in use at 6pm and all members are home, a recommendation to collaborate in preparing a meal together would be made, as opposed to only one household member being home at 6pm, then this recommendation would be useless).

### Main Feature - Breakdown Usage
**Feature Description:** Pie chart that provides a breakdown of usage by appliance. The pie chart will include the percentage use of each appliance out of 100% of total energy use.

**Rationale:** The purpose of the breakdown feature is to provide users with a clear understanding of which appliances use the most energy, or which appliances are used the most, and hence use a large portion of energy. Additionally, the chart will provide useful insights into where energy is being most wasted (i.e. if lights account for 10% of the total energy consumption, it likely means that unused lights are not being turned off around the household. 

**Supporting Justifications:** From the undertaken interviews it was seen that when participants were asked: "What features or what types of data would you like to see when viewing your household energy consumption?" Multiple participants responded saying that they would like to see a breakdown of individual appliance energy use, so that they are more aware of how certain appliances impact their energy consumption and therefore the price of their electricity bill.

### Main Feature - Historical Data
**Feature Description:** Graphical data over a longer period of time which displays the energy usage over the course of the week, month, or year. Users will be able to compare their usage throughout these periods, identifying days where energy consumption may have spiked, or periods where energy usage was minimal. Additionally, users can monitor their progress and check for more long-term trends with their energy data (i.e. using more energy during the summer).

**Rationale:** There is a need to be able to provide comparative data to users where they are able to track their progress or see the differences in their energy usage, by providing historical data in the form of graphs, statistics, or other forms of comparative data, users are easily able to see how their energy usage has been tracking over an extended period of time, not just a 24 hour period. The bar graph will provide breakdowns for certain periods: weekly, monthly, and yearly.

**Supporting Justifications:** From both undertaken research and conducted interviews it has been identified that the ability to compare energy usage over a set period has a positive influence on consumer habits. Additionally, the historical data feature was a heavily requested feature in the conducted interviews.

### Main Feature - Locations for contacting with friends
**Feature Description:** Providing a feature that displays which household members are currently home and using energy, and which ones are not. This will influence ideas generated by the proposed technology.

**Rationale:** By adding household members to a single account within the application, they are able to check the same household energy usage, identify who is home, and where the most amount of energy is coming from. Additionally, as this feature influences generated, it encourage collaboration between members (i.e. if all household members are home in the evening, a suggestion to collaborate in making dinner will be generated). 

**Supporting Justifications:**
From the conducted questionnaire, 50% of participants did not feel very communicative or collaborative with their other share house members and the lack of communication and collaboration between share house members has had negative effects on many aspects of the household. 80% of participants think their other share house members could be doing somewhat or a lot better in conserving energy, from these results the following question was raised: "If participants aren't happy with their households efforts to conserve energy, why is there no attempt to collaborate, converse, or discuss these issues with members of the household in order to bring meaningful change?"  There is great potential to focus on collaboration and individual responsibility when it comes to energy consumption, and highlighting members who are home will assist in doing this. Firstly, because it will be easier to identify trends unique to each individual (i.e. when energy use spikes when certain individuals are home and what appliances they typically use that cause the spike). 

## Design Guidelines
### Layout 
The layout needs to be minimalistic and contemporary design style, clean lines, sophisticated appearance. Utilising negative space to draw the eye toward important focal points.

### Iconography 
Using simplistic but familiar iconography for buttons, so users can easily be made aware of what the buttons do (Metaphors to relevant real-life objects or other highly familiar icons i.e. mechanical gear for settings).

### Navigation 
* Navigation should be simple and straightforward to allow users ease of use, this will speed up familiarity with the app and will encourage users to check the app on a regular basis due to its ease of use and quick energy consumption checking ability through coordinated navigation efforts. An overly complex app will detract users from wanting to utilise the app.
* Icons at the bottom of the screen so users can easily switch tabs (different sections/pages of the app).

### Colour 
Colours need to be consistent across all screens, as well as aesthetically pleasing, no clashing of background and foreground colours.
Use of negative space/blank space particularly surrounding features such as graphs and other visual elements.
