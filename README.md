# FMTG Synth

FMTG Synth is a [software synthesizer](https://en.wikipedia.org/wiki/Software_synthesizer) based on [FM-tone-generator](https://github.com/kwhr0/FM-tone-generator) project (8-operator FM tone generator).

This project uses FM-tone-generator project to build some tools (like Linux ALSA driver).


The source code is released with [MIT license](https://spdx.org/licenses/MIT.html).

<hr/>

The projects consists of following parts:

* **FM-tone-generator**
  * FM-tone-generator project submodule
  * Either clone this project with `--recurse-submodules` parameter or run `git submodule init` followed by `git submodule update` after cloning this project.
* **src/fmtg_alsadrv**
  * Linux daemon which provides [ALSA](https://en.wikipedia.org/wiki/Advanced_Linux_Sound_Architecture) MIDI sequencer interface.
  * It requires a datafile to work.
* **src/fmtg_coredrv**
  * MacOS daemon which provides Core MIDI synthesizer.
  * It requires a datafile to work.
* **src/fmtg_winmidi**
  * Windows program which provides MIDI synthesizer.
  * It does not create its own MIDI port, but connects to existing one - most likely a virtual loopback MIDI port.
  * It requires a datafile to work.
  * Examples of programs which can create a virtual loopback MIDI ports:
    * Windows 11 (25H2 and later) with installed [MIDI Services](https://microsoft.github.io/MIDI/) Tools
    * [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) (Windows 7 and later)
    * [Maple Virtual Midi Cable](https://web.archive.org/web/20090422020322/http://www.hurchalla.com/Maple_driver.html) (Windows 95/98/Me/2000/XP/Vista 32-bit)
    * [MIDI Yoke Next Generation](https://wp.hermannseib.com/?p=382&lang=en) (Windows 2000 and later)
    * [MIDI Yoke](https://www.midiox.com/myoke.htm) ( Windows 95/98/Me/NT4/2000/XP 32-bit)
* **src/fmtg_pcmconvert**
  * Tool to convert [Standard MIDI File](https://www.midi.org/specifications-old/item/standard-midi-files-smf) to *PCM* (*WAV* or *RAW*).
  * It requires a datafile to work.
* **datafiles**
  * *tone1.bin* - Datafile based on [htsfms](https://web.archive.org/web/20220102090815/http://hp.vector.co.jp/authors/VA024632/) 0.7
  * *tone2.bin* - Datafile based on htsfms 0.9
  * *tone3.bin* - Datafile based on htsfms 0.5
  * Warning: Not all features of htsfms are supported by FM-tone-generator.
* **documentation**
  * MIDI implementation
