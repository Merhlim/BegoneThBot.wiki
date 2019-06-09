This page is for people who wish to create their own version of the bot.

This guide is written for Linux systems. The program will work on windows with a similar configuration.

**Requirements:**

Python 3.7 or higher (Refer [here](https://gist.github.com/SeppPenner/6a5a30ebc8f79936fa136c524417761d) for installation.)
After installing python 3.7 from this guide you should run
`python3.7 -m pip install --upgrade pip`
I have had issues installing dependencies as the pip version will default to 10.0

Python dependencies:
[python-telegram-bot](https://python-telegram-bot.org/)
[BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
[googletrans](https://github.com/ssut/py-googletrans)

`python3.7 -m pip install python-telegram-bot bs4 googletrans`

**Setup:**

The first step is to either clone the repository or unzip the files to a directory on your host system. 
Once complete you should rename config.json.example to config.json and open the file for editing. You should see this:

`{
  "botauthtoken": "<insert auth token here>",
  "debugmode": false,
  "database": {
    "enabled": true,
    "filename": "database"
  }
}`

The only value here that **needs** changing is the `botauthtoken`
If you do not have an authorization token for a telegram bot, got to @botfather on telegram to generate one.




