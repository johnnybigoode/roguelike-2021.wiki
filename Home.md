At what point we start to write what we are doing?

IDK

But I'm doing this as I go now and think about the solution later. 
As I approached the end of the http://rogueliketutorials.com/tutorials/tcod/v2/, aka tcod-Python-rogueliketutorials, I realized that I barely interacted with other users on reddit or even got near Discord. I think Cogmind's creator said in a video how the social aspect of it is as important to be sucesful, but fuck that, I just wanna have fun and do something without thinking about the end results because my anxieties have anxieties. 

If you ended the tutorial, or felt lost midway the tutorial, this is for you. 

The tutorial reminded me how fun it is to learn new things without having too much focus, kinda like math exercises or something. I literally copyed every single line of code until I got bored of copying and copy pasted a little bit here and there. Obviously this generated problems, errors, bugs and other things, which would lead me to diving into the code again to understand what was going on. 

This is a fundamental skill for a programmer and it's really nice when you managed to make these links on your one, but you need to push throught the point where you don't exactly understand to get to the point that you will understand, and the tcod-tutorial is that. 

It is forcing a paradigm shift into your head that will take a while to click. 

To me this happened after Entity Component System Overview in 7 Minutes - https://www.youtube.com/watch?v=2rW7ALyHaas, IRDC US 2015 - Brian Bucklew, Data-Driven Engines of Qud and Sproggiwood - https://www.youtube.com/watch?v=U03XXzcThGU, Overwatch Gameplay Architecture and Netcode - https://www.youtube.com/watch?v=W3aieHjyNvw

And what clicked is that I'm not smart at all, and I need much more hand holding than what I imagined because this is a new Design Pattern that spins what is so fundamental to OOP that it seems to not only tackle the same problems OOP, but it solves those sames problem in a different manner, while leaving enough space to bring in patterns. 

What I realized is that I didn't know exactly where the systems in this code are, and while even if the system thing is not used in this context, I would like to understand what is doing what the system does. Python is the same as other languages (Java is :heart:) when things are being inherited.

I'm literally too dumb to understand what I just wrote, now what?

Let's write the whole documentation for everything that was just taught. Which will require other knowledges about other things I don't know how to do in Python.

#This is the part where I start doing the stuff to actually document the code. 

Step number one is to understand how docs work in Python. The video version of this came in the form of PyDoc - A Celebration of Documentation - https://youtu.be/URBSvqib0xw, it has a nice flat corporate tone with some straight face sarcasm with on point jokes. If you rather read, you can try https://docs.python.org/3/library/pydoc.html. 

The deeper understanding came with 4.7.7. Documentation Strings - https://docs.python.org/3/tutorial/controlflow.html#documentation-strings and with PEP 257 -- Docstring Conventions https://www.python.org/dev/peps/pep-0257/

But I want pretty docs like https://docs.readthedocs.io/en/stable/intro/getting-started-with-sphinx.html which led me to Getting Started with Sphinx. Sadly the tutorials where a little hard as they expected me to start from scratch folders, and I wanted something more JavaDoc because I :heart Java and Java is :heart:.

Step number two is to stop thinking Java and being a roman in Rome. So go ahead and install Sphinx https://www.sphinx-doc.org/en/master/usage/installation.html which in my particular case was a simple conda install sphinx

I'm really not caring about Sphinx will pretty render the docs, I just want a simple way to write code documentation and later think about that. 

In your VS Code of choice you'd pick something like Python Docstring Generator https://marketplace.visualstudio.com/items?itemName=njpwerner.autodocstring as a extension. Go to the settings search for autodocstring and change it to sphinx. 

They have a nice gif to show how it works, just write """ and VS Code will auto complete with a template for you. 

Let's document our first file then, I'll start with color.py because it has no classes nor functions, all we need is a summary! If you're like me and love to write, it's the time where you'll write long descriptive definitions that even a 5 year-old could understand. 

"""
This defines the colors used by the system. 
Currently it has some weird info as we have colors defined by their names. 
And colors define by their function. 
"""

And I notice I already did something beyond just the documentation, but was to infuse the code with my own observations. This obviously shouldn't be pushed to git since that's not the point, but I would add to my todo list to check this out. So let's just be descriptive about what we see:

	"""
	This defines the colors used by the system. 
	Colors can defined by their names as in red or white or by their function as in 'player_die', 'bar_empty', both like 'menu_text'. 
	"""

Now to check for coverage, I'll do a quick 'pip install docstr-coverage' because they seem legit at https://github.com/HunterMcGushion/docstr_coverage and execute against my color.py file:

docstr-coverage .\color.py
Overall statistics:
Needed: 1  -  Found: 1  -  Missing: 0
Total coverage: 100.0%  -  Grade: AMAZING! Your docstrings are truly a wonder to behold!

Shablam. One comment done and more than 300 to go!

Now some more on entity

    """This is a thing that exists in our gameworld
    Using the Entity Component System model, an entity should be data
    Behavior should not be part of the entity itself, but rather be
    a component that is part of the entity defined by :class:`BaseComponent`

    :param parent: Whose gamemap this entity is on
    :type parent: GameMap, Optional
    :param x: x coordinate of the entity
    :type x: int
    :param y: y coordinate of the entity
    :type y: int
    :param char:  Character to represent the entity
    :type str: str
    :param color: Color of the entity
    :type color: Tuple[int, int, int]
    :param name: Name of the entity
    :type name: str
    :param blocks_movement: If entity blocks movement
    :type blocks_movement: bool
    :param render_order: What order to render the entity
    :type render_order: RenderOrder
    """

docstr-coverage .\entity.py -v 4

File: "Z:\projetos\roguelike-2021\entity.py"
 - No module docstring
 - Found docstring for `Entity`
 - No docstring for `Entity.__init__`
 - No docstring for `Entity.gamemap`
 - Found docstring for `Entity.spawn`
 - Found docstring for `Entity.place`
 - No docstring for `Entity.distance`
 - No docstring for `Entity.move`
 - No docstring for `Actor`
 - No docstring for `Actor.__init__`
 - No docstring for `Actor.is_alive`
 - No docstring for `Item`
 - No docstring for `Item.__init__`
 Needed: 13; Found: 3; Missing: 10; Coverage: 23.1%


Overall statistics:
Needed: 13  -  Found: 3  -  Missing: 10
Total coverage: 23.1%  -  Grade: Extremely poor

And huh. I'm afraid that I'm not sure how to check what I just did. Since I'm new to docs, I would like to render this particular docstring as sphinx to check how the end result looks - and if you really wanna know, StackOverflow does not recomend, https://stackoverflow.com/questions/10692228/simplest-way-to-run-sphinx-on-one-python-file, but thank you to the person who awnsered the actual questions AND provided some feedback WITH reason AND logic. 

I'll take his advice and not try to do sphinx on a single file. 

Going back to https://sphinx-rtd-tutorial.readthedocs.io/en/latest/install.html so I can do this more correctly. 

It seems I'll need to fix the folder structure first, tbh, since this is a massive change, I'll just make a new git branch in case everything goes wrong. 

After moving everything, things still work, but the rtd tutorial seems a little bogused, I had to run  sphinx-quickstart --ext-autodoc --ext-todo --ext-coverage so I could get some extra extensions in there without having to dwelve much further. 

Now, to get sphinx to do the HTML properly I had to remove a few .py files from the build. First of all a sphinx-apidoc -o ./source ../baserl made the initial source code available under the \docs\source, then we would need a make.bat html to compile the rst files into HTML. 

In my case, when I ran the make.bat html command, it would pop an instance of the RogueLike came, as in if executed python main.py, and it would pop an instance of gamepad_experience.py which is a unrelated file that shouldn't been commited. This behavior -while expected and well documented at https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html - was just 'hanging' without outputting errors. The 'hangs' were happening at specific files and boy, I feel like I'm brute composing a project or something.

And it worked. Opening /docs/build/html/index.html gave view to beautifully formated documentation that made it easily to navigate around. I added the proper .gitignore directory for sphinx build, and commited the first batch of documentation. Maybe all of this written should've been done on git?

It's worthing knowing the VS Code short cut for collapsing a method (Ctrl+Shift+´ and Ctrl+Shift+] on my keyboard ) because it helps hiding methods you've already written comments. 

After writting all documentation, I'd like to make something different, like some sort of vehicle the character could get in.


