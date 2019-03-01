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
  + Aggiornamento e Ripristino delle funzionalità di sistema
  + Traduzione bidirezionale Blockly <-> Python
  + Esecuzione Passo Passo
  + Persistenza
  + Realtà Aumentata

### Development 


1. [Scaricare un'immmagine](https://github.com/CoderBotOrg/backend/wiki/Quickstart) di CoderBot e flasharla su SD:
```bash
# Find the micro sd reader device name
lsblk
# Flask the image
sudo dd bs=4M if=IMAGE_NAME.img of=/dev/DEVICE_NAME conv=fsync status=progress
```
oppure seguire la [Preparazione del sistema base](https://github.com/CoderBotOrg/backend/wiki/Setup-Development-Environment), partendo da Raspbian vanilla

2. [Deploy del Backend](https://github.com/CoderBotOrg/backend/wiki/Deploy-the-Python-Application) ([documentazione API](https://github.com/CoderBotOrg/backend/wiki/API-v2))

3. [Deploy del Frontend](https://github.com/CoderBotOrg/backend/wiki/Deploy-Frontend)

Oppure, utilizzare il container Docker: https://hub.docker.com/r/coderbot/coderbot
### Altro

- [Comandi e pratiche per lo sviluppo](https://github.com/CoderBotOrg/backend/wiki/Commands-Cheatsheet)
- Boilerplate esempio (vue+sass+webpack)
  + https://github.com/CoderBotOrg/vue-base1
- App di esempio (vue + flask)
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