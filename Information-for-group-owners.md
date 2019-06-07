**What is BeGoneThBot?**

BeGoneThBot is a Telegram bot designed to automatically detect and ban "user" accounts that join that are actually Persian/Arabic bots.

**How does it work?**

It works on a series of "red flags" by scanning through the profile of new users that join the chat it looks for certain patterns that are frequently found in these bots. 
These red flags include:
Name in Arabic/Persian
Name when translated is gibberish
User has no profile picture
User has no bio
Handle is gibberish

If a significant amount of these flags are found then the bot will automatically ban the user.

**How accurate is it?**

BeGoneThBot works off of logic. As far as we know these intrusive bots are randomly generated and therefore there is a chance that they could create an account that bypasses gibberish detection due to having a pronounceable handle or username. **Keep an eye out, this won't work 100% of the time, you will still have to manually remove some of the bots**

**Is any information stored?**

Yes, but nothing about your group chat. BeGoneThBot has a database that will collect information on these bots once they have been banned. I am using this information to track trends and improve the software if these bots develop.

**How do I add BeGoneThBot to my group**

Just add @begonethebot to your group and promote it to admin.

