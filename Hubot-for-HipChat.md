## General

We used the open source [Hubot framework](https://hubot.github.com/) to implement the robot that interacts with the dashboards. See the [Submitting a URL on HipChat](Submitting-a-URL#hipchat) page for more information on how to use the bot.

## Installation

In order to install the [Hubot framework](https://hubot.github.com/), you need to have [Node.js](http://weworkweplay.com/play/raspberry-pi-nodejs/) and npm installed on your machine. Follow [this installation guide](github.com/github/hubot/blob/master/docs/README.md) to install Hubot and its dependencies.


## How to run the bot?

Run the bot locally from the hubot folder with the command

    dashboard-controller/src/hubot$ HUBOT_HIPCHAT_JID="hipchat_jid" HUBOT_HIPCHAT_PASSWORD="secret_password" bin/hubot --adapter hipchat