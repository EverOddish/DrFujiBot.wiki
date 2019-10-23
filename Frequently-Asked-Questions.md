# Frequently Asked Questions

## Why isn't the bot working in Twitch chat?

Did you authorize your Twitch account properly during installation? If not, the main admin page has a link to re-authorize your Twitch account.

Is the "IRC Service" setting in the admin site set to "Running"? From the main admin page, click Settings, then IRC Service and change it to "Running" if needed, then click Save.

Are the services running as expected? Open the Start Menu, search "Services" then scroll through the list to see if "DrFujiBot Apache" and "DrFujiBot IRC" are both running.

## Why aren't specific commands working?

Many commands are disabled by default. To change command permissions, from the main admin page, click Commands, then select which commands you would like to change, and open the drop-down menu to choose a permission level, then click Go.

## How do you ensure no one else can use the bot in my Twitch channel?

The bot needs to be authorized through your signed-in Twitch account. It will not run in a Twitch channel unless you authorize it, and you can only authorize for Twitch accounts to which you have access.

## What if I don't want to use the bot in a Twitch channel?

You can still use the bot locally on your computer. From the main admin page, click the link to the DrFujiBot web console. The bot will behave exactly the same in the browser-based command line.

## Is the bot secure? Will it harm my computer?

While the bot runs through a local web server, it will not be publicly available to anyone. The bot specifically only handles requests from the local machine, and is not visible to the wider Internet. The installer is not signed, so Windows will display a warning before installation. All the installer code is available in this GitHub repository, so you can look through it yourself to see that it doesn't do anything malicious. I promise that what you see in GitHub is what you get in the installer.