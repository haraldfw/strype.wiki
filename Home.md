# Setup
This guide will go through setting up your Pi's audio-system to work with strype. 

Note about Linux' audio-system with this project: I purged PulseAudio from my system to only use ALSA as my audio-manager. This is something I would recommend for this project.

## ALSA
You have to enable the module snd-aloop to create the loopback interface required by strype. This can be done by running this command:
```bash
sudo modprobe snd-aloop
```
But this only enables the module until you reboot your pi.
Enabling the module permanently can be done adding `snd-aloop` to `/etc/modules` and rebooting (or running the above command).
```bash
echo snd-aloop >> /etc/modules
```

This will enable a virtual soundcard called Loopback. This is the soundcard that strype will read from.

Now you have a choice between two solutions. The goal is to read your audio output as an input-device. Either you can configure ALSA to clone all audio output on your soundcard to send audio to both your speakers and your Loopback card, or you can configure Mopidy, through a fancy output command, to send audio both to your speakers and your Loopback card.

In this guide we'll be covering how to configure the Mopidy way. 

## strype
Firstly you have to download the project either by cloning the repository or downloading it as a zip-file.
```bash
git clone https://github.com/haraldfw/strype.git
```

After setting up ALSA and downloading strype you can run strype to list out valid devices.

This is done using this command:
```bash
python3 run.py -l
```

Starting Mopidy with something that outputs audio will give sensible output that you can better use to configure the strype.

The command (with mopidy playing) will output something like this:
```
ALSA lib pcm_dmix.c:1052:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.rear
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.center_lfe
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.side
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.iec958
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.iec958
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.iec958
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.hdmi
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.hdmi
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.modem
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.modem
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.phoneline
ALSA lib pcm.c:2495:(snd_pcm_open_noupdate) Unknown PCM cards.pcm.phoneline
ALSA lib pcm_dmix.c:1052:(snd_pcm_dmix_open) unable to open slave
Cannot connect to server socket err = No such file or directory
Cannot connect to server request channel
jack server is not running or cannot be started
JackShmReadWritePtr::~JackShmReadWritePtr - Init not done for -1, skipping unlock
JackShmReadWritePtr::~JackShmReadWritePtr - Init not done for -1, skipping unlock
{'index': 0, 'maxOutputChannels': 32, 'name': 'Loopback: PCM (hw:0,0)', 'maxInputChannels': 32}
{'index': 1, 'maxOutputChannels': 32, 'name': 'Loopback: PCM (hw:0,1)', 'maxInputChannels': 2}
{'index': 2, 'maxOutputChannels': 2, 'name': 'bcm2835 ALSA: - (hw:1,0)', 'maxInputChannels': 0}
{'index': 3, 'maxOutputChannels': 0, 'name': 'sysdefault', 'maxInputChannels': 128}
{'index': 4, 'maxOutputChannels': 32, 'name': 'front', 'maxInputChannels': 0}
{'index': 5, 'maxOutputChannels': 32, 'name': 'surround21', 'maxInputChannels': 32}
{'index': 6, 'maxOutputChannels': 32, 'name': 'surround40', 'maxInputChannels': 0}
{'index': 7, 'maxOutputChannels': 32, 'name': 'surround41', 'maxInputChannels': 0}
{'index': 8, 'maxOutputChannels': 32, 'name': 'surround50', 'maxInputChannels': 0}
{'index': 9, 'maxOutputChannels': 32, 'name': 'surround51', 'maxInputChannels': 0}
{'index': 10, 'maxOutputChannels': 32, 'name': 'surround71', 'maxInputChannels': 0}
{'index': 11, 'maxOutputChannels': 32, 'name': 'default', 'maxInputChannels': 32}
```

The lines to notice are the ones with the `maxInputChannels` value equal to the number of channels your device should have, this will almost always be `2`, as in stereo.
```
{'index': 1, 'maxOutputChannels': 32, 'name': 'Loopback: PCM (hw:0,1)', 'maxInputChannels': 2}
```

Take note of the value of `index`. This is the index you want to configure strype to read from the configuration value `audio.device-index`. If you only have multiple lines in the output where the `maxInputChannels` value is equal to the number of channels the device should have, you will have to specify an index in the configuration, but if you only have one, you can leave `audio.device-index` to the value `auto`, strype will then automatically detect and use that interface.

Note: if `audio.device-index` is left at `auto` strype will automatically look for a device that has the number of `maxInputChannels` equal to the configuration field `audio.channels`.

## Mopidy
A guide to installing mopidy can be found [here](https://docs.mopidy.com/en/latest/installation/debian/#debian-install).

The mopidy config file is located in `/etc/mopidy/mopidy.conf`.

To achieve mopidy playing sound both to the speakers and the Loopback card we'll be setting the `audio.output` value to a GStreamer command that clones our output.

```
[audio]
mixer = alsamixer
output = tee name=t ! queue ! audioresample ! alsasink device="hw:0,0" t. ! queue ! audioresample ! alsasink device="hw:1,0"
```

This is the command that works for me. But you might have to change the `hw:<x>,<y>` devices to the values of *x* and *y* that exist on your Pi. These values can be acquired by inspecting the output of the command:
```bash
aplay -l
```