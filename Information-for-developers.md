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

**Files requiring edit:**
config.json.example --> Rename to config.json then edit.
start.sh --> Requires execute permission. Can be done with `chmod` command.
begonethbot.service --> Edit and then copy to /etc/systemd/system/

**Setting up as a service:**

Once begonethbot.service has been edited and copied to /etc/systemd/system/
Start the service with:
`systemctl daemon-reload`
`systemctl start begonethbot.service`
and if you want it to run on system boot:
`systemctl enable begonethbot.service`
