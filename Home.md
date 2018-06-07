# Overview
This is a living document for the Mimu app project. Important information and updates relating to the project will be available here.

## 1.0 Objectives
The Proof of Concept (PoC) purpose is to collaborate with the Mimu team to develop a user understanding of product value proposition and an imitation of graphical functionality and user journey in the form of two apps, one for “Users” and one for “Vendors”. If successful, the PoC will then iterate to the next phase to include functionality.  

## 2.0 Scope of work
### 2.1 Actors
![Actors](https://github.com/mimuapp/wiki/blob/master/Actors.jpg)
* **Mimu team** - David, Mark and AJ
* **Jacks Labs** - Perth based software and application developer

### 2.2 Responsibilities
#### 2.2.1 Mimu team
* Project and product owner
* Elaborate the application requirements
* Provide feedback 

#### 2.2.2 Jack's Labs
* Develop logo and icon design
* Architecture/Wireframes/UI/UX PoC development
* Provide IT infrastructure 

## 3.0 User interfaces
### 3.1 Logo and Icon Design
![Logo]
### 3.2 Wireframe
![Wireframe](https://github.com/jackslabs/wellth-wiki/blob/master/wireframe.png)
### 3.3 Design
![Design](https://github.com/jackslabs/wellth-wiki/blob/master/Design.jpg)

Full design can be found in [Zeplin](https://zpl.io/29N0OAy).

## 4.0 Application Features

The full Functional Specification can be seen in [Mimu Functional Spec]().  A summary of the requirements for PoC Phase is given below.

### 4.1 iOS User Application
* A login screen supports Facebook, Google, and username/password 
* A swipe menu containing navigation items
* A map screen integrated with GPS location showing all Mimu venues 
* A venue screen showing a venue’s logo, description, and menu. Supports 7 different types of menu. Supports shopping cart functionalities
* A screen displaying detail information of a menu item 
* A confirmation screen showing items in shopping cart. “Last Order” functionality will bring up the confirmation screen as well 
* A screen displaying order/account history 
* A screen displaying payment methods.

### 4.2 Functional iOS Integration
* Facebook and Google sign in 
* Google map SDK
* Camera and photo library
* GPS and geo-location

### 4.3 Web-Based Vendor Application
* A login page using username and password
* A forgot password page
* Navigation menu and shared header
* A venue profile page
* A page to display orders (current, unprocessed, awaiting pickup) and supports drag & drop
* For each of the 7 menu categories a page to display a list of items in the category
* An order history page with date filters

## 5.0 System Architecture
The PoC application consists of two components.
* **iOS Application** - A self-contained application which runs on iPhones for public Users.
* **Web-Based Application** - A website based application which runs over multiple browsers for Vendors.

### 5.1 Tech Stack
#### _iOS Application_
* [Swift 4](https://developer.apple.com/swift/) - Native iOS development language.
* [Alamofire](https://github.com/Alamofire/Alamofire) - HTTP networking libarary for Swift.

#### _Web-Based Application_
* [Ionic Framework v3](https://ionicframework.com/docs/) - Framework for app building

#### _External Integration Software Development Kits_
* [FBDSKLoginKit](https://cocoapods.org/pods/FBSDKLoginKit) - Facebookbook SDK for iOS.
* [GoogleSignIn](https://cocoapods.org/pods/GoogleSignIn) - Google sign-in SDK for iOS.
* [iOSGoogleMap]( https://cocoapods.org/pods/GoogleMaps) - Google Maps SDK for iOS

### 5.2 Infrastructure
*  The Mimu User and Vendor apps will be available through TestFlight when they have reached testing phase. 

## 6.0 References
1.	[Original scope](https://github.com/)
2.	[Mimu Functional Specifications]()<br>
