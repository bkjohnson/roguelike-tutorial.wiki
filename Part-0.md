### Overview

[This part](https://www.reddit.com/r/roguelikedev/comments/6ibqev/roguelikedev_does_the_complete_python_tutorial/) is just about setting up the development environment.  For me that involved a few steps:

1. Follow the [Electron Quick Start](https://electron.atom.io/docs/tutorial/quick-start/) guide in order to get my project set up with the bare minimum code necessary to create an Electron app.  This includes setting up my `package.json` file so that I can use [npm](https://www.npmjs.com/)

2. I wanted the code base to be modular and since I am using HTML/CSS/JavaScript, I felt like the best way to do that natively (I want to avoid relying on frameworks like React or Angular) would be to follow the [App Shell Architecture](https://developers.google.com/web/fundamentals/architecture/app-shell).  To do this I installed [Polymer](https://www.polymer-project.org/) using [bower](https://bower.io/) and set up my "shell" component called `<roguelike-game>`

    > **Note:** Polymer isn't a framework in the same way that React is.  Polymer simply makes working with Web Components a bit easier, and Web Components are a browser standard at this point.

3. Now that I have Polymer working with Electron, the next step is to add `rot.js`.  I install it with `bower install rot.js --save`.  Just to make sure it was working right I called `ROT.isSupported()`.

### Thoughts
This part was fairly straightforward.  The most frustrating part is that the current version of Electron (1.6.11) uses Chrome 56, and that means that the `import` command for JavaScript isn't supported.  Since I can't use this feature I may end up creating something like a `<game-dependencies>` component where I use `<script>` tags to load all the JavaScript, and then I use a HTML import to load that component into the shell component.  If I don't do this something like this then as time goes by I will probably end up with lots of `<script>` tags at the top of `<roguelike-game>` which would look messy and be hard to manage, so I'd like to avoid that.

### Code

The code for this part can be seen [here](https://github.com/bkjohnson/roguelike-tutorial/compare/1284977057f7d37791921c0cbfe30a92f7b603fe...bkjohnson:Part_0).