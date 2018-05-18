Prerequisites:

- portaudio19-dev (to compile pyaudio)
- git
- python3
- python3-pip
- python3-venv
- libopenjp2-7-dev libtiff5 (pillow)


```
apt install portaudio19-dev git python3-pip python3 python3-venv libopenjp2-7-dev libtiff5 libatlas-base-dev libhdf5-dev libhdf5-serial-dev python-gobject libharfbuzz-bin libwebp6 libjasper1 libilmbase12 libgstreamer1.0-0 libavcodec-extra57 libavformat57 libopencv-dev libqtgui4 libqt4-test omxplayer
```

```
git clone https://github.com/CoderBotOrg/coderbot.git --branch deployable
cd coderbot
python3 -m venv .
source bin/activate
pip3 install -r requirements.txt
python3 init.py
```

Currently broken/disabled: 
- CNN models (model.json not found?)
- google cloud speech recognition (api key missing).