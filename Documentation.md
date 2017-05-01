# Codein.Discord
## Discord Application preparation
In order to use this plugin, you need to have your own **Discord Server** (aka "**Guild**") and your **Discord App**, with a **Bot** associated.

* [Create a new Discord Server](https://support.discordapp.com/hc/en-us/articles/204849977-How-do-I-create-a-server-)
* [Create a new Discord Application](https://discordapp.com/developers/applications/me/create)

## Discord Application configuration
#### Application name
Your application name is important, it is displayed on OAuth2.0 pages.  
You have to choose a name corresponding to your website, in which your visitors will be confident.
#### Redirect URI(S)
When processing OAuth2.0 requests, your visitors will temporarily leave your website.  
Don't worry ! Once authorization granted, the visitor will be redirected to a specific page of your website.  
All the possible redirection URIs have to be communicated to Discord. If you don't specify the correct URIs here, you'll get an error when your visitors try to authenticate with Discord.  
**Required URIs**  
This is the required URIs that you need to encode:
* http://www.yourdomain.com/discord/login
* http://www.yourdomain.com/discord/join

#### Application description
Well, this is the application short description.
#### Application icon
The icon will be displayed on the authorization pages.  
It'll also be used as the Bot avatar when writing messages.
## Bot User configuration
Once your application created, the application page will reload.  
You are now able to create a Bot user for your application by clicking the appropriate button "Create a bot user".
After creating the bot, you now have access to all your application credentials.  
Keep this page open, you will need these informations in your plugin configuration.

## Plugin configuration
After installing the plugin, you can add Guilds and Bots in the backend area under the menu "Discord API".  

* A Guild (think as it as a server) is composed of a Guild ID, a name and a description.  
While the name and description are not important, the Guild ID is mandatory. You can find your Guild ID by going into the "Widget" tab of your server settings as the "Server Identifier (ID)".
* A Bot is composed of a "Bot Name", a "Bot Token", a "Client ID" and a "Client Secret".  
You will find these informations on your Application page (described below).

Once the Guilds and Bots are configured, you are ready to add the plugin components on any page you want.

## Discord permissions
In order to allow your Bot to fetch your Guild data, this one needs to be authorized on your Guild.  
You can do this simply by clicking on the link "Add bot to server" on the bottom of the "Edit Bot" backend page.  
The Bot will have full access to the Guild.  
Anyway, only the channels that are accessible to **@everyone** role will be displayed.