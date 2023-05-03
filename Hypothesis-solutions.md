# The Problem
Tracking your every day expenses is a complicated and stressful procedure. As today, the main user flow involves
* Pay
* Take out your phone
* Open the app (generally a login is required)
* Click a "+" or "add" button
  * Decide a category
  * Write an amount
  * Add a description
* Confirm

AAA Budgeting want to reduce this operations list down to:
* Pay
* Take out your phone
* Open the app
* Click the "add" button
* That's it! The app would recognise (wherever possible) the amount and category of the expense / gain.

## Hyphotesis (brainstorming)
The perfect budget tracker system should have this features, in our mind:
* Camera-based recognition
* Integration with mobile voice assistant
* Exposition of APIs to ease integration with other systems
* Text based "classic mode"
* Integration with banks and payment systems to automatically keep track of assets

## Features and Nice To Have
Apart from the already defined main user flow and core features, a budget app should have

### Expenses history
The application should offer easy access to the list of expenses done over a time period, and should offer the user the option to *customise* the time period (whether the user wants to keep track of holiday expenses or weekend expenses). 

### Expenses at a glance
The system should offer a way to group and analyse the expenses, both by graphical ways (as graphs) or text-based interfaces (as summaries). 

### Export
All application data, transaction, summaries etc should be exportable in various formats.

### Notifications
The app (based on the user input) should send notification to the user as they please: a recurrent summary notification (weekly/monthly) or a notification when a certain "expense limit" is reached, or when a paycheck is received.

### Recurring expenses
Every budget app should offer the option to specify a recurrent expense (as a subscription or rent). Moreover, the system should be able to *recognise* recurring expenses and signal them to the user.

### Budget caps
The app should offer the user the option to specify for each category / time period a *budget cap* to not be surpassed, and notify the user accordingly.