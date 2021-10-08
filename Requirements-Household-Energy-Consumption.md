OLD VERSION - REVISE AND REWORK

# Overview
The undertaken research into the domain of household energy consumption identified one main problem, being the existing unconscious habits of consumers due to a lack of energy visibility. Designing for the the opportunity presented within this problem will be the main focus of this project, as there is an opportunity to design a technology that is able to force consumers out of these habits of unconscious energy consumption and into a more actively and conscious awareness where users are motivated to conserve energy. Additionally, based off the research it would be most beneficial to focus the technology design on empowering and assisting users in decision making rather than being fully automated.

The proposed technology design aims to assist in understanding how providing users with energy usage data which is understandable, interactive, and actionable, may help to change the attitudes and habits of consumers.

The proposed technology will be mobile application that will utilise the following information in order to provide feedback: 
- Energy use data for the household
- Weather data
- Time of day 
- Household member phone location services 

Feedback will be provided in a number of ways, firstly, the energy use data gained from household appliances will allow the proposed technology to display current energy usage, daily usage, historical usage and a breakdown of usage by appliance. 

Additionally, energy use data combined with weather data and data determining the time of day will be used to present household members with “ideas” or recommendations/suggestions that decrease energy consumption and are easily actionable.

Furthermore, using phone location services of household members will allow the proposed technology to determine who is home and consuming energy, and who is not home. This will also influence idea generation as well as aiming to encourage household members to take responsibility and accountability for their individual energy consumption.

# Requirements
### System Concept Statement
The proposed technology will aim to reduce energy consumption and increase levels of energy conservation in the household through both feedback features and alternative suggestion features which will also aim to increase the level of collaboration and individual responsibility of share house members.

### Interaction Paradigms
- Graphical display
- Mobile devices (i.e. phones, laptops, iPad).

This technology will utilise a tablet attached to the wall of the household, so that all users have easy access to the information in the household. A tablet was chosen over a mobile phone application due to the fact that while the main goal here is to reduce energy consumption through awareness, motivation and collaboration, there is also another goal of being able to integrate this technology into the routines of household members, which would be done by firstly making energy more "visible". In effectively integrating this technology into the household, the goal is for household members to interact with the technology upon their arrival home as the tablet is their first point of reference when they walk through the door. This concept was discussed in the research, defined as a "point of behaviour".

If this technology/application was implemented into a mobile phone, users are less likely to incorporate the use of this technology into their daily routine because: Firstly, mobile phones are often used constantly, so aside from push notifications there isn't a way to encourage continuous use and interaction with the application. As discussed in the research, there should be a heavier focus on developing technologies that empower and assist users in their own decision making, and avoiding developing automated and technologies that do the work for users. For the point of push notifications, the research described the ways in which these technologies currently present information, explaining that non-discrete and interruptive ways of presenting information to users (i.e. push notifications) are often irritating and require the user to divert their attention from what they may currently doing, and on a mobile phone this could be a number of things. 

Furthermore, by presenting information in a discrete and non-interruptive manner via a tablet or "point of behaviour", it will give users a greater ability to eventually carry out more sophisticated tasks without being prompted by these technologies, making any initial preference for push notifications obsolete. This would be opposed to utilising a mobile phone with push notifications as a reminding tool, which would allow users to remain complacent and would not be as effective in educating and leading to better habitual behaviours without prompt.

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

**Supporting Justifications:** From the undertaken research and particularly conducted interviews, multiple participants explained that they did not have access to energy usage data that was meaningful or significant to them, and they did not understand their electricity bill when it provided details of kilowatt usage, nor does their electricity company provide visual data such as graphs to display this data in a way that is understandable. Additionally, research has seen that monetary value is an effective motivator to conserving energy.

### Main Feature - Recommendations
**Feature Description:** Ideas presented to the user which would be an alternative and more efficient to current activities being performed. Ideas would be generated from weather data, time of day, appliances in use, and appliance use trends. For example, if users typically undertake laundry in the late evening and opt to use the dryer for quick drying, the technology would identify a day and respective time where weather would allow for quick drying, and recommend for laundry to be undertaken at that particular day and time, and the utilisation of air drying as opposed to using a dryer. 

**Rationale:** On top of the need for more energy visibility for more effective energy conservation, there is a need to present users with alternative actions that can be undertaken to reduce their consumption. Simply displaying energy consumption in a more understandable way is not an effective way to reduce energy consumption. Additionally, there is a need to increase collaboration and communication among share house members, and so by presenting ideas to users which provide ways of collaborating (i.e. preparing meals together rather than using cooking appliances multiple times throughout the evening), would add to the effectiveness of energy conservation within the household.
 
**Supporting Justifications:**
(Strengers, 2011), explains that: "Disinterest occurs due to the disconnection between resource consumption data and perceived non-negotiability of everyday practices", implying that simply providing feedback without also providing learning opportunities or effective recommendations for alternatives would lead to a technology that is ultimately ineffective. Technologies should be developed so that they challenge current sociocultural expectations and trends by encouraging users to change their energy conservation habits and routines, and the goal of the recommendations/ideas feature aims to do just this.

### Main Feature - Breakdown Usage
**Feature Description:** Pie chart that provides a breakdown of usage by appliance. The pie chart will include the percentage use of each appliance out of 100% of total energy use.

**Rationale:** The purpose of the breakdown feature is to provide users with a clear understanding of which appliances use the most energy, or which appliances are used the most, and hence use a large portion of energy. Additionally, the chart will provide useful insights into where energy is being most wasted (i.e. if lights account for 10% of the total energy consumption, it likely means that unused lights are not being turned off around the household. 

**Supporting Justifications:** From the undertaken interviews it was seen that when participants were asked: "What features or what types of data would you like to see when viewing your household energy consumption?" Multiple participants responded saying that they would like to see a breakdown of individual appliance energy use, so that they are more aware of how certain appliances impact their energy consumption and therefore the price of their electricity bill.

### Main Feature - Historical Data
**Feature Description:** Graphical data over a longer period of time which displays the energy usage over the course of the week, month, or year. Users will be able to compare their usage throughout these periods, identifying days where energy consumption may have spiked, or periods where energy usage was minimal. Additionally, users can monitor their progress and check for more long-term trends with their energy data (i.e. using more energy during the summer).

**Rationale:** There is a need to be able to provide comparative data to users where they are able to track their progress or see the differences in their energy usage, by providing historical data in the form of graphs, statistics, or other forms of comparative data, users are easily able to see how their energy usage has been tracking over an extended period of time, not just a 24 hour period. The bar graph will provide breakdowns for certain periods: weekly, monthly, and yearly.

**Supporting Justifications:** From both undertaken research and conducted interviews it has been identified that the ability to compare energy usage over a set period has a positive influence on consumer habits. Additionally, the historical data feature was a heavily requested feature in the conducted interviews.

### Main Feature - Location Awareness for Household Members
**Feature Description:** Providing a feature that displays which household members are currently home and using energy, and which ones are not. This will influence ideas generated by the proposed technology.

**Rationale:** By adding household members to a single account within the application, they are able to check the same household energy usage, identify who is home, and where the most amount of energy is coming from. Additionally, as this feature influences generated, it encourage collaboration between members (i.e. if all household members are home in the evening, a suggestion to collaborate in making dinner will be generated). 

**Supporting Justifications:**
From the conducted questionnaire, 50% of participants did not feel very communicative or collaborative with their other share house members and the lack of communication and collaboration between share house members has had negative effects on many aspects of the household. 80% of participants think their other share house members could be doing somewhat or a lot better in conserving energy, from these results the following question was raised: "If participants aren't happy with their households efforts to conserve energy, why is there no attempt to collaborate, converse, or discuss these issues with members of the household in order to bring meaningful change?" This could be due to relationship barriers between members, as having these types of conversations where efforts to conserve energy are criticised, are indeed tough to have with people you aren't close with. From this information there is great potential to focus on collaboration and individual responsibility when it comes to energy consumption, and highlighting members who are home will assist in doing this. Firstly, because it will be easier to identify trends unique to each individual (i.e. when energy use spikes when certain individuals are home and what appliances they typically use that cause the spike). Additionally, this feature will assist in generating appropriate ideas (i.e. if the stove is typically in use at 6pm and all members are home, a recommendation to collaborate in preparing a meal together would be made, as opposed to only one household member being home at 6pm, then this recommendation would be useless). 

## Design Guidelines
### Layout 
The layout needs to be minimalistic and contemporary design style, clean lines, sophisticated appearance. Utilising negative space to draw the eye toward important focal points.

### Iconography 
Using simplistic but familiar iconography for buttons, so users can easily be made aware of what the buttons do (Metaphors to relevant real-life objects or other highly familiar icons i.e. mechanical gear for settings).

### Navigation 
* Navigation should be simple and straight-forward to allow users ease of use, this will speed up familiarity with the app and will encourage users to check the app on a regular basis due to its ease of use and quick energy consumption checking ability through coordinated navigation efforts. An overly complex app will detract users from wanting to utilise the app.
* Icons at the bottom of the screen so users can easily switch tabs (different sections/pages of the app).

### Colour 
Colours need to be consistent across all screens, as well as aesthetically pleasing, no clashing of background and foreground colours.
Use of negative space/blank space particularly surrounding features such as graphs and other visual elements.
