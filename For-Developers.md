ModComponent is intended to be used for creating mods that introduce new items.

This page is supposed to contain information about how the get started, answer development related questions and show examples.

# Unity
AssetBundles can be created with Unity 5.6.3 (free).

The Long Dark currently (v1.15) uses Unity 5.6.1 (professional).

> The [template project](https://github.com/WulfMarius/ModComponent/tree/master/Template/Unity) from ModComponent can be a good start for a new unity project.

# Wwise
SoundBanks can be created with WWise 2016.2.0.5972.
> Earlier version seem to produce SoundBanks that cannot be imported.<br/>
> Later versions may be possible, but I guess version 2017.x.x will not be supported.

Registration is required and the non-commercial version is limited to 200 audio files per SoundBank, but using multiple SoundBanks should be possible.

Audiokinetic provide some great (although lengthy) tutorials on youtube, e.g. <https://www.youtube.com/watch?v=JEp7Un7Vj44>

> SoundBanks are registered using the [AssetLoader](https://github.com/WulfMarius/AssetLoader)


# Architecture

A rough description of the architecture and the motivation / reasoning behind it.<br/>
It isn't necessary to understand it, but it might help to get the big picture.

[[Architecture]]

# Auto Mapper

Eliminates the need to write glue code for mapping items.

[[Auto Mapper]]

TBD