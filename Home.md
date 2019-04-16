Welcome to the XamarinProject wiki!

# Contact/Utility Xamarin Application
<br />

This project was part of a 3rd year module in GMIT. The aim was to build a cross platform application using C# shared code base along with the Xamarin framework and using visual studio 2017.

<br />

## NUGet Packages used in project

<br />

* SQLite - Developed by Frank A. Kruger local SQL database available to store objects.

<br />

* Xamarin Essentials - Developed by Microsoft to enable application access to native device features.

<br />

## Application Models

* Note.cs
* Contact.cs

<br />

## Application Views
* MainPage.xaml - xaml.cs - Provides links to Application Services

* AddNotesPage.xaml - xaml.cs - Adds a users Note and saves in SQLite Database

* NotesListPage.xaml - xaml.cs - List users Notes saved in SQLite database 

* AddContactsPage.xaml - xaml.cs - Adds a users Contact and saves in SQLite database

* ContactsListPage.xaml - xaml.cs - Lists users Contacts saved in SQLite database

* MapPage.xaml - xaml.cs - Provides option to get users location and open in Map using Xamarin Essentials package 

* SendEmailPage.xaml - xaml.cs - Provides option for user to compose an email and send using Xamarin Essentials package

<br />

## Database Models

* NoteDB - Provides all CRUD functionality for Notes SQLite database

* ContactDB - Provides all CRUD functionality for Contact SQLite database

<br />

## Application Flow Demo

* MainPage.xaml - xaml.cs

<br />

The Main Page of the application acts as an anchor page to all other parts of application through button links or through the apps toolbar.

<br />

![image not available](http://github.com/arronHealy/XamarinProject/tree/master/xamarinImages/MainPage.png)  