# Valley

Free tempo-synced sidechain-style ducking for Akai MPC (MPC OS 3.10.1 or later), by Precipice Audio.

![Valley](valley-screenshot.png)

- **Amount**: how deep the volume dips (0-100%).
- **Rate**: how often: 1/1, 1/2, 1/4D, 1/4, 1/4T, 1/8, 1/8T, 1/16.
- **Shape**: Short, Punch, Pump, Smooth, Long, Chop, Ramp, Fade.
- **Soften**: rounds the edges of the dip to remove clicks (1-20 ms).

## No routing needed

Just add Valley as an insert on whatever you want to pump: an audio track, or the program on a MIDI track
(drums, keygroup or plugin), or a submix. That's it. No sidechain input, no routing the kick into a compressor,
nothing else to set up. Valley locks to the MPC's tempo and bar position, so it pumps in time as soon as you press Play.

## Install

Easiest: install it from the Open MPC Plugin Manager.

By hand: download `valley-1.0.0-mpc-sdk.zip` from Releases, unzip it, and copy the folder
`Precipice Audio - VST - Valley` into a folder named `VST2 Plugins` at the root of your MPC's drive.
Turn on Menu > Preferences > Enhancements (Beta) > Enable Enhancements and External Plugin Support, then restart the MPC.
Works on 32-bit (MPC One, Live, X, Force) and 64-bit MPCs.

## Licence

Free to use, including in commercial music. Copyright Precipice Audio, all rights reserved: please don't re-upload
or sell it; link here instead. Full terms are in `Content/LICENSE.txt` inside the plugin folder.

Problems or ideas: open an issue on this page.
