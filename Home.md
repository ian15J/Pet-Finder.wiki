Welcome to the Pet-Finder wiki!

Screen Sketches

Alex Blomquist, Bailey Gorlewski, Ian Johnson, 

Zachary Hirst,

**Actors and Functionality**

1. “User” someone who is looking for pet(s) to adopt
   1. **“Change account settings”** update private settings (Password, Username, etc.)
   2. **“Chat with matches”** communication between “Shelters” and ”Users”
   3. **“Report bad actors”** report actors that aren’t following the guidelines of the app
   4. **“Make/edit profiles”** update/create public user profile attributes (Name, Bio, etc.)
   5. **“Filter listings”** set filters to allow only profiles with/without certain attributes to be visible (Allergies, Breed, Species, etc.)
   6. **“Swipe through pet listings“** (Like/Dislike) swipe right for like, left for dislike
2. “Shelter” someone who has pet(s) for adoption
   1. Same as “User(a-c)”
   2. **“Make/edit pet listings”** update public pet listing attributes(Bio, Breed, Species, fees, picture(s) etc.)
   3. **“Swipe through ‘User’ profiles”** swipe right to match, left to reject match
   4. **“Edit shelter account”** changes public shelter attributes (location, Name, etc.)
3. “Admin” someone who oversees the application and moderates actors
   1. Same as above
   2. **“Approve Shelter accounts”** give “Shelter” accounts ability to make listings 
   3. **“See reports”** view reports on actors who violated app guidelines 
   4. **“Delete actor data”** delete user profiles, shelter profiles, or pet listings 

**Non-Functional Requirements**

1. **Performance**
   1. **Account creation takes under 2 seconds after hitting submit**
   2. **Pet listings load in under 5 seconds after first login**
   3. **App startup takes under 30 seconds**  
2. **Maintainability**
   1. **The app should have user objects that can be given differing permissions verses having multiple different user objects**
3. **Scalability**
   1. **The app should be able to support 6 active users at a time**

**Tables and Fields**

* **Account**
  * **User ID - Primary key**
  * **Permission ID (type of user) - foreign key to Permission Table**
  * **Username**
  * **Email**
  * **Birthday**
  * **Hashed Password**
  * **Last login**
  * **Active**
  * **GPS account creation data (records location)**
  * **Bio**
  * **Profile picture**
* **Permissions** 
  * Permission ID - Primary key
  * Permission level
* **Pet Listing**
  * **Listing ID - Primary key**
  * **Account ID - foreign key to Account Table**
  * **Pet name**
  * **Species**
  * **Breed** 
  * **Age**
  * **Size**
  * **Pet picture**
  * **Adoption fee**
  * **Bio**
  * **Hypoallergenic status**
  * **Adopted or not (will hide/remove listing when True)**
  * **Likes**
  * **Dislikes**
* **Report**
  * Report ID - Primary key
  * Account ID - foreign key to Account Table
  * Reason for report - Simple categories ie (Bad environment, etc.)

**Screen Flow Diagram**

**![](https://lh5.googleusercontent.com/-KUTUuYJlKHHyx3j_r4xHuUt6GFN12Hz6EApfc9IMgP4RZXLmScjajC5rp1qhxdmhrRhp3ygofaUpstUvRtTW8kkCq4PXETA-e4daNEy_dUdVrlSpvYGzPpbENG1XXwg4HHEo1mK=s0)**

**Figure 1-8**

**Fig 1: Account Creation Screen (Bailey)**

**![](https://lh6.googleusercontent.com/ako6ZyoYmG2_S0gd1bW3kthYwODSponfGc28_w4byb7eUEc-SUO8zVGJHkVXsf4PavofaxhDGpcWB0TGcOaa7nDkTRnCJtpa2ZJc0TfotaRLTSCVx3C1kb0nrodUVEuEZy2m8yuq=s0)**

This page allows users to make accounts on the application. They need to fill in their username, email, password, as well as their date of birth (to confirm they are 18 or older). They will also have to agree to the terms and conditions of the application (tapping on this will open terms and conditions). Once they are done filling out their account information, they will hit submit, which will create their account. After submitting their account creation, the user will be brought to the profile editor page.

**Fig 2: User Reporting Screen (Alex)**![](https://lh4.googleusercontent.com/JuVozRayZRaavu2pyZTy8oOYBO8nvXwHCxq4RoNhC2DEHlvrVk4d5CEWNEYmTALpVSABMI6hgGI1szTVpO37sl3oT-DXX62LMD46rK-PbSCgBeXNkZ_6308UufKVxSNKJugB2oCj=s0)

This page would overlap the profile page and be reached via a report button. This page would allow Shelters to report accounts on the application. They need to choose the reason as to why they want to report the user. After this the user would then add additional context as to why they are reporting but it would not be required. This screen would pop up over the chat screen from where they initially wanted to report the user. Once the user is done filling out the forum they would then hit the submit button where it would be sent to a box of report fillings. 

**Fig 3: Pet Swiping Page (Zach)** 

**![](https://lh5.googleusercontent.com/4yRbg35xooUYnNtLQK6t6RNb62DLj6dH91jttP2oIhsF6rJFAlDSU_f4fhcrLwM0npsapQ-a3LFKrReNcVxYlqzbZwc_hOmgI7YLHqDplY0-FWvheHaep8D1baZNSgnCrczCwLFJ=s0)**

The main page after you log onto the app. The swiping page is where the user searches for pets. The information shown on this page include the pet’s name and some interests/ descriptors shown as “Dog, Shelti, Boy, Fetch”. The 4 symbols shown below the picture are for returning to the previous profile, not interested, super interested and normally interested. Also, at the bottom of the app screen there are links to the other main pages of the app.

**Fig 4: Chat Screen (Ian Johnson)**

![](https://lh5.googleusercontent.com/lcCueCj0qo20TsaLO2NcOWEEg67B-U5KnOMWPm1mZ2yH9mCJs57N4Xz4KbLHgbotw6bAxUX9AXYofweFZvDqlGeByi3EmlQL4qLq9f4k0HNnp0jE-JB7J7YRDBqImdiYXUUz15CF=s0)

This chat screen is accessed by clicking on a chat from the Messaging page, to return to the messaging page the user can click the back button in the top left of the screen or view the recipient’s profile page, by clicking the profile picture in the top left. This screen is a chat between a “User” and “Shelter”, where they can discuss privately, details about the adoption process. At the bottom of the page. The Actor can send a message to the recipient, using the textbox at the bottom of the screen. Messages are neatly displayed to the Actors. Lastly a scroll icon is visible on the right side of the screen to indicate how far in the conversation an actor is viewing.

**Fig 5: Messaging Page (Alex)** ![](https://lh6.googleusercontent.com/FxgvZizp0SfIMsCgNDJLg5KpmKuB8onVKD_29_1GYGmlgNL1ZAU5ovo3jLXRZ8TsbYM0ea_s7dYIhsVDVDk8HiqUd4_UJnyurc0w6fN7X7pVoBBSCHxkulFIPwZbh0uxQqCR5F70=s0)

The messaging page would be reached via the main bar which is accessible most of the time on more central pages. They could then use this screen to select different dogs they’ve matched with or potential owners if they’re a shelter. 

**Fig 6: Account Profile (Bailey)**

**![](https://lh5.googleusercontent.com/pDIp6sI5nMWJ5Lxb1Walhbu3MSz4h2AnzRnk7WYVyITq2QRx4RSqIk9jJSS2PSy54GjeQQfuUlgs_f_P8a3aq10x16_2t6nrrNkrrEYK211ndLsdRutO1UgOeB_mqkfYtpqk29Ja=s0)**

This is the user profile page, it can be reached after you create an account, or when a shelter taps on a user's account. Users can edit their own profile to add a bio, change their picture, and also list what types of pets they are interested in. The profile lists the user's name, bio, age, as well as their location.

**Fig 7: Login Page (Zach)** 

**![](https://lh4.googleusercontent.com/_2ijIA8auP2BIPZ2HRvsal2pHQVXLU51eADDj6f-aBS07YP-x55DJLX5fCJE8ncRF324RpfM0KoixEI4_MN1wCuVvbhusd2rX-eDH_NICt7xFhA5PtFacXXu9KARwTWK3snbX2DZ=s0)**

The first page when you open the app is the logic screen. It can link you to the forgotten password page and the account creation page. Once logged in, this page will redirect you to the main pet swiping page of the app. 

**Fig 8: Settings Page (Ian Johnson)** 

![](https://lh6.googleusercontent.com/6zLaZrmsEz-zQkqCM2XQFSzxxNeCJkXLT5wgRE0m2CUPF3hc6qwEq9n-q__T_dsULJFVju0hx02pQ-nmh5vpGU6P5kuEkIMsnRg-xEeERid71hZqqfLWUE6I2Cc2pbgMRYnId7dU=s0)

This settings screen is accessed by clicking on the settings icon visible in the Actor’s profile page. To go back, clicking the back button will take the Actor back to their profile page. In the settings Page, an actor can change settings on their account. They can Change their Email address, by typing in their email and password to verify, and click the button. To change username and password is the same process, using their password to verify the Actor. The Actor can also disable Location data used in the app using the checkbox. Finally an Actor can delete their account from the system.