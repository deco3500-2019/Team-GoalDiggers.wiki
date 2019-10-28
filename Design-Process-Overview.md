## 1. Initial Research
[Link to user interview.](https://github.com/deco3500-2019/Team-GoalDiggers/wiki/1st-Interview)

After defined what our domain problem is, the design process started with the research that what is the causes behind the problem and how could we improve elderly’s social connection, especially the relationship between them and their family or friends. We decided to have interviews with our target audience to find out our problems and whether they are familiar with using smartphones or other electronic devices. 

From the user research and interviews, we decided to create an app and an electronic box which suits for both groups of people who do and don’t use smartphones. We also believe app and box would be an ideal way to reach our goal and solve the problem.

## 2. Initial Design (sketches)
![IMG_2355](https://user-images.githubusercontent.com/41930494/67459563-3d84c600-f67c-11e9-8179-35ec9aba34da.jpg)
![IMG_2356](https://user-images.githubusercontent.com/41930494/67459564-3e1d5c80-f67c-11e9-8246-1cebc515463e.jpg)
![IMG_2350](https://user-images.githubusercontent.com/41930494/67474456-d70da100-f697-11e9-81cf-01ec3af189d7.jpg)
Our concept was to build an app and an electronic box for Music Box. The app allows users to send music or text message and have a music list that user able to choose what music to send. There’s also a friend list which shows whose boxes they have added. The audience of the app would be elderly’s family member who are familiar with using smartphones. 

On the other side, for some elderly who don’t use smartphones a lot, we wanted to build a box with a screen on it which elderly could just check the messages by looking up the box. The box can receive message and play the song which send by the app. In addition, every box will have a unique ID so that app user would be able to recognize which box they want to send to.

## 3. Test, evaluate, iterate
[Link to 1st user testing.](https://github.com/deco3500-2019/Team-GoalDiggers/wiki/1st-User-Testing)

We did our first user testing of the initial prototype. At this stage of testing, we wanted to find out what other features could be added in our app and whether our concept could solve our domain problem. We interviewed some elderly and young adults which rarely contact their grandparents. Most of the interviewees thought the idea of sharing music might help increase the frequency of interaction.

Our prior issue in this testing is how are we going to create the music library. Some testers suggested if we could connect to Spotify and choose song from there. Also, some suggested to create a local music library and allow them to add songs from their device. However, we wanted to try using Spotify API to connect with them.

Through analyzation, some features would be needed to implement in our next prototype. Including login system and the interaction between the box and app. Testers hoped that not only the app can send message to the box, but also the box can reply the message as well. Also, we decided both elderly and their children or friends can own the box.

## 4. Second Prototype (Marvel)
<img width="690" alt="Screen Shot 2019-10-24 at 9 33 21 PM" src="https://user-images.githubusercontent.com/41930494/67484240-fcf07100-f6aa-11e9-8ec7-c7a5c8baae9c.png">
<img width="517" alt="Screen Shot 2019-10-24 at 9 34 10 PM" src="https://user-images.githubusercontent.com/41930494/67484243-feba3480-f6aa-11e9-8965-fd90b7b02892.png">

After analyzation, we developed medium fidelity prototype by using Marvel. Besides adding functions that mentioned above, we also created a profile page that users able to manage their profile and know which music box they had connected to.

In this prototype we mocked music list in the form like music library. Assume there are already some songs in the system, and users could add songs into the library. 

## 5. Third Prototype (Showcase)
We had coded our functional prototype for the showcase. In this prototype, we only performed login system, send text messages, send songs by type in the name of the song, and receive text messages and songs. 

While developing the third prototype, we decided to forgive Spotify API because we found out it was quite complicated to implement it. And there’s limitation for playing the songs (could only play 15 seconds). At the end, we added two songs into the system to allow demonstration.

## 6. User testing and evaluate
[Link to information of second testing](https://github.com/deco3500-2019/Team-GoalDiggers/wiki/2nd-User-Testing)

We did another user testing of the latest prototype to discover what should be improved in the future development. And we found out that most people believe that this app can solve our domain problem and people would like to use it in the future. The function improvements will be mentioned in the section below. 

## 7. Future improvement
[Link to details for future work.](https://github.com/deco3500-2019/Team-GoalDiggers/wiki/Future-Work)

We received some feedback during the showcase which would be useful for future development. It was suggested allowing users to drop music file in the music library and construct the music library together. Another suggestion was having clearer identifiers, so the receiver could understand when and what song had been sent from the other side easier. And maybe able for user to check unseen message so they won’t missed out text messages or songs.

Below provides the workflow that we expected in the final product:
![workflow](https://user-images.githubusercontent.com/41930494/67494425-83fa1500-f6bc-11e9-811b-ca7f8ca4ab35.png)