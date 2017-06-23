> **Note:** View the current working demo here: https://bkjohnson.github.io/roguelike-tutorial/index.html

# Introduction

This roguelike will be different from the "[official tutorial](https://www.reddit.com/r/roguelikedev/comments/6h4z09/roguelikedev_does_the_complete_roguelike_tutorial/)", and though I try to write descriptive commit messages, they are pretty small and sometimes it helps to have a more thorough explanation.  That's what this wiki will be for - I will do my best to explain *what* I did in each part as well as *why* I did it.  I'm writing this after I wrote part 0 of the tutorial but before any of the real features, so this will serve as a good starting point for what I aim to accomplish and how I plan to do it.

# Structure Overview

For starters, I'm using JavaScript along with [rot.js](http://ondras.github.io/rot.js/hp/) for the core of the roguelike.  I'm doing this for a number of reasons:

+ Using JavaScript gives me access to any Node package through `npm` and any bower package through `bower`, and I frankly believe that there is more utility in those two ecosystems than there is in `pip` or any other Python ecosystem (at least for this kind of project).
+ Though JavaScript is traditionally used in a browser, I'm going to use [Electron](https://electron.atom.io/) in order to create a desktop game using web technologies.  In my opinion a desktop game feels more legitimate than a browser game, similarly to how corked wine is perceived as better than wine that has a metal cap.  
+ Where appropriate, I will be able to use [Web Components](https://www.webcomponents.org/) to (hopefully) create a more manageable user interface.

# Tutorial Parts

### [Part 0](https://github.com/bkjohnson/roguelike-tutorial/wiki/Part-0)
