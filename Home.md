Welcome to the YuGiOh-Card-Collector wiki!
IDE: Sublime for web programming
The website we will be building will be a card collector website for the card game Yu-Gi-Oh. The reason we are making a website instead of an Android app is because we want as many people as possible to use this site and not just limit it to an android app. 

Features: Some feature we want for the base website is to have user login ins, a full display of series one of Yu-Gi-Oh cards, the Trunk will be a place where it holds all user cards. The decks section will be an area where the user can make decks with cards that they have and want. The desired cards section will hold the list of cards that the user wants to own in the future. We want the user to have access to all the cards in the game and be able to add them to their trunk, decks, and desired card list. 

When the user goes to look at all cards he can see which he already owns and how many copies.
In the Trunk and desired cards the user can see the amount of copies of cards he owns/wants.
The user can type in card name to search for a card and not just have to scroll through all the cards.
Be able to sort the cards based off of type of card, type of monster, Attribute type, stars.
Deck restriction based off of Yu-Gi-Oh Deck rules.
Trunk should have the ability to have the user pick their cards and get as detailed as they want with its cards specification (I.E. series its from, rarity of the card, alternate art, card condition) 


<h2>
<a id="user-content-1-introduction" class="anchor" href="#1-introduction" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a><a name="user-content-intro"></a>1. Introduction</h2>

<h3>
<a id="user-content-11-purpose" class="anchor" href="#11-purpose" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.1 Purpose</h3>

<p>Purpose paragraph</p>

<h3>
<a id="user-content-12-scope" class="anchor" href="#12-scope" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.2 Scope</h3>

<p>Scope paragraph </p>

<h3>
<a id="user-content-13-overview" class="anchor" href="#13-overview" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.3 Overview</h3>

<p>Overview pargraph </p>

<h2>
<a id="user-content-2-description" class="anchor" href="#2-description" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a><a name="user-content-description"></a>2. Description</h2>

<h3>
<a id="user-content-21-product-components" class="anchor" href="#21-product-components" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2.1 Product Components</h3>

<p>Product Components paragraph </p>

<p> 
<strong>2.1.1 The Client </strong>
<br>
The client paragraph
</p>

<p> 
<strong>2.1.2 The Database</strong>
<br>
The database paragraph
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