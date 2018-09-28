Welcome to the YuGiOh-Card-Collector wiki!
IDE: Sublime for web programming
The website we will be building will be a card collector website for the card game Yu-Gi-Oh. The reason we are making a website instead of an Android app is that we want as many people as possible to use this site and not just limit it to an android app. 

Features: Some feature we want for the base website is to have user login ins, a full display of series one of Yu-Gi-Oh cards, the Trunk will be a place where it holds all user cards. The decks section will be an area where the user can make decks with cards that they have and want. The desired cards section will hold the list of cards that the user wants to own in the future. We want the user to have access to all the cards in the game and be able to add them to their trunk, decks, and desired card list. 

When the user goes to look at all cards he can see which he already owns and how many copies.
In the Trunk and desired cards, the user can see the number of copies of cards he owns/wants.
The user can type in card name to search for a card and not just have to scroll through all the cards.
Be able to sort the cards based off of the type of card, type of monster, Attribute type, stars.
Deck restriction based off of Yu-Gi-Oh Deck rules.
Trunk should have the ability to have the user pick their cards and get as detailed as they want with its cards specification (I.E. series its from, the rarity of the card, alternate art, card condition) 

<h1>
<a id="user-content-studygroup---csci-150-fall-2017-project" class="anchor" href="#studygroup---csci-150-fall-2017-project" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
Fall 2018: Yu-Gi-Oh! Card Collector Project
</h1>

<p>
<a href="#intro">1. Introduction</a>
<br>
<a href="#description">2. Description</a>
<br>
<a href="#requirements">3. Requirements</a>

&nbsp;&nbsp; 
<a href="#ui-req">3.1 UI Requirements</a>

&nbsp;&nbsp; 
<a href="#functional-req">3.2 Functional Requirements</a>

&nbsp;&nbsp; 
<a href="#nonfunctional-req">3.3 Non-Functional Requirements</a>

<a href="#prioritization">4. Prioritization</a>
<br>
<a href="#diagrams">5. Diagrams</a>
</p>


<h2>
<a id="user-content-1-introduction" class="anchor" href="#1-introduction" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a><a name="user-content-intro"></a>1. Introduction</h2>

<h3>
<a id="user-content-11-purpose" class="anchor" href="#11-purpose" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.1 Purpose</h3>

<p>The purpose of the YuGiOh card collector is for people who collect cards can log their own cards into a database online where they can open anywhere there is an internet connection. The user will be able to have a virtual trunk of their cards, view all cards from the online database, be able to make decks, and have a desired list of YuGiOh cards to eventually collect.</p>

<h3>
<a id="user-content-12-scope" class="anchor" href="#12-scope" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.2 Scope</h3>

<p>The YuGiOh Card collector is made for collectors of all kinds. You can be a casual player or a hardcore enters tournaments player and you will still be able to use this website to log your cards in. We want to help the collectors and players keep track of their cards whether they are home and do not want to take all their cards out or if they are on vacations and what to build some decks on their downtime. They no longer have to lug around every single card they have, they will just need a WiFi connection.   Users will have access to the all cards database and then each has their own personal trunk, deck lists, and desired card lists. </p>

<h3>
<a id="user-content-13-overview" class="anchor" href="#13-overview" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.3 Overview</h3>

<p>This wiki first covers an in-depth description of the aspects of the project's scope. Sections are broken down to better show the purpose and concept behind the application. In the next section specific design, functional, and performance requirements are presented. These requirements are given with dependencies in mind. This section serves as a reference for the developers to follow during development. Finally, a breakdown of feature priorities is given. This provides the expected flow of the development and testing phases. </p>

<h2>
<a id="user-content-2-description" class="anchor" href="#2-description" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a><a name="user-content-description"></a>2. Description</h2>

<h3>
<a id="user-content-21-product-components" class="anchor" href="#21-product-components" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2.1 Product Components</h3>

<p>
<img src="https://camo.githubusercontent.com/a884ab1ac99cfbf3d7ee5cfe0953f7af19f217a9/68747470733a2f2f692e696d6775722e636f6d2f317a437154574f2e706e67" alt="" data-canonical-src="https://i.imgur.com/1zCqTWO.png"> </p>

<p> 
<strong>2.1.1 The Client </strong>
<br>

The client is the user interactive interface. It is where the user will be able to view the cards that the user owns, make a deck of cards with the cards that the user owns, have the ability to select cards the user wishes to acquire, and view all other cards that have been released. (currently only with the original set of cards)
</p>

<p> 
<strong>2.1.2 The Server</strong>
<br>

The components betweeen clients and the databaase are intermediary. The software will be responsible for processing all requests sent by the user... (can add more).
</p>

<p> 
<strong>2.1.3 The Database</strong>
<br>

The database will store all information necessary, storing account information, card information, decks built by the user, and cards the user wants. The database will hold real-time information about the user's information, and (more as we learn about database).
</p>

<p>Example of database of cards</p>

<table>
<thead>
<tr>
<th>Card Name</th>
<th>Attack</th>
<th>Damage</th>
<th>image name</th>
</tr>
</thead>
<tbody>
<tr>
<td>Dark Magician</td>
<td>69</td>
<td>96</td>
<td>magician1.jpg</td>
</tr>
<tr>
<td>Blue Eyes White Dragon</td>
<td>690</td>
<td>690000</td>
<td>dragon1.jpg</td>
</tr>
</tbody>
</table>

<p>Example of database of users</p>
<table>
<thead>
<tr>
<th>Username</th>
<th>Pass</th>
<th>Email</th>
<th>Cards in Trunk</th>
<th>Cards in deck</th>
</tr>
</thead>
<tbody>
<tr>
<td>Testuser1</td>
<td>testpass</td>
<td>example<i></i>@email.com</td>
<td>list of cards in trunk</td>
<td>list of cards in deck</td>
</tr>
<tr>
<td>Usertest2</td>
<td>pass123</td>
<td>another<i></i>@example.com</td>
<td>list of cards in trunk</td>
<td>list of cards in deck</td>
</tr>
</tbody>
</table>

<h3>
<a id="user-content-22-users" class="anchor" href="#22-users" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2.2 Users
</h3>

<p>
The project has one type of user. The project will be web-based and will be accessible from all devices. The reason for our choice for going with a web-based project is because we want to have as many users to be able to access it no matter the device they have, which means a wider audience for the project to collect data. (more information?)
</p>

<h2>
<a id="user-content-3-requirements" class="anchor" href="#3-requirements" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a name="user-content-requirements"></a>
3. Requirements
</h2>

<h3>
<a id="user-content-31-ui-requirements" class="anchor" href="#31-ui-requirements" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a name="user-content-ui-req"></a>
3.1 UI Requirements
</h3>

<p>View cards released, log-in, view trunk, view decks, make desired cards list, etc.</p>

<p><em>ID:</em> UIR1<br>
<strong>Main Webpage:</strong></p>
<blockquote>
<ul>
<li>
<em>Description:</em> Given that a user has opened the website, tabs for registered users and all cards released will be displayed.</li>
<li>
<em>Rationale:</em> In order for the user to see a UI.</li>
<li>
<em>Dependency:</em> None.</li>
</ul>
</blockquote>

<p><em>ID:</em> UIR2<br>
<strong>Login/Create/Recover Account:</strong></p>
<blockquote>
<blockquote>
<ul>
<li>
<em>Description:</em> Given that a main window has opened, the first page displayed by the window should be a page that allows a user to either log in, to create a new account, or to recover a username/password.</li>
<li>
<em>Rationale:</em> In order for the user to see how to log in or create an account.</li>
<li>
<em>Dependency:</em> UIR1</li>
</ul>
</blockquote>
</blockquote>

<h3>
<a id="user-content-32-functional-requirements" class="anchor" href="#32-functional-requirements" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a name="user-content-functional-req"></a>
3.2 Functional Requirements
</h3>

<p><em>ID:</em> FR1<br>
<strong>Finding website</strong></p>
<blockquote>
<ul>
<li>
<em>Description:</em> 
A user should be able to find the website</li>
<li>
<em>Rationale:</em> 
In order for a user to access Yu-Gi-Oh! card</li>
<li>
<em>Dependency:</em> None</li>
</ul>
</blockquote>

<p><em>ID:</em> FR2<br><strong>User Registration</strong></p>
<blockquote>
<blockquote>
<ul>
<li>
<em>Description:</em> 
Given that a user has gone to the website, then the user should be able to register through the client. The user must provide username, password, and email address.</li>
<li>
<em>Rationale:</em> 
In order for a user to register through the client.</li>
<li>
<em>Dependency:</em> FR1</li>
</ul>
</blockquote>
</blockquote>

<p><em>ID:</em> FR3<br>
<strong>User log-in</strong></p>
<blockquote>
<ul>
<li>
<em>Description:</em> 
A user should log-ing to the site to view their collection.</li>
<li>
<em>Rationale:</em> 
In order for a user to access Yu-Gi-Oh! card</li>
<li>
<em>Dependency:</em> FR2</li>
</ul>
</blockquote>

<p><em>ID:</em> FR4<br>
<strong>Retrieve password</strong></p>

<blockquote>
<ul>
<li>
<em>Description:</em> 
A user requesting their password information to recover their account.</li>
<li>
<em>Rationale:</em> 
In order for user to log-in to site</li>
<li>
<em>Dependency:</em> FR3</li>
</ul>
</blockquote>

<h3>
<a id="user-content-33-non-functional-requirements" class="anchor" href="#33-non-functional-requirements" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a name="user-content-nonfunctional-req"></a>
3.3 Non-Functional Requirements
</h3>

<p>
<strong>3.3.1 Responsive UI: </strong>
</p>
<blockquote>
<ul>
<li>
<em> Description: </em>
The wait time between interacting with the User Interface and receiving a response needs to be no more than 5 seconds for any action. Depending on the internet connection...
</li>
<li>
<em>Rational: </em>
In order for a fluid and enjoyable user experience.
</li>
</ul>
</blockquote>

<p>
<strong>3.3.2 Database security: </strong>
</p>
<blockquote>
<ul>
<li>
<em> Description: </em>
All networking functions needs to take no longer than 5 seconds and time out if 5 seconds is reached.
</li>
<li>
<em>Rational: </em>
In order to prevent infinite blocking of networking.
</li>
</ul>
</blockquote>

<p>
<strong>3.3.3 Server Compatibility: </strong>
</p>
<blockquote>
<ul>
<li>
<em> Description: </em>
All networking functions needs to take no longer than 5 seconds and time out if 5 seconds is reached.
</li>
<li>
<em>Rational: </em>
In order to prevent infinite blocking of networking.
</li>
</ul>
</blockquote>

<h2>
<a id="user-content-4-prioritization" class="anchor" href="#4-prioritization" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a name="user-content-prioritization"></a>
4. Prioritization
</h2>

<h3>
<a id="user-content-41-timeline-by-role" class="anchor" href="#41-timeline-by-role" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
4.1 Timeline by role
</h3>

<table>
<thread>
<tr>
<th> week </th>
<th> Back-end goal </th>
<th> Front-end goal </th>
</tr>
</thread>

<tbody>
<tr>
<td> 1 </td>
<td> back-end goal of week 1</td>
<td> front-end of week 1 </td>
</tr>

<tr>
<td> 2 </td>
<td> back-end goal of week 2 </td>
<td> front-end of week 2 </td>
</tr>

<tr>
<td> 3 </td>
<td> back-end goal of week 3 </td>
<td> front-end of week 3 </td>
</tr>

<tr>
<td> 4 </td>
<td> back-end goal of week 4 </td>
<td> front-end of week 4 </td>
</tr>
</table>

<h2>
<a id="user-content-5-diagrams" class="anchor" href="#5-diagrams" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a name="user-content-diagrams"></a>
5. Diagrams
</h2>

<h3>
<a id="user-content-51-use-case" class="anchor" href="#51-use-case" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a name="user-content-activity"></a>
5.1 Use Case
</h3>

<p>
"link to use case diagram as image."
</p>

<h3>
<a id="user-content-52-activity" class="anchor" href="#52-activity" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a name="user-content-activity"></a>
5.2 Activity
</h3>

<p>
"link to activity diagram as image."
</p>