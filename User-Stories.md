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


### To-Do List
#### Create Task
* As a user managing my daily tasks, I want to add a new task to my To-Do list.
    * When I'm on the To-Do List page:
        * I can add a new task with a title, description, due date, and priority.
        * So that I can stay organized and prioritize my activities.

#### Read Task
* As a user, I want to view my existing tasks along with their due dates and priorities.
    * When I'm on the To-Do List page:
        * I can see a list of my tasks, each displaying its due date and priority.
        * So that I can plan my day efficiently.

#### Update Task
* As a user, I want to edit the details of an existing task.
    * When I'm on the To-Do List page:
        * I can modify the title, description, due date, or priority of an existing task.
        * So that I can adapt to changes or refine task details.

#### Delete Task
* As a user, I want to delete a task that is no longer relevant.
    * When I'm on the To-Do List page:
        * I can remove an existing task from my list.
        * So that I can keep my task list focused on current priorities.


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

### Increment Buttons
#### Update Habit Completion
* As a user managing my habits, I want a quick way to update habit completions.
    * When I'm on the Habit Tracking page:
        * I can use the "+" button to increment the completion count of a habit.
        * I can use the "-" button to decrement the completion count if I made a mistake.
        * So that I can easily update my progress without navigating to a separate edit page.