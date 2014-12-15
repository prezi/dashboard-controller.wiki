## General

We used the open source [Hubot framework](https://hubot.github.com/) to implement the robot that interacts with the dashboards. See the [Submitting a URL on HipChat](Submitting-a-URL#on-hipchat) page for more information on how to use the bot.

## How to run the bot?

Run the bot locally from the hubot folder with the command

    dashboard-controller/src/hubot$ HUBOT_HIPCHAT_JID="hipchat_jid" HUBOT_HIPCHAT_PASSWORD="secret_password" bin/hubot --adapter hipchat