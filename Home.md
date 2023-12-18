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

<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/signupBlocks.png" width = 300>
On the sign-up screen, the user's password is compared to their confirm password inputs to ensure they match. The user's sign-up information is initialized in the firebase with an associated email and password.  

<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/signinBlocks.png" width = 300>
On the sign-in screen, the user's sign-in information is confirmed in the firebase with an associated email and password, ensuring the email is verified.  The 'Reset Password' button calls the 'firebase reset password' block which sends a password reset link to the user's email. 
Note that this screen also initializes email and password variables. 

### Select Pet Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/choosePetScreen.png" width = 300>

#### Frontend:
This screen is only accessed for new users upon first signing up and successively signing in to the application. It allows the user to choose between 4 different pets of their choice, which the user can toggle by selecting each of the 4 corresponding '+' buttons. Once the user is happy with their pet selection, they select the 'Confirm!' button to proceed to the homescreen. 

#### Blocks and Supporting Backend:
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/choosePetBlocks.png" width = 300>
These blocks initialize the dog variable as 1, so if they never end up looking through the dogs and just hit the confirm button, then they get dog 1. If the user clicks on dog 1, it sets the dog variable to 1, if they click on dog 2 set the dog variable to 2, if they click on dog 3 set the dog variable to 3, etc. The purpose of this is to ensure that the last button they click on will be the number of the dog variable. 

### Homepage/Profile Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/homeScreen.png" width = 300>

#### Frontend: 
This is the home screen for Walkapal! From here, users can access all other features on the app via buttons, including the shops ('Shop'), pedometer ('Click to start workout!'), and water intake ('Water Intake') screens! Here, users can view their pet and most recent decorations, toys, apparel, and tricks they have bought. The current coins can be viewed at the top right, and the user also has the option to log out ('Log out!') from here if they choose.

#### Blocks and Supporting Backend: 
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/profilebackgroundblocks.png" width = 300>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/profileSetPicsBlock.png" width = 300>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/profilepicsetupblocks.png
" width = 300>
##### setBackground function
The setBackground function is comprised of 4 if statements for each of the four corresponding background variables. Only one can be true at a time given the way the shop works. If B1 is true,  meaning the user bought the beach background, then the background of the profile screen is set to the beach picture. This is repeated for all of the other background variables. If none of them are true, nothing happens, so the background will just stay the plain blue color.
##### setToys function
setToys utilizes all 4 images of the toys uploaded directly on the profile screen but set as not visible. This function checks each toy variable, and if one is true, the corresponding picture is made true. Note that with this function unlike the backgrounds and hats, all of them can be true at the same time, meaning the user can buy multiple toys and see them all be visible. 
##### setPic function
Note that not all blocks are visible in this screen for setting each picture, but the rest of this block utilizes the same logic 4 times. It starts by figuring out which puppy they picked when they first signed up, then checks to see if the user owns a hat, by checking the true/fase field in the database. Note that the hats work like the backgrounds in that only one can be true at a time (true meaning the user has bought the item). If the pet2 variable is true and hats/brown is true, then the pet picture on the profile screen is set to the picture of dog two in the brown hat.  If pet2 variable is true and hats/blue is true, then the pet picture on the profile screen is set to the picture of dog two in the blue hat. If you go through all of the hat variables and none of them were true, then you just set the picture to the dog. In other words, if pet2 was true, but all four hat variables were false, then you just use the picture of the dog two with no hat. 
#### Profile Screen Opening 
When the profile screen opens, the three functions described above are called (setBackground, setToys, setPic) to set up all of the pictures. Speak is also handled in this block, as there is only one trick in the shop. The speak button on the profile screen is not visible, but if the speak variable becomes true, it is made visible. 


### Pedometer Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/pedometerScreen.png" width = 300>

#### Frontend: 
The pedometer screen allows users to start a workout by selecting the 'Start Walk' button. After walking for their preferred distance/time, they can select the 'End Walk' button. Completing the walk adds coins earned from the walk to the total coins you already have to be spent in the shop!
The user can also select the 'Back' button to return to the home screen. 

#### Blocks and Supporting Backend: 
##### Start Button, End Button, Pedometer Open, and Variable Initialization
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/pedometerstartendBlocks.png" width = 300>
Note that we had to implement a mutex here because the accelerometer changes condition happens constantly throughout the walk, leading to numerous simultaneous calls of the code in the when statement. This will be described in further detail below. The start is simple: When you click the start button, make it not visible, make group 6 visible which are the decoration pictures of a runner, make the 'end walk' button visible, change the text to tell the user they started the walk, set the app variable 'track' to true (this is the variable that we use to keep track of when the user is on a walk so it stays true until end button is clicked), and then set up our lock control and accelerometer. 
The opposite occurs for end button: Make the start button visible again, turn off group 6 visibility, change the text to tell user's walk is done, and make the track variable false.
When the pedometer screen opens, just change the text box to display the current coin count.

##### Accelerometer
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/pedometeraccelerometerblocks.png" width = 300>
When the accelerometer changes, first check if track is true (meaning the user is actively tracking a walk). Next, check if the lock variable is unlocked. Note that the lock control just makes sure users only get coins every 120 seconds they walk. If there was no lock variable, then the accelerometer block would get called every second, resulting in users getting too many coins.
If the lock is unlocked, then we check which direction (x, y, or z-axis) the user is walking the fastest in. For example, the first if statement is y is less than x and z is less than x. In other words, if they are going fastest in the x direction, then set the score variable equal to that speed. This logic repeats to see if they are going fastest in the y or z axis. We then check to make sure they are not going faster than 3 m/s, because that is over 6 mph. This ensures that user's aren't cheating by using a bike, car, or other transportation. If they are not going faster than 3 m/s, then it adds their speed to the coins variable. The corresponding label is updated so they can see their new coin value. Note that the lock control works as it looks, as long as track is true (so again they are actively walking), wait 120 seconds, unlock the lock variable, give it one second, and then relock it. 

### Shop Screen 
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/backgroundScreen.png" width = 100>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/hatsScreen.png" width = 100>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/toysScreen.png" width = 100>
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/tricksScreen.png" width = 100>

#### Frontend: 
The shop screen includes all things the user can buy for their pet. There are 4 navigation buttons for each section of the shop: 'Backgrounds', 'Hats', 'Toys', and 'Tricks'.  Selecting any item will display the item, it's category, and the price at the bottom, with a 'Buy' button to purchase that specific item.  If the user has enough coins to buy, a message appears confirming the purchase, allowing the user to return to the home screen by pressing a 'Home' button. A corresponding fail message would appear if the user did not have enough coins to purchase the selected item. 

#### Blocks and Supporting Backend: 

<img src = "" width = 300>


### Water Intake Screen
<img src = "https://github.com/tanyavm7/walk_a_pal/blob/main/Walkapal%20Assets/waterScreen.png" width = 300>

#### Frontend: 
The water intake screen allows users to track their water intake by toggling the number of cups of water they drank throughout the day.  There is a corresponding '+' and '-' button to toggle this, as well as a 'Back' button to return to the homescreen.  When the user has drank 5 cups of water, they gain an additional 5 coins, and the counter resets back to 0. 

#### Blocks and Supporting Backend: 
<img src = "" width = 300>


#### Frontend: 
#### Blocks and Supporting Backend: 
## Requirements to Contribute to Walkapal:

