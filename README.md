# Jarvis

A home assistant that runs on a Raspberry Pi.

Install or update by hand:

```
python3 jarvis.py --install
```

After that, turn on updates from the Pi's own screen: Setup, Updates. He checks this page every 15 minutes and installs newer versions of `jarvis.py` by himself.

Passwords and keys are never kept here. They stay in `~/jarvis/settings.json` on the Pi.
