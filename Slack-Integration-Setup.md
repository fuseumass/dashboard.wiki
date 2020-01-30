# Creating the Slack Bot
First, create a public Slack workspace for your desired hackathon.

Then, go to the Workspace settings page and click 'configure apps'.

<img src=https://i.imgur.com/HiP7yEu.png width=400 />

Then click the sidebar 'Menu' tab that is located on the page. Next, in that sidebar under the account subheader, there will be an option called 'Configure Apps'.
 
<img src=https://i.imgur.com/J8iZLSn.png width=400 />

This should take you to a new page. On this page, click the option to 'Build' in the header bar. 

<img src=https://i.imgur.com/0VbTn9b.png width=800 />

Then, click the 'Start Building' button.

<img src=https://i.imgur.com/ywhgo50.png width=400 />

On the next page, click the 'Create An App' button.

<img src=https://i.imgur.com/YaqdPnU.png width=600 />

On the form, that appears enter an 'App Name' and select the Slack workspace created earlier. 

<img src=https://i.imgur.com/DOjFU5y.png width=400 />

You will now be at the Slack settings page for this application.

<img src=https://i.imgur.com/y2Zui6e.png width=600 />

After that, go to 'Settings' > 'Install App'. You'll see a grayed out 'Install App to Workspace' button, scroll down.

<img src=https://i.imgur.com/Z7viPpA.png width=600 />

Add the following scopes:
 - chat:write:bot
 - channels:history
 - groups:history
 - groups:read
 - users:read
 - users:read.email

<img src=https://i.imgur.com/HHiP0HR.png width=600 />

Now, scroll up on the same page and hit the now-enabled 'Install App to Workspace.'

<img src=https://i.imgur.com/NBMhuft.png width=400 />

Hit 'Allow' on the permission request for your Slack workspace.

<img src=https://i.imgur.com/6XNQELY.png width=400 />

Back in the Slack app admin interface, go to Bot Users and create a new bot user, with the username and display name which will be visible to your participants in Slack.

<img src=https://i.imgur.com/Kdc95Kq.png width=600 />

Reinstall the app to your workspace if necessary.

<img src=https://i.imgur.com/XmP9xJl.png width=800 />

Under OAuth and Permissions, set the "Bot User OAuth Access Token" as the "SLACKINTEGRATION_BOT_ACCESS_TOKEN" environment variable for Dashboard.

*NOTE:* This will begin with `xoxb-`.

<img src=https://i.imgur.com/bE7Dshi.png width=600 />

Under Basic Information -> App Credentials, set the "Verification Token" as the "SLACKINTEGRATION_TOKEN" environment variable for Dashboard.

<img src=https://i.imgur.com/MG6PZ84.png width=600 />

----

Now go back to the regular Slack admin interface for your workspace, not the app you created. There, hit the Invitations tab.

<img src=https://i.imgur.com/Q6dCe1C.png width=300 />

Hit Invite People -> Share Invite Link.

<img src=https://i.imgur.com/OJUCDHj.png width=600 />

Uncheck "send me a slackbot message" and, if a link currently exists with an expiration duration that is too short, deactivate it. 

*NOTE:* If you used this join link anywhere else, it will no longer be valid! It is, however, important to ensure that your invite link doesn't expire before the day of the hackathon.

<img src=https://i.imgur.com/z8eXmVj.png width=400 />

Hit "Get an Invite Link to Share", and select "Never Expires".

<img src=https://i.imgur.com/iL0JPGj.png width=400 />

Save the generated invite link as the "SLACK_JOIN_URL" Dashboard environment variable.

----

If you're using Heroku with Dashboard, the Heroku environment variables should now be set like the following:

<img src=https://i.imgur.com/mP9jmZD.png width=1000 />

Update your app with the new configuration variables ("Restart all dynos" in Heroku).

<img src=https://i.imgur.com/T7ta1jU.png width=300 />

----

Go to the "Event Subscriptions" tab of your Slack application (api.slack.com -> Your Apps -> choose the application name).

Enable events, and enter the URL "https://[YOUR DASHBOARD URL]/slackintegration/index". The verification should succeed; if it does not, check your server logs and Slack's error message.

<img src=https://i.imgur.com/CEXn7Fx.png width=600 />

Under "workspace events", add the "team_join" event and hit Save. This team_join event will be what causes Slack to notify Dashboard that a user joined your workspace, and it is how Dashboard associates a Dashboard user with a Slack user (aka the `slack_id` field on user).

<img src=https://i.imgur.com/5elv6pz.png width=600 />

----

You should now test your integration. Because of the reliance on the "team_join" event to link a Dashboard user and a Slack user, you need to join the slack from a Dashboard user who isn't already in the slack. For example:

<img src=https://i.imgur.com/TEY0j3d.png width=600 />


Create a new Dashboard user. You don't have to apply to the event, you just need that user's email address in the system. Then, while logged in to that account, go to https://[YOUR DASHBOARD URL]/join_slack

<img src=https://i.imgur.com/IsF5yG5.png width=300 />

<img src=https://i.imgur.com/YY3DCb3.png width=600 />

Once you've finished creating your Slack account, you should see a message from your bot. If this message was sent, then the Dashboard-Slack integration has been completed successfully!

<img src=https://i.imgur.com/1sbFG80.png width=600 />

# Reassociating Users
The way the Slack integration as described above works is that Slack sends a HTTP message to Dashboard with a user's details whenever they join the workspace. Dashboard then takes the user's email and associates the Slack user ID with it in the users table. However, for currently unknown reasons, this transiently fails. 

<img src=https://i.imgur.com/qdNTXxk.png width=600 />

In order to resolve this, a user can press the "I already joined" button when in Dashboard prompted to join the Slack workspace before they are able to access portions of the app. 

As an administrator, you can go to the "Admin > Slack Integration" section and force a reassociation of all Slack workspace users with Dashboard users. This should resolve any issues with users' Slack accounts and Dashboard accounts not being linked with each other, as long as *all of your participants use the same email for their Slack account as they did on Dashboard* (they are prompted to do so when joining the Slack).

<img src=https://i.imgur.com/mGguNhL.png width=800 />