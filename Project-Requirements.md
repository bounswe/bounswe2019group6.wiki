# Glossary
* **Annotation**: A note by way of explanation or comment added to a text, diagram or image.
* **Basic User**: The user who has capabilities of guest user and is capable of accessing basic functionalities of the platform. Authentication is required.
* **Events**: The news about economics.
* **Guest**: The user who is able to view the price of a trading equipment and read user comments about trading equipment. No Authentication is required.
* **History**: Users' actions about articles, events, tradings/investments such as commenting, rating, selling stocks, following a user.
* **Portfolio**: Grouping of financial assets such as stocks, bonds, commodities, currencies and cash equivalents, as well as their fund counterparts, including mutual, exchange-traded and closed funds.
* **Prediction**: The predicted states about trading equipment in the future.
* **Profile**: A visual display of personal data associated with a specific user.
* **Significance Levels**: The importance of events.
* **Semantic Search**: Find semantically similar users and trading equipment based on the context information provided in the semantic tags.
* **Strong Password**: Consists of at least six characters (and the more characters, the stronger the password) that are a combination of letters, numbers and symbols.
* **Trading Equipment**: Trading equipment is defined as trade indices, stocks, ETFs, commodities, currencies,
funds, bonds, and cryptocurrencies.
* **Traders Platform**: Traders platform lets people follow and trade indices, stocks, ETFs, commodities, currencies, funds, bonds, and cryptocurrencies.
* **Trader**: The user who has capabilities of basic user and is capable of trading/investing in any trading equipment. Authentication is required.
* **User**: A person who is capable of interacting with system via an interface.

***

# Requirements
## 1.Functional Requirements
<ul>
<details>
<summary>
<strong>1.1 User Requirements</strong></summary>

* **1.1.1. Guests**
    * Guests shall only view the price of trading equipment.
    * Guests shall browse economical articles, trading equipment and read comments about them.
* **1.1.2. Login & Registration**
    * Users shall be able to create an account by providing his/her username, e-mail and password.
    * Registered users shall be able to login to the application by providing his/her username or email and password.
    * Users should be able to sign up via Google account.
    * Already signed users should be able to sign in via Google account.
* **1.1.3. 
</details>




* Users shall be able to sign up by providing name, surname, e-mail address, a valid password, identity number and specifying their location via Google Maps.
  * Users should be able to sing up by Google account.
  * Already signed users shall be able to sign in by specifying their e-mail address and password.
  * Already signed users should be able to sign in via Google account. 
  * Users shall be able to be either basic user or trader.
  * Basic users shall be able to upgrade their account to trader whenever they wish.
  * Users shall be able to follow other users and trading equipment
  * Users shall be able to have either a public profile or a private profile.
  * Users who wishes to follow another user with private profile shall wait until follow request is accepted
  * Users shall be able to share ideas by article, comment and rate ideas of other users, and comment about trading equipment
  * Users shall be able to make predictions about trading equipment and their prediction success rate shall be visible in their profile whether it is public or private profile.
  * Users shall be able to set alerts in order to follow other users or trading equipment
  * Users shall have at least one portfolio
  * Users shall be able to rename their portfolio and add any trading equipment they want to their portfolio
* **1.1.1 Features specific to Trader user**
  * Trader users shall be able to trade/invest trading equipment
  * Trader users shall have "My Investments" section
  * Trader users shall be able to make a buy/sell order for a specified rate, and set stop/loss limits.
  * Trader users shall provide their international bank account number(IBAN) in order to trade/invest

* **1.2 System Features**
  * System shall notify users in accordance with their alerts
  * System shall support searching for users and trading equipment
  * System shall support different type of searching criteria
  * System shall support semantic search based on the context of information
  * System shall support location-based search (be able to filter users based on city or district)
  * System shall provide an "Events" section in which there are economic articles, news
  * System shall assign different significance levels for economic events
  * System shall include a recommendation system for the users based on their histories.
  * The system shall provide predictions about trading equipment.
## 2.Non-functional Requirements
* **2.1 Security**
  * System shall respect and consider the personal information issues
  * System shall be invulnerable against potential SQL injection, XSS attacks and DDOS attacks.
  * System shall force users to use strong passwords.
  * System shall protect users' information included their password in secure way and place.
  * System shall backup periodically.
* **2.2 Availability and Accessibility**
  * The system shall have a native web and native mobile client.
  * The system shall be deployable on a remote and manually configurable server.
  * The website and the mobile application shall be available in English.
  * The system shall support UTF-8(Unicode) charset.
* **2.3 Annotation**
  * System shall support W3C Web Annotation Data Model and follow W3C Web Annotation Protocol so that the contents can be annotated by users
  * System shall follow the standards introduced by the W3C

## Questions
* What is the content of commodities?
* How shall the system make prediction?
* What is the requirements for being trader? 
* Is the project a real application that you can trade in real or just a fantasy world?
* How can a requirement can be classified as user or system requirements
* Is there any standard criteria search for or should we support different search? Like did you mean 
* What are the trading equipment functionalities?
* What is a portfolio?
* What is the content of economic events and who prioritize them according to their significance?
* Should there be any requirement that he followed user should accept the follow request 
* Is recommendation system is obligatory or just an asset?
* Should the system send notifications about different situations?