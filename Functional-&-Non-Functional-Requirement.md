# Functional Requirement
Each of the three system components essentially provides a layer of isolation between the end-user and the database. Firstly, allowing the user to interact with the system through the interface provide much more enjoyable and improve the user-friendly experience. Moreover, this isolation layer also protects the integrity of the database user doing anything outside the things that system designs to handle. It is essential to enumerate exactly which function a user will be presented, grouped by component. 

### 1. UI system for mobile application  
Users of the UI system for the mobile app must be provided with the following functionality: 
* Create an account 
* Account management 
* Log in  
* Log out 	
* Connect with music boxes through the box's code
* Choose songs from the music provided library 
* Send messages to the specific music box 
* Notification for new messages 
* Build their own music library 
* Send a song to the specific music box  
* See the messages history with specific user  
* View friends list 
* Add friends  
* Display name when sending message 
* Create room to chat with specific box 
* Enter the specific chat-room

### 2. Box's system and UI
It is designed for the elderly who keep the physical music box, the music box has all of the functionalities of the mobile application, except for account creation.  

# Non-Functional Requirement
MusicBox is a standard mobile application, the non-function requirements of the system are also very basic.
### 1. Operational requirements 
  * Technical environment requirements: All the connections will have real-time database updates; a version of the system will be provided for customers connecting via smartphone or tablet. 
  * System integration requirements: The system will read and write to databases in the system. 
  * Portability requirements: The system must be able to work on Android and iOS and work on different mobile devices. 
  * Maintainability requirements: New version of the system must release in every six months, system support maintenance if errors or bugs happen.
### 2. Performance requirements: 
  * Speed requirements: response time must be under 5 seconds for any transaction over the network; the database must be updated in real-time.
  * Capacity requirement: there will be a maximum of 300 simultaneous users at peak time.
  * Availability and Reliability requirements: System will store data of around 6000 users for 2mb per data; maintenance time shall not last long more than 5 hours; the system will have 99% uptime performance.   
### 3. Security requirements:
  * Access control requirement: Only admin will be able to change and modify the app function
  * Encryption and Authentication requirements: data will be encrypted in order to provide security; user needs to verify their identity to create an account or log-in
  * Virus control requirement: the app will be checked for viruses to ensure safety for customer 
### 4. Cultural and Political requirements: 
  * Customization requirement: The country manager will be able to change and modify the database to capture country-specific information. 
  * Legal requirements: Personal information cannot be transfer out of their region; no one can access customer’s detail and transaction history. 
