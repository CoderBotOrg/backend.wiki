Prerequisites:

- portaudio19-dev (to compile pyaudio)

```
mkdir cbenv
cd cbenv
python3 -m venv .
source bin/activate
git clone https://github.com/CoderBotOrg/coderbot.git --branch deployable
pip3 install -r coderbot/requirements.txt
cd coderbot
python3 init.py
```

Currently broken/disabled: pubsub (events, unknown pip3 package), CNN models (model.json not found?), google cloud speech recognition (api key missing).