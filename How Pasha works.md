Pasha is a chatbot, so the users can communicate with him with an IM software, currently with Hipchat.

Pasha itself is deployed in a Docker container that is run in Node.js. The brain is stored in a Redis database. Pasha is able to execute commands remotely e.g., rebooting servers and setting alerts on PagerDuty.
Pasha is designated to be modular and [easily extendible](https://github.com/github/hubot/blob/master/docs/README.md#scripting) so if you have any new modules, you need to define the connection API.

This sketch can help you to understand the big picture:

![](../raw/master/doc/pasha_sketch.jpg)