#  Overview
This section provides details into the design of the proposed technology, including a description of the conceptualisation of the problem space and technology design, conceptualisation of existing solutions and alternative conceptualisations entertained in the design process. This section also contains inspiration for the design, as well as initial sketches, first drafts, and refined designs. Finally, personas and interaction scenarios were also created to convey scenarios where the application would be used, and to assist in the design process.

## Conceptualisation of the problem/opportunity space
Users understand that in order to operate things such as appliances, energy must be used, but because energy is not inherently visible and is not seen as it is used, energy as a concept is one that remains in the back of the minds of users. Additionally, because appliances are not manufactured or designed to provide feedback (which would make energy a more visible concept), the ever-changing socio-cultural expectations and trends of energy consumption do not get challenged. These two main points along with the conducted research are what will form the conceptualisation of the design opportunity presented in this problem space. 

## Design Conceptualisation
### Energy Visibility by Feedback
The first concept that this design will address is the concept of energy visibility. As discussed throughout the research, the invisibility of energy has resulted in a disconnect between user behaviour and energy consumption, hence the concept of energy visibility aims to do exactly this, make energy visible so that users can make the connection between their behaviour and their energy consumption. Additionally, the concept of energy visibility aims to address the issue of awareness, also discussed in the conducted research, where the awareness of ones habits and actions, would be integral in order to motivate change within the user, therefore logically with an increase of energy visibility should come increased user awareness. 

### Recommendations for Alternative Behaviours and Practices
The third concept this design will address is the concept of alternative recommendations in order to prompt users to undertake actions or perform tasks which are more energy efficient alternatives to what is currently being done. From the research it was discussed that in order to be more effective at changing user behaviours and habits, energy visibility and feedback should be accompanied by recommendations that are easily actionable by the user, otherwise the user is simply presented with more detailed and understandable data, but are not sure what to do with the information. 

### User Conceptualisation
The goal would be for users to conceptualise this technology as an appliance in which they use every day in order to make more efficient decisions for the benefit of the household and their household members. This technology would be seen as the ideal avenue of gaining relevant information about their energy use that can be reviewed and analysed, and an avenue for finding ways to reduce energy consumption and increase collaboration with other household members through the ideas and suggestions the technology is able to provide. 

### Alternative Conceptualisations
One alternative conceptualisation entertained in the process of coming up with an effective design was the conceptualisation of energy consumption through an inanimate object in combination with an interactive interface. As discussed in the conducted research, the use of traffic light visuals on users had a positive effect on their efforts to conserve energy due to its obvious and recognisable colour scheme (Strengers, 2011). Additionally, in the previously conducted domain research, the concept of the smart light, which utilities a range of different colors to convey various things (i.e. appropriate times to carry out energy intensive tasks like laundry, or conveying energy consumption using the traffic light analogy). The idea of the smart light, and the concept of using an inanimate object to display information in a way that can be easily understood by users just by using colors seemed like a creative and effective way to relay information to users. However, there were several issues identified with this approach:
- Using the inanimate lighting object on its own would be unable to provide detailed energy consumption information like historical data. 
- Combining the inanimate lighting object with an interactive interface seemed counter intuitive as users must refer to two pieces of technology in order to receive information, as well as the inanimate lighting object potentially making the interactive interface obsolete or not useful in the eyes of users.
- The inanimate lighting object itself cannot provide recommendations for alternative behaviours or practices that would be more efficient. 

Another alternative conceptualisation entertained in the process of coming up with an effective design was the conceptualisation of push notification reminders sent through the mobile phones of household members to let them know if there was an energy spike and which household appliances were responsible for the spike. This was initially considered as it forced more individual responsibility and obligation on household members but the concept was ultimately rejected for a few reasons:
- Puts the technology more in control, resulting in less accurate and ideal outcomes (i.e. if energy spikes due to appliances having to be used at the same time, or other scenarios where energy spikes cannot be avoided). This would result in an unnecessary and useless notification being sent to all household members for spikes than  cannot be avoided.
- Notifications are a disruptive way to present information users, often appearing at unwanted and unwarranted times and hence are not the most effective way to get information across to people.

### Existing Solution Conceptualisations
Existing solutions often conceptualise the issues within this problem space as an issue that can be solved simply by providing users access to more data, as this conceptualisation assumes that individuals will act as micro-resource managers in their homes (Strengers, 2011). The undertaken research has highlighted the importance of giving users more than just data and feedback to work with, but also collaborative tools and recommendation tools that further encourage users to act. However, many existing solutions today, and solutions in development continue to base their design of the premise that all individuals can be equally motivated to manage their resources through awareness. 

The use of energy use charts have been widely used by designers and developers to provide users with understandable energy data, seen below is an energy use application by Kogan. It provides an easy to understand energy consumption chart, as well as conversions from kilowatts to a daily monetary value. While this provides users with a lot of good insights and the potential to reduce energy consumption, this application once again assumes all individuals can be equally motivated and are micro-resource managers when presented with data. Additionally, the application is highly generalised so its effectiveness on reducing energy consumption and appealing to specific audiences due to being marketed towards the general public is poor. Additionally, the application does not provide other tools for managing and reducing energy consumption, which through the conducted research, significantly reduced the utility and usefulness: "In-Home Display Systems achieve mixed consumption reductions predominately within the range of 5–15 per cent. However, ecofeedback is likely to appeal only to environmentally motivated people, and conservation benefits may wane over time (Strengers, 2011). 

![Kogan Energy Application](https://media.discordapp.net/attachments/887311261128335427/895985796455219241/Kogan-energy-app.webp)

### Conceptualisations of Social & Mobile Computing
* **Awareness:** Being able to monitor the actions of others, conceptualised as being able to monitor the actions of household members in their consumption of energy through the appliances in use feature, breakdown of energy use by appliance, and being able to see which household members are home and its correlation with current energy usage.
* **Activity traces:** Being able to see a history or progression of someone else's actions with a system, conceptualised as being able to see household progress and historical energy consumption data in the statistics features.
* **Coordination:** Being able to plan/choose your actions to fit with others to avoid duplicating the amount of work needed, conceptualised as being able to plan tasks such as undertaking laundry or cooking meals with others as opposed to undertaking them themselves.
* **Collaboration:** Successfully accomplishing something as a team through the use of awareness and coordination, conceptualised as household members collaborating and work towards the common goal of reducing energy consumption and undertaking more tasks as a team than as an individual.
* **Location Awareness:** Having the ability to sense and react to the situations of the user (Lovett and O’Neill, 2012), conceptualised as the technology being able to sense the current energy consumption situation by gathering information from sensors throughout the household, and reacting to this information by relaying information back to the user on the interactive device, as well as being able to monitor the location of multiple users to determine who is home and relaying the appropriate recommendations relevant to the household situation.

Existing solutions have conceptualised activity traces in a similar way to how awareness is conceptualised in this proposed technology, and also conceptualises location awareness similarly by sensing and gathering household information and relaying it back to the user, however existing solutions do not utilise the location services on users mobile phones like this proposed technology would for location awareness, this mobile concept is unique to this design.

## Inspiration
For the breakdown/statistics features, the battery usage section in the settings of a typical iPhone provided some useful information that guided this features design. Firstly the daily usage is presented in a bar graph and clearly shows when the phone is being used most heavily and when the phone is not in use. Furthermore there is a breakdown by application, which would also show how much of the total battery percentage has gone towards operation that application. This is similar to the proposed pie chart that breaks down energy usage by appliance.

![Phone battery usage and usage by app](https://media.discordapp.net/attachments/691589895483031614/887308136548032512/image1.png?width=279&height=497)

## Initial Designs of Mobile Application Design
From the written design conceptualisations initial sketches of some of the main features were drafted, with the current energy usage feature (top sketch) and the statistical breakdown feature (bottom sketch) can be seen below. For the current energy use feature a line graph was sketched to display the levels of energy consumption throughout the day, this visual is relatively easy to understand and provides the user with clear information about their energy use (i.e. when spikes have occurred). For the statistical breakdown feature a pie chart was sketched which contains a breakdown of total energy usage by appliance, this visual is very easy to understand and allows the user to easily identify which appliances heavily consume energy, which ones do not, which appliances have the ability to be cut back on energy use, etc. This basic visual provides the user with an abundance of useful information. Additionally, this sketch also has a "members of the household" visual where it can be seen that this household has 4 members. This feature can be expanded to display individual consumption for even more useful insights.

![Main Screens Initial Low Fidelity Prototype ](https://media.discordapp.net/attachments/887311261128335427/893836682816798730/image0.jpg?width=371&height=494)
![Secondary designs](https://media.discordapp.net/attachments/887311261128335427/887562952566255686/image0.jpg?width=373&height=497)

## Revised Designs of Mobile Application
From the initial sketches as well as additional research and a revised target audience, more refined and detailed sketches were drafted. These sketches include the main features in their corresponding screens and will become part of the low-fidelity prototype. 

![](https://media.discordapp.net/attachments/887311261128335427/893836894717222962/image0.jpg)

![](https://media.discordapp.net/attachments/887311261128335427/893837073134530600/image0.jpg)

![](https://media.discordapp.net/attachments/887311261128335427/893837018340139038/image0.jpg)

![](https://media.discordapp.net/attachments/887311261128335427/893836960890761236/image0.jpg)

## Interaction Scenarios

![Interaction Scenario 1](https://media.discordapp.net/attachments/887311261128335427/887567498986287104/image0.jpg?width=663&height=497)

## Personas
![Persona 1](https://media.discordapp.net/attachments/887311261128335427/896027696646209556/Screenshot_89.png?width=361&height=495)
![Persona 2](https://media.discordapp.net/attachments/887311261128335427/896027708448981022/Screenshot_90.png?width=355&height=494)