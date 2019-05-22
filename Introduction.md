<a name='gargantua'></a>
## What is Gargantua?

Gargantua is a fork of the php-login project [HUGE](https://github.com/panique/huge).

As HUGE has reached soft end of life, this is a community continuation of the project.  
Some new things to expect in Gargantua:

 - Full PHP 7.3+ support by default
    - HUGE was designed to be used with PHP 5.5 or newer. Unfortunately this limited the framework from using features new to PHP 7
 - Cleaner and explicit versioning
    - Did you know HUGE had versions? Most people didn't, it wasn't very clear
 - More features!
    - Optional Templating
    - Default actions
    - Markdown Support
    - OAuth Support

<a name='huge'></a>
## What is HUGE?

Just a simple user authentication solution inside a super-simple framework skeleton that works out-of-the-box
(and comes with an auto-installer), using the future-proof official bcrypt password hashing/salting implementation of 
PHP 5.5+, plus some nice features that will speed up the time from idea to first usable prototype application 
dramatically. Nothing more. This project has its focus on hardcore simplicity. Everything is as simple as possible, 
made for smaller projects, typical agency work and quick drafts. If you want to build massive corporate 
applications with all the features modern frameworks have, then have a look at [Laravel](http://laravel.com), 
[Symfony](http://symfony.com) or [Yii](http://www.yiiframework.com), but if you just want to quickly create something
that just works, then this script might be interesting for you.

HUGE's simple-as-possible architecture was inspired by several conference talks, slides and articles about huge 
applications that - surprisingly and intentionally - go back to the basics of programming, using procedural programming, 
static classes, extremely simple constructs, not-totally-DRY code etc. while keeping the code extremely readable 
([StackOverflow](http://www.dev-metal.com/architecture-stackoverflow/), Wikipedia, SoundCloud).

<a name='mvc'></a>
## What is MVC?

*Note: The definition of MVC outlined below is defined as it is implemented in Gargantua.*  
*Some or all of these points may not be true in other MVC systems*

**MVC** stands for **Model**, **View**, **Controller**.  
These are the 3 main components of an MVC system.

When a user makes a request, it is sent to a **Controller**, which has various **Actions** within it. An **Action** corresponding to the request made is then executed.

A **Controller** will render **Views** in order to display things to the user, and use **Models** in order to interact with the database.

 + **Controllers** group **Actions** of a common subject
 + **Models** group controls of a common data type
 + **Views** allow **Controllers** to build pages with a modular approach

### Example
The user makes a request to `mysite.com/login`.  
The **Controller** is `LoginController`. No **Action** was specified, therefore `LoginController`'s default action is used. In this case `index`.

`LoginController->index` checks if the user is logged in. If they are, it redirects them to `index/index`, otherwise it renders the **View** `login/index`.  
This displays a login form to the user.

The user fills out the login form with their username and password, and hits Log In.  
This makes a request to `mysite.com/login/login`, passing the login details via `POST` data.

`LoginController` has a `login` action, so `LoginController->login` is used.  
This function first uses the **Model** `UserModel` to interface with the user object in the database.  
`UserModel->getUserDataByUsername` will determine if a user with the given username exists, and return the user's information if they do.  
Included in this information, is the user's salted and hashed password. This is compared with the salted and hashed password given by the user and, if they match, the user is logged in and redirected to `index/index`

### Dos and Don'ts
When creating a **Controller**, think about what it **Controls**.  
The `LoginController` controls everything to do with Logins. Logging in users, handling forgotten passwords etc.  
The `RegisterController` controls everything to do with registering a new account, including handling email activation.

When creating a **Model**, think about what object it **Models**.  
The `UserModel` models a User. It handles the reading and writing of the `users` table in the database.  
The `NoteModel` models a Note. It handles creating, reading, updating, and deleting (CRUD) notes in the `notes` table in the database.

When creating a **View**, think about what it provides a **View** of.  
The `_templates/feedback.php` view provides a view of any set feedback messages.  
The `index/index.php` view provides a view of the homepage content.

#### Controllers don't touch the database!
A **Controller** should never directly access the database for any reason. This is the task of **Models**.

#### Models don't render views!
A **Model** should never render a **View**. The express and sole purpose of a **Model** is to provide access to a data model within the database

#### Views don't perform logic!
A **View** should never access any **Models** OR **Controllers**.  
The only purpose of a **View** is to render HTML. Any data it needs to do so should be fetched by the **Controller** and passed via the `$data` argument.

#### Actions aren't functions!
*Okay strictly speaking they are functions, but they are not to be treated as such*

**Actions** within a **Controller** should *only* be called by the **Application** when a corresponding request is made.  
If an **Action** needs to point the user to another **Action**, it should Redirect, not simply call the other action.