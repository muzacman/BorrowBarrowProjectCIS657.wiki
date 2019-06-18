The link to our project report is [right here ](https://docs.google.com/document/d/120Gp9SOc2OwvnDHFdhJmY2G9NXFH7zQRJlq2FM-cYV4/edit)

For those who cannot access it, the following is the report as it is on the drive:

**Innovation Requirement:**

For the innovation requirement, we decided to improve upon an existing app idea. The app idea was to allow the user to keep track of the tools they have lent out to their friends and/or associates. The existing apps implemented this idea but the UI was not too intuitive and the range of what it could track was limited. Therefore, we decided to take this idea and improve upon it by having an improved UI and allow the app to track any items that have lent out currently.  Our original intention was to also allow users to create a community of trusted friends within the app where they could search for items they needed and borrow them from among their friends.

**Base Requirements:**

For these requirements, we decided to utilize Firebase by Google as well as a UITableView in order to display information to our users. The table would display the items that they own and are willing to lend out and the Firebase part would help store the user’s information so that it will persist between sessions. We also implemented multiple screens as we needed to allow the user to not only add items to their shed, but also edit them as well. As a result, we have a screen for each of those actions. The UI we ended up creating is simple and responsive so the user can navigate between screens quite easily as well as reach the destination screen within a few taps.

**Mobile Backend Integration Requirements:**
	
We managed to integrate with Google Firebase with our app. We used Google’s authentication to allow the user to create a secure account and then the database was able to store information on the items in each user’s “tool shed” and the other users they are lending the items out to. This structure would allow for the next version of the app to implement the community searching and request.


**Network Integration Requirements:**
	
For our app, we decided to make use of the EventKit API that Apple provides. The API allows us to obtain data from calendars and reminders, both of which can be stored onto iCloud. The app will automatically create a reminder provided the option is toggled to do so. When the user lends out an item, the app will obtain the user’s default calendar that their reminders use and will create a reminder informing the user when the item is going to be returned and from who. We also attempted to have the app delete the appropriate reminder once the item was either returned or deleted from the toolshed. Unfortunately, we did not have enough time to get it working and the reminders will remain as is. 

**Advanced Platform Integration Requirement:**

For this requirement, we decided that the camera would be best suited for our app and its purpose. Since our app is meant to be a way for people to keep track of the items they have loaned out, it would be beneficial if they had a picture of their items on their list so they can identify them much quicker. We use the camera whenever the user decides to add an item or a friend to their list and touch the “Camera” button. This will prompt for the user’s permission to access the camera and if granted, will open up the camera and allow the user to take a picture and use it for their listing.

**Deployment Requirement:**

We were able to install the app on an iPhone 5s, 6, 7, 8 plus, and an iPad 6th generation. We decided to distribute our app locally or among people we knew rather than deploy it on the app store.Through this we were able to see that the constraints we had chosen and overall layout did not work for all screen sizes, and it provided us an opportunity to improve on further iterations of the app. 


