<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/walk-a-pal-high-resolution-logo-transparent.png" width = 200> 

## What is Walkapal?
Walkapal is an all-inclusive fitness and gaming-incentivized app. Walkapal makes fitness fun by allowing you to choose a pet of your choice, and care for it by going on walks! Users can earn coins from these walks, saving up for different items and backgrounds for their pet to customize their pet homescreen! Shop from a plethora of updated items, including new hats, backgrounds, toys, and even new tricks! Make fitness fun with walkapal!
 
## Who is Walkapal for? 
Walkapal is for kids and adults of all ages who are interested in fitness. It is especially for those who want to start working out, but have trouble getting motivated to get out the door! Walkapal solves this problem by offering incentives to walking by allowing users to care for and buy their pet new items and customize their experience. 

## How does it work?
(will add step by step pictures of each page of the app and how it all works on frontend) 
A full-stack diagram showing interactions among front end(s), backend
(including at least authentication and database, and cloud functions (if
any)), and any external web APIs that the app uses;
○ The database schema;
○ Screenshots of app screens and their supporting blocks. Complex blocks
are to have their own screenshot and subsection explaining them in
detail.

### Welcome Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/welcome.png" width = 300>

When the user first opens the app, they are presented with a welcome screen, in which they can click the Walkapal logo 
to be brought to the sign-in/sign-up screen. 

### Sign-in/Sign-Up Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/signup.png" width = 300>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/signin.png" width = 300>

#### Frontend:
 
The user is first presented with the sign-up screen, where they can enter their email and create a password in the corresponding text boxes. They can click the 'Enter' button to confirm this, and they will receive a notification saying to check their email for a confirmation email. Once they have confirmed their email, they can sign-in on the sign-in screen as a normal user. From this screen they can also return to the sign-in screen by clicking the 'Already have an account? Sign in!' button.  If they do already have an account, they can click sign-in button to be brought to the sign-in screen, in which they simply enter their email and password in the corresponding text labels, clicking the 'Enter' button to be brought to the homescreen if their information is confirmed. They can also reset their password with the 'Reset Password' button, which sends an email to the user to reset it. 

#### Blocks and Supporting Backend:

On the sign-in and sign-up screens, the Firebase sign in blocks add the user's email and password to the database. 
 

### Select Pet Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/choosePetScreen.png" width = 300>

This screen is only accessed for new users upon first signing up and successively signing in to the application. It allows the user to choose between 4 different pets of their choice, which the user can toggle by selecting each of the 4 corresponding '+' buttons. Once the user is happy with their pet selection, they select the 'Confirm!' button to proceed to the homescreen. 

### Homepage Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/homeScreen.png" width = 300>

#### Frontend: 
This is the home screen for Walkapal! From here, users can access all other features on the app via buttons, including the shops ('Shop'), pedometer ('Click to start workout!'), and water intake ('Water Intake') screens! Here, users can view their pet and most recent decorations, toys, apparel, and tricks they have bought. The current coins can be viewed at the top right, and the user also has the option to log out ('Log out!') from here if they choose.

#### Blocks and Supporting Backend: 


### Pedometer Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/pedometerScreen.png" width = 300>

#### Frontend: 
The pedometer screen allows users to start a workout by selecting the 'Start Walk' button. After walking for their preferred distance/time, they can select the 'End Walk' button. Completing the walk adds coins earned from the walk to the total coins you already have to be spent in the shop!
The user can also select the 'Back' button to return to the home screen. 

#### Blocks and Supporting Backend: 


### Shop Screen 
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/backgroundScreen.png" width = 100>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/hatsScreen.png" width = 100>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/toysScreen.png" width = 100>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/tricksScreen.png" width = 100>

#### Frontend: 
The shop screen includes all things the user can buy for their pet. There are 4 navigation buttons for each section of the shop: 'Backgrounds', 'Hats', 'Toys', and 'Tricks'.  Selecting any item will display the item, it's category, and the price at the bottom, with a 'Buy' button to purchase that specific item.  If the user has enough coins to buy, a message appears confirming the purchase, allowing the user to return to the home screen by pressing a 'Home' button. A corresponding fail message would appear if the user did not have enough coins to purchase the selected item. 

#### Blocks and Supporting Backend: 

### Water Intake Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/waterScreen.png" width = 300>

#### Frontend: 
The water intake screen allows users to track their water intake by toggling the number of cups of water they drank throughout the day.  There is a corresponding '+' and '-' button to toggle this, as well as a 'Back' button to return to the homescreen.  When the user has drank 5 cups of water, they gain an additional 5 coins, and the counter resets back to 0. 

#### Blocks and Supporting Backend: 



#### Frontend: 
#### Blocks and Supporting Backend: 
## Requirements to Contribute to Walkapal:

