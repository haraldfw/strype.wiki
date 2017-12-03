# Setup
## strype
Firstly you have to download the project either by cloning the repository or downloading it as a zip-file.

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

## Mopidy
The mopidy config file is located in `/etc/mopidy/mopidy.conf`.

To achieve mopidy playing sound both to the speakers and the Loopback card we'll be setting the `audio.output` value to a GStreamer command that clones our output.

```
[audio]
mixer = alsamixer
output = tee name=t ! queue ! audioresample ! alsasink device="hw:0,0" t. ! queue ! audioresample ! alsasink device="hw:1,0"
```

This is the command that works for me. But you might have to change the `hw:<x>,<y>` devices to the devices that exist on your Pi.