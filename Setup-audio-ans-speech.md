### Setup of analog audio
Execute:

> amixer cset numid=3 1

Edit file asound.conf

> sudo nano /etc/asound.conf

add the following:

> pcm.!default {

> type hw

> card 0

> }

> ctl.!default {

> type hw

> card 0

> }

then reboot

### Setup text to speech

> sudo apt-get install espeak

