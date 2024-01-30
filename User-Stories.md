# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` modal to allow me to visit the site as a guest without signing up.
  * When I'm on the `/login` modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Toasts.
      * So that I can easily log out to keep my information secure


## FULL CRUD:

### Habit Tracking

#### Create Habit
* As a user striving to build positive habits, I want to be able to create a new habit.
    * When I'm on the Habit Tracking page:
        * I can add a new habit, specifying its name, description, and preferred frequency.
        * So that I can cultivate positive behaviors and monitor my progress over time.

#### Read Habit
* As a user, I want to view my existing habits and their completion status.
    * When I'm on the Habit Tracking page:
        * I can see a list of my habits and their current completion status.
        * So that I can track my progress and stay motivated.

#### Update Habit
* As a user, I want to update the details of an existing habit.
    * When I'm on the Habit Tracking page:
        * I can edit the name, description, or frequency of an existing habit.
        * So that I can adjust my habits based on changing preferences or goals.

#### Delete Habit
* As a user, I want to delete a habit that is no longer relevant or needed.
    * When I'm on the Habit Tracking page:
        * I can delete an existing habit.
        * So that I can declutter my habit list and focus on more relevant goals.


### Quests

#### Create Quest
* As a user seeking collaborative challenges, I want to create a new quest.
    * When I'm on the Quests page:
        * I can create a new quest, specifying its name, description, and associated tasks.
        * So that I can collaborate with others to achieve shared goals and earn rewards.

#### Read Quest
* As a user, I want to view existing quests and their progress.
    * When I'm on the Quests page:
        * I can see a list of available quests and their current completion status.
        * So that I can choose quests that align with my interests and goals.

#### Update Quest
* As a user, I want to update the details of an existing quest.
    * When I'm on the Quests page:
        * I can edit the name, description, or associated tasks of an existing quest.
        * So that I can adapt the quest details based on group preferences.

#### Delete Quest
* As a user, I want to delete a quest that is no longer relevant.
    * When I'm on the Quests page:
        * I can delete an existing quest.
        * So that I can manage my quest list and focus on current collaborative efforts.


### Rewards
#### Create Reward
* As a user seeking incentives for my achievements, I want to redeem a reward from the Rewards Shop.
    * When I'm on the Rewards page:
        * I can select an available reward and redeem it by spending my earned points or virtual currency.
        * So that I can enjoy the benefits associated with the reward.

#### Read Reward
* As a user interested in my rewards, I want to view a list of available rewards and those I have acquired.
    * When I'm on the Rewards page:
        * I can see a comprehensive list of available rewards in the Rewards Shop and a separate list of rewards I've acquired.
        * So that I can explore new incentives and keep track of my accomplishments.

#### Update Reward
* As a user personalizing my rewards, I want to update the name, description, or other attributes of a reward I've acquired.
    * When I'm on the Rewards page:
        * I can modify the details of a reward I've acquired, such as its name or description.
        * So that I can tailor my rewards to better suit my preferences or current goals.

#### Delete Reward
* As a user managing my rewards, I want to remove a reward from my inventory.
    * When I'm on the Rewards page:
        * I can delete an acquired reward that is no longer relevant or desired.
        * So that I can keep my rewards organized and focused on items I find valuable.


### Parties/Groups
#### Create Party/Group
* As a user wanting social interaction, I want to create a new party or group.
    * When I'm on the Groups/Parties page:
        * I can create a new party or group, specifying its name and description.
        * So that I can collaborate with others and enhance social engagement.

#### Read Party/Group
* As a user, I want to view existing parties or groups and their members.
    * When I'm on the Groups/Parties page:
        * I can see a list of available parties or groups and their current members.
        * So that I can join or participate in communities that match my interests.

#### Update Party/Group
* As a user, I want to update the details of an existing party or group.
    * When I'm on the Groups/Parties page:
        * I can edit the name or description of an existing party or group.
        * So that I can refine the group details based on community preferences.

#### Delete Party/Group
* As a user, I want to delete a party or group that is no longer relevant.
    * When I'm on the Groups/Parties page:
        * I can delete an existing party or group.
        * So that I can manage my group affiliations and focus on relevant communities.

## PARTIAL CRUD

### Statistical Analytics
#### View Analytics
* As a user interested in data-driven insights, I want to view statistical analytics.
    * When I'm on the Statistical Analytics page:
        * I can view graphs and charts illustrating my completion rates over time.
        * I can customize the time range for which I want to view statistics.
        * So that I can analyze my habits and tasks, identify patterns, and make informed adjustments.



### Avatar

#### Create Avatar
* As a user seeking personalization, I want to create a unique avatar for my profile.
    * When I'm on the Avatar page:
        * I can select and customize different avatar elements, such as head, body, legs, and accessories.
        * So that I can represent myself uniquely within the application.

#### Choose Avatar Elements
* As a user customizing my avatar, I want to choose from a variety of pre-defined avatar elements.
    * When I'm on the Avatar page:
        * I can browse and select from a diverse set of pre-defined options for my avatar's accessories.
        * So that I can easily personalize my avatar with elements that match my preferences.

#### Purchase Special Avatar Elements
* As a user aiming to enhance my avatar, I want to purchase special avatar elements as rewards.
    * When I'm on the Avatar page:
        * I can explore and acquire unique or premium avatar elements by spending my earned points or virtual currency.
        * So that I can showcase special achievements or features through my avatar.

#### Preview Avatar Element
* As a user considering avatar customization, I want to preview how an avatar element will look before making a purchase or selection.
    * When I'm on the Avatar page:
        * I can preview the appearance of an avatar element on my avatar before finalizing my choice.
        * So that I can make informed decisions about the customization of my avatar.

#### See Party Members' Avatars
* As a user engaging with my party, I want to see the avatars of other party members in the Parties section.
    * When I'm on the Parties page:
        * I can view the avatars of other party members.
        * So that I can visually connect with and recognize my party members within the community.
