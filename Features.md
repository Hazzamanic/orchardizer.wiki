# Orchardizer Features
A sadly small list of features you get when you install Orchardizer for Visual Studio

## CREATE MODULE

Create a module from visual studio.

![Image](http://i.imgur.com/tfCHHNE.png)

![Image](http://i.imgur.com/2rfN53l.png)

It builds it from a template, if you are running an older version of Orchard it will try to run the codegen command. 

## CREATE THEME

Allows you to create a theme from the UI. 

![Image](http://i.imgur.com/O5030UP.png)

![Image](http://i.imgur.com/Lu42jSp.png)

![Image](http://i.imgur.com/xyXtxs7.png)

You may say, what the hell is really the point, just use codegen. Well, I'm lazy. And I don't like the command line. That's basically it. The theme one gives you a few extra options, like a help file full of links to random docs and blog posts about theming in Orchard. I like to be reminded sometimes. And for the slackers at work to read, but they never do. Bastards.


## CREATE A PART

You can add a new "Scaffolded item":

![Image](http://i.imgur.com/hngTbjC.png)

I've managed to get that into a sub menu called Orchard now. (Yay?) Select that and you get...

![Image](http://i.imgur.com/eFpIxUS.png)

Tick some boxes, write down your fields, bish bash bosh, generates all your bits and bobs. You can select either: Record storage, infoset storage, or both. You can also select a migrations file to use from a cool drop down that crashes visual studio for a few seconds to populate itself. Totally worth it. So yeah, this just generates:
* Driver
* Handler
* Editor view
* Display view
* Placement (new file or an entry in the existing file, totally fucks up if your placement file is invalid)
* Migrations (if you choose to)

Cuts out a little bit of boilerplate stuff I guess. I used to use Piotr's awesome Codegen Extensions module but I don't think it has been updated to support the new infoset syntax. And god forbid taking the easy route and updating his module with that tiny change. No siree, we need a new motherfucking visual studio extension for that shit.

## CONTENT TYPE SETTINGS

Generate content type settings from the ui via the scaffolded item menu again

![Image](http://i.imgur.com/C5eDQDM.png)

Pretty simple, select the part you want to create settings for and write in your settings. Part dropdown is populated in some cool way that I cant remember that is probably prone to failing to find your parts so I may add a text box that lets you write in your part name manually, just in case... 


## GENERATE MIGRATIONS

Select a class, click Generate Migrations, and it'll pop up this window:

![Image](http://i.imgur.com/YPLpCMJ.png)

Choose the class you want to generate migrations for and pick a migrations class/create a new one, then you get this screen:

![Image](http://i.imgur.com/H3jXdrA.png)

This finds all the properties and displays them in this grid that you can then customize. It tries to be smart by deselecting things that probably are not going to go into the database, like lists. And it will try to anticipate when you are referencing another model and add the nhibernate mapping syntax (eg. SecondModel_Id). Show details offers a few more customizations, letting you make it nullable or not null and selecting a default value. It then generates the migrations from these. Sometimes. As you can imagine, it's a bit retarded and flaky. 


## Miscellaneous

So, yeah, if you've reached this far and gone, what a dick, just use the bloody orchard command line and stop fucking around, then I have good news for you.

![Image](http://i.imgur.com/0Ot4lE0.png)

Right click your Orchard solution and you can open the Orchard command interface!

You may also notice the "build precompiled" command there. This pretty much does what it says on the tin, runs the "build precompiled" command. For those of us who hate the command line so much that just seeing it makes us want to cry