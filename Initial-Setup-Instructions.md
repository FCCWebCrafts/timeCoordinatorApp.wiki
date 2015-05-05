Thanks for helping out with the Time Coordinator App! Our hope is that this project will be both a great portfolio piece as well as a useful app for people that schedule meetings a lot.

To get setup to contribute, you need to have the following installed in your working environment:
1. **Mongo**
2. **Node**

You also need a **.env file**, and you'll probably need to populate it with at least one API key. To avoid putting API keys (which are sensitive data) in a public place, .env files are ignored (see the .gitignore file) when you push to git. Please DO NOT change that.
If you don't have/don't want API keys, you can log in to the app just using an email and password, but you will still need some kind of text in the .env file or the program throws an error when you start it up.

Copy/paste this to get started, and change the values if desired.
```
FACEBOOK_ID='FACEBOOK APP API KEY'
FACEBOOK_SECRET='FACEBOOK SECRET'
GITHUB_ID='GITHUB APP API KEY'
GITHUB_SECRET='GITHUB APP SECRET'
TWITTER_KEY='TWITTER APP API KEY'
TWITTER_SECRET='TWITTER APP SECRET'
GOOGLE_ID='GOOGLE APP API KEY'
GOOGLE_SECRET='GOOGLE APP SECRET'
```
All right, great!

Before running the project, you'll need to be running the Mongo server. Just type 'mongod' into your terminal. If you haven't configured Mongo it might throw an error.

Now, you can run the project by typing either node server into your command line, or nodemon server if you have it installed. Some campers are using grunt/gulp but there is no project grunt/gulpfile currently.

To contribute, start by looking at the Issues section for this repo. Respond in the comments if you're going to take a look - that way we don't get two people working at the same time, unknowingly. Be sure to ask questions if you don't understand something. Look to see if anyone else has already made a PR for it.

If you make a pull request in response to an issue, you can reference it by typing a '#' character and the number of the issue. Github should show an auto-complete option for you, and will automatically create a link to that issue, as well as note in the Issue conversation that you made a pull request about it. Nice!

You can also use Issues to report bugs if you find them. Just create a new issue and fully explain what happened that caused the bug, so other campers can try to reproduce it.