# BuzzDeals
​[BuzzDeals will notify you of food and drink deals currently available within your area.]

## Audience
[Anyone looking for local food and drink deals.]
​
## Experience
[Users will open the app and view list of daily deals in the area and they may toggle button to be notified of nearby deals according to their current location.]
​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]

Deals Core Data model
 - thumbnailImage: UIImage
 - Business Name: String
 - Original Price: Double
 - Discount(Price/Savings): Double
 - Description: String
 - Address: Exact business location
​
## Views
![PaperPrototype](https://github.com/larisabotello/BuzzDeals/blob/master/BuzzDealsPaperPrototype.jpg)
​
## Controllers
[What controllers will we need? What will they do?]
- LoginViewController: Logging in or signing up for an account
- NavigationController: Navigate through the app home screen, search bar, settings
- SettingsViewController: Choose to Log out of the app or to set the radius of getting deals from restaurants
-SearchBarViewController: Search for a specific restaurant in the user's area
## Other
[Any other frameworks / things we will need? Helpers? Services?]
- Location API
- Groupon API for Deals?
​
# Daily Milestone
## Day 1 - Monday
[List of tasks needed to be complete before you can start user testing]
- Design Document
- Set up project: Install CocoaPods & Connect Firebase
- Add project to Github: Add contributors
​
## Day 2 - Tuesday
[List of tasks to complete the implementation of features]
- Login/Sign Up
- Log Out
- Home Page
- Settings Page
- Search Page?
- Connect Groupon API or import deals data
- Connect Location API

## Day 3 - Wednesday
- task 1
- task 2
- task 3
- [...]