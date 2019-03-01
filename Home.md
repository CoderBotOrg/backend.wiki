### Overview

- [Official website](https://www.coderbot.org)
- [Manual and documentation for the **final** user](https://docs.coderbot.org/)
- Socials: [Instagram](https://www.instagram.com/coderbotorg/), [Facebook](https://it-it.facebook.com/coderbot/)
- [microSD full images](https://repo.coderbot.org/)
- Code repositories:
  + [Backend](https://github.com/CoderBotOrg/backend)
  + [Frontend](https://github.com/CoderBotOrg/vue-app)
  + [Update/Reset system](https://github.com/CoderBotOrg/update-reset)
  + [Sistema Base](https://github.com/CoderBotOrg/system-install)
- Completeted stages/theses:
  + Update and reset of system functionalities
  + Bidirectional translation Blockly <-> Python
  + Step by step execution
  + Persistency
  + Augmented reality

### Development 

1. [Download the CoderBot image](https://github.com/CoderBotOrg/backend/wiki/Quickstart) and flash it on an SD:
```bash
# Find the micro sd reader device name
lsblk
# Flask the image
sudo dd bs=4M if=IMAGE_NAME.img of=/dev/DEVICE_NAME conv=fsync status=progress
```
or follow [Base system preparation](https://github.com/CoderBotOrg/backend/wiki/Setup-Development-Environment), starting from Raspbian Stretch vanilla

2. [Backend deployment](https://github.com/CoderBotOrg/backend/wiki/Deploy-the-Python-Application) ([API documentation](https://github.com/CoderBotOrg/backend/wiki/API-v2))

3. [Frontend deployment](https://github.com/CoderBotOrg/backend/wiki/Deploy-Frontend)

Or use the Docker container: https://hub.docker.com/r/coderbot/coderbot
### Other

- [Commands and good practices for development](https://github.com/CoderBotOrg/backend/wiki/Commands-Cheatsheet)
- Boilerplate example (vue+sass+webpack)
  + https://github.com/CoderBotOrg/vue-base1
- App example (vue + flask)
  + https://github.com/avivace/fuse
- Git
  + https://en.wikipedia.org/wiki/Git
  + https://rogerdudler.github.io/git-guide/
- Rest
  + http://www.restapitutorial.com/lessons/whatisrest.html
  + https://en.wikipedia.org/wiki/Representational_state_transfer
  + https://stackoverflow.com/questions/671118/what-exactly-is-restful-programming
- Python3
  + https://docs.python.org/3/reference/
- Flask
  + http://flask.pocoo.org/docs/0.12/
- Vue.JS
  + https://vuejs.org/v2/guide/