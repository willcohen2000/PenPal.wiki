## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
The goal of this app is to enable people who are learning languages online to be able to interact with other language learners around the world. Because of the inherent nature of online courses, students often are not actually using the language that they are trying to learn, just trying to absorb as much grammar and vocabulary. For the vast majority of language learners, it is nearly impossible to truly learn a language that way. This app will supplement learning by connecting people of opposite languages so that both can benefit from the system. This is unique to us because with other services, only one person is learning the language at a time in an interaction, but here, both are advancing in their target language during a conversation.

This is not a service that teaches a language, but rather boosts outside teaching by giving people a chance to utilize what they are learning and in a real-world scenario.

#### Audience
This app specifically targets language learners who are using an online service to try and accomplish fluency in their given language. This is because generally, with some exceptions, people who are using these online services are not getting any opportunities to practice their knowledge with other people who are already fluent in said language. Really, anyone who is trying to learn a language can benefit immensely by using this app.

#### Experience
When you enter this app, you will be prompted to select the language that you want to learn, your native language, as well as four core interests of yours. Next, you will be able to see people who the app deems compatible with you to be able to interact with. Once you pair up with multiple people, you will start a conversation with these people, and begin practicing your language! You will receive constructive criticism from people you are talking to in the form of Corrections, an important feature of this app that will help you grow in the target language. As you learn new vocabulary, you can add them to your own personal dictionary, which will you will have access to as you talk to other people.

[Back to top ^](#)

---

### Technical

#### Screens
* Initial Landing Page
* Login Page
* Sign Up Page
* Pick Languages Pages
* Settings Page
* Home Page
* Messages Page
* Chat
* My Dictionary Page

#### External services
* IQKeyboardManagerSwift
* Firebase/Core
* Firebase/Auth
* Firebase/Database
* Firebase/Storage
* Firebase/Messaging
* DropDown'

#### Views, View Controllers, and other Classes
* Views
  * Find other people Table View Cell
  * Pick native language cell
  * Shadow View (add drop shadow to views)
  * Circle Image View (make image view circular)
* View Controllers
  * Sign up 
  * Login 
  * Initial Landing Page
  * Pick target language & pick native language
  * Home
  * Dictionary
  * Chat lists
  * Messaging
  * Correction
  * Settings
* Other Classes
  * Find other people model
  * User class

#### Data models
* Messaging Chat List
* Chat List
* Home Model

[Back to top ^](#)

---

### MVP Milestones

The MVP of my app will give users the ability to interact with other users that they have been matched up with based on similar interests and languages. They will also be able to correct users so that they will know what they are saying wrong, and the correct way to say things.

#### Week 1
* Create settings page -> 1 day
* Finish login and profile set up -> 2hrs 
* Begin home page to find other people 
     - Create 'Person' class & Firebase model -> 1 day
     - Create function to take compare interests with other people -> 1 day
#### Week 2
* N/A
#### Week 3
* Messages List feature
     - Create Firebase model and class -> 1/2 day
     - Create UI and connect to class - > 1/2 day
* Chat Feature
     - Use Firebase chat feature and learn API -> 1 day
     - Design UI for chat -> 1 day
     - Send and receive chats -> 2 days
#### Week 4
* Correction feature
     - Add ability for users to be able to correct other person's chat -> 2.5 days
     - Add ability for users to receive corrections that other people have given them -> 2.5 days
#### Week 5
* Polishing
     - Make sure app looks good on all screen sizes -> 2 days
     - Bug test and add things in such as alerts to users - > 3 days
#### Week 6
* Submit to app store & continue polishing for demo day

[Back to top ^](#)
