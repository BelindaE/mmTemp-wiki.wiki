



# Overview
This is a living document for the Mimu app project. Important information and updates relating to the project will be available here.

## Objectives
The Proof of Concept (PoC) purpose is to collaborate with the Mimu team to develop a user understanding of product value proposition and an imitation of core functionality and user journey in the form of two apps, one for “Users” and one for “Vendors”. If successful, the PoC will then iterate to offer the MVP products to a small group of Mimu customers across Perth, which will involve a User group and Vendor group. 

## Scope of work
### Actors
![Actors](https://github.com/mimuapp/wiki/blob/master/Actors.jpg)
* **Mimu team** - David, Mark and AJ
* **Jacks Labs** - Perth based software and application developer

### Responsibilities
#### Mimu team
* Project and product owner
* Elaborate the application requirements
* Provide feedback 

#### Jack's Labs
* Develop logo and icon design
* Architecture/Wireframes/UI/UX PoC development
* Provide IT infrastructure 

#### _Native iOS User Application_
* A login screen supports Facebook, Google, and username/password 
* A swipe menu containing navigation items
* A map screen integrated with GPS location showing all Mimu venues 
* A venue screen showing a venue’s logo, description, and menu. Supports 7 different types of menu. Supports shopping cart functionalities
* A screen displaying detail information of a menu item 
* A confirmation screen showing items in shopping cart. “Last Order” functionality will bring up the confirmation screen as well 
* A screen displaying order/account history 
* A screen displaying payment methods.

#### _Web-Based Vendor Application_
* A login page using username and password
* A forgot password page
* Navigation menu and shared header
* A venue profile page
* A page to display orders (current, unprocessed, awaiting pickup) and supports drag & drop
* For each of the 7 menu categories a page to display a list of items in the category
* An order history page with date filters


## User interfaces
### Wireframe
![Wireframe](https://github.com/jackslabs/wellth-wiki/blob/master/wireframe.png)
### Design
![Design](https://github.com/jackslabs/wellth-wiki/blob/master/Design.jpg)

Full design can be found in [Zeplin](https://zpl.io/29N0OAy).

## Application features

The full Functional Specification can be seen in [MimuFunctionalSpec].  A summary of the requirements is given below.

### 1. Registration and sign in
* Connect with FB or Google
* Connect Wearable (Fitbit or apple watch) and/or other health apps (eg strava, health kit etc)
* Include username and password registration and sign in
* Take a [myfiziq](https://itunes.apple.com/au/app/myfiziq-measure-compare-track/id1037228216?mt=8) photo (optional)

### 2. Navigation menu
* Dashboard
* Wealth
* Health
* Goals 
* Wallet
* More
  * Earn More
  * Coaching
  * Market Place
  * Settings (phase 2)
  * Support (phase 2)

### 3. Dashboard
Review the [Datum](https://app.datum.org/) app for ideas.
* During early customer acquisition we will be ‘giving’ users tokens (with a USD value) but then they can be ‘lost’ if they don’t achieve the ‘AI’ health goals set for them 
* We see this page mainly as a visual of total WLTH tokens, the value of the token in USD and number of ‘tradeable’ tokens
* The AI coach will set a number of personalised of 12-week goals
* The goals and a visual completion amount should be displayed
* wHealth maximisation score (like the linked in profile). eg 33% complete (click here to connect more and earn more, invite friends, connect FB, connect Strava etc)

### 4. Wealth
* Total WLTH coins earned/lost (1m/3m/6m/12m)
* Total USD $ value from data earning (1m/3m/6m/12m)
* Projected WLTH coins (1m/3m/6m/12m) (Phase 2)
* Data leaderboards 
* Increase data earnings +

### 5. Health
* Message from the coach (Your future self avatar pic with a written recipe of what you need to do this week)
* Total steps, distance
* Avg steps, active mins, mind rating, sleep quantity
* Personal best
* Avatar results – circumference measurements, visceral fat
* Data leaderboards based on health score
* Any other data available 

### 6. Goals
* Current live goals (extended detail from the Dashboard)
* Goals achieved
* Goals missed
* Goals leaderboard (Phase 2)
* Challenge my friend to a goal (Pooled token reward – winner takes all) (Phase 2)

### 7. Wallet
* Sell WLTH coin– connect to exchange
* Sell for Fiat?

### 8. Earn more
* Connect Wearable - Fitbit and Apple Watch (Earn 100 coins)
* Connect other apps –  Apple HealthKit, Strava, Map My Run, MyFitnessPal (Earn 100 coins)
* Connect your FB/Google/ Instagram/YTube/ Twitter (Earn 150 coins)
* Challenge your mates to a goal (Earn ? coins)
* Refer friends (Earn 20 coins)
* Opt-in advertising (Earn 50 coins)
* Opt-in questionnaires (Earn 50 coins)

### 9. Coaching (Phase 2)
* HealthBot plugin?
* Expert teleconsultation plug in and chat with health professionals paid for by WLTH coin
** Wellness Experts
** Doctors
* Personalised push notification messages (based on data)

### 10. Marketplace
For PoC, use screenshots to demonstrate the experience.
* Wearable purchase
* New Avatar
* Health coaching 
* Gym membership
* Personal training
* Health Insurance 
* Health eats

### 11. Settings (Phase 2)
* Name
* Age
* Language
* Photo
* University (or faculty/degree…)
* City
* Sign Out

### 12. Support (phase 2)
* FAQ
* Email
* Onboarding carousel

## System Architecture
The PoC application consists of two components.
* **iOS Application** - A self-contained application which runs on iPhones for public Users.
* **Web-Based Application** - A website based application which runs over multiple browsers for Vendors.

### Tech Stack
#### _iOS Application_
* [Swift 4](https://developer.apple.com/swift/) - Native iOS development language.
* [Alamofire](https://github.com/Alamofire/Alamofire) - HTTP networking libarary for Swift.

#### _Web-Based Application_
* [Ionic Framework v3](https://ionicframework.com/docs/) - Framework for app building

#### _External Integration Software Development Kits_
* [FBDSKLoginKit](https://cocoapods.org/pods/FBSDKLoginKit) - Facebookbook SDK for iOS.
* [GoogleSignIn](https://cocoapods.org/pods/GoogleSignIn) - Google sign-in SDK for iOS.
* [iOSGoogleMap]( https://cocoapods.org/pods/GoogleMaps) - Google Maps SDK for iOS


### Infrastructure
*  The Mimu User and Vendor apps will be available through TestFlight when they have reached testing phase. 

## References
1.	[Original scope](https://github.com/)
2.	[Mimu Functional Specifications]()<br>
