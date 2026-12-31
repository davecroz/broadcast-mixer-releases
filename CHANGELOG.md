# Changelog

What changed in each release of Broadcast Mixer, newest first. It starts at 0.2.0, the first release with in-app updates.

## 0.4.14 (2026-12-30)

- Recordings keep the finished mix whether or not the broadcast is live: the same mix the studio speakers play, at full level. Before, a recording made with the broadcast muted had a silent mix
- Going live no longer makes the studio speakers and headphones drop out and fade back in. Go Live, Mute and the Broadcast fader now change only the broadcast
- While the broadcast fades, FADING IN or FADING OUT shows in ON AIR's place, filling or draining with the fade; the Stream Deck's Go Live key shows it too
- Muting the broadcast still ends a recording, and the recorded mix fades out with the broadcast
- Test files play whole, at any length (they stopped at 90 seconds)

## 0.4.13 (2026-12-30)

- File → Remix a Recording… makes a recording's broadcast mix again from its tracks, at any length, for when the mix is missing or silent because the broadcast was muted. It uses the settings saved with the recording and repeats the fader moves, mutes and Duck made during it; the original files stay as they are

## 0.4.12 (2026-12-20)

- Duck is gentler: the band comes down over a second and a half and back up over two and a half seconds (was one and one and a half)

## 0.4.11 (2026-12-20)

- After an update, the Stream Deck plugin that comes with it is offered the first time the app runs off air, without unlocking: accept Stream Deck's prompt to replace the old one. Before, only an unlocked screen showed the offer, so the plugin could fall behind the app

## 0.4.10 (2026-12-16)

- Lead vocal: any number of singers can lead at once, each turned on and off by itself from Lead in the top bar, the iPad, the Stream Deck's Lead keys or by voice
- Turning off the last lead leaves nobody leading: all vocals equal, with nobody pushed into the background
- The automatic lead (whoever last sang alone) and the "Starts on" setting are gone; a template's leads are where a service starts

## 0.4.9 (2026-12-09)

- Switching solo from one channel to another on the Mac no longer lets the broadcast through the headphones in between
- iPad: a channel's or group's settings (double-tap its name) have a graphical EQ like the Mac's (drag a point, pinch for width, double-tap to reset), the compressor's and gate's characters and details, and pitch correction for singers while that experiment is on
- Mac: the headphone and speaker sliders in the top bar no longer move the window; drag empty top bar space to move it, double-click to zoom

## 0.4.8 (2026-11-29)

- Studio speakers on Dante get their own pair of channels (Setup → Audio Devices → Studio speakers), with their own level and mute beside the headphones
- The speakers hear the mix before Go Live too, a solo stays in the headphones, and loading a template leaves their level alone

## 0.4.7 (2026-11-29)

- iPad: a big key for each singer sets who is the lead with one tap, and a second tap on them goes back to automatic
- iPad: the Auto Mix and Lead focus keys are gone; Auto Mix stays on the Mac and the Stream Deck

## 0.4.6 (2026-11-29)

- Lead focus: muting Reverb or Delay silences its reverb and echo too, and their faders set its level, so talking between songs stays dry
- iPad: big keys beside the Broadcast strip for Lead focus, Duck, Reverb, Delay and Auto Mix, like the Stream Deck
- Lead focus can be switched off for a while from the iPad without changing the template

## 0.4.5 (2026-11-22)

- Lead focus (experimental): the lead stands further in front of the other singers, with a vocal reverb and an echo in time with the drums set up automatically
- Voice commands (experimental): hold Talk and say what to change, such as "Sam up a bit" or "mute the kick"
- Help → Changelog shows what changed in each release
- A speaker's Gate card says when Rest Unused Mics takes over from it
- Stream Deck: a time on a key stays on one line

## 0.4.4 (2026-11-22)

- Duck brings the band down over a second instead of at once, so it's less sudden

## 0.4.3 (2026-11-04)

- Each recording keeps what the mixer did in a Mixer data folder beside the audio: settings at the start and end, the loaded template, every change with who made it and when, meters and Auto Mix's decisions ten times a second, and the service report

## 0.4.2 (2026-11-01)

- Go Live + Record: one hold starts recording and goes on air, beside Go Live, with Record where it was

## 0.4.1 (2026-11-01)

- Groups view: both rows of strips are the same height, whatever the shape of the window

## 0.4.0 (2026-11-01)

- Loading a template never changes the Broadcast fader, so it can't put the mix on air or take it off
- New volunteer screen: Groups and All Channels views, a wide Broadcast strip, and processing in a popup
- Audio is always on; Go Live and Mute take a one-second hold
- Recording only starts by hand, and muting the broadcast ends it (an administrator can switch that off)
- Templates an administrator saves are locked, and a default template opens automatically
- One status light replaces the Ready check and warnings
- Anyone can rename a channel or group: double-click its name, or right-click and choose Rename
- Duck and Lead Emphasis are regular features; Harmony Voicing is now part of Lead
- Each channel's processing popup says what Auto Mix adds there
- Removed: Soundcheck, Talk on Vocal Mics, Vocal Pocket and Smooth Harshness
- Stream Deck: the Tap key always shows the tempo

## 0.3.1 (2026-10-30)

- The status bar's buttons stay put when a Peak, Mono or glitch warning appears, on the Mac and the iPad page.
- On the iPad page, pressing Auto Mix or Duck no longer shifts the top bar.

## 0.3.0 (2026-10-30)

- Headphones can carry the finished broadcast, in mono, or as on a phone, while nothing is soloed
- Peak and Mono warnings beside the loudness, shown only when it matters
- Ready?: an optional check before going live
- Service Reports: how each service went, and what to change next week
- Integrated loudness starts afresh at each Go Live
- Delay: Slap and Into reverb
- Church Setup starter: Reverb and Delay on, limiter ceiling -2 dB, singers spread, de-esser on, slower compressor attacks
- Experimental: speech skips the Broadcast compressor, harmony voicing, automatic tempo, smooth harshness
- Experimental: specific drum and instrument roles, Apply Role Presets (now with effect sends), rest unused vocal mics, vocal pocket, Set compressors, tone by role

## 0.2.6 (2026-10-28)

- Vocal rider: singers no longer get quieter when the band drops out (a cappella sections or bare breakdowns); a softer band pulls them down only gradually

## 0.2.5 (2026-10-28)

- Duck: a button beside Auto Mix (also on the iPad and Stream Deck) brings the band down while someone talks, and back up when pressed again; it replaces automatic speech ducking
- Click the glitch warning in the status bar to clear it
- The administrator PIN field is ready to type in as soon as it's asked for
- Presets: your own presets come first, set apart from the built-in ones

## 0.2.4 (2026-10-27)

- Lighter meters: the app idles at a fraction of the CPU, leaving more for the audio

## 0.2.3 (2026-10-27, build 67)

- Experimental features, off until an administrator switches them on: speech ducking, vocal rider, lead vocal emphasis, Soundcheck Assist, band balance, pitch correction, talk on vocal mics
- Speech ducking can take the band down only around the voice's frequencies
- Default lead vocal
- Auto Mix: pause all automatic mixing at once
- Speech ducking and lead vocal keys for the Stream Deck and iPad
- A tighter mixer layout
- Broadcast Mixer License for releases

## 0.2.3 (2026-10-25, build 54)

- The EQ graph now shows what the channel sounds like: a line in the channel's colour behind the EQ curve shows its sound across the frequencies, right after the EQ, and moves as you adjust it. It works for every channel, group, effects return and the Broadcast strip.

## 0.2.2 (2026-10-25)

- Go Live and Mute Broadcast now fade the Broadcast fader itself, up to 0 dB or down to -∞ over 2.5 seconds, so you can see the broadcast level move.
- The Live and Standby labels are gone from the status bar; the Broadcast fader and the Go Live / Mute Broadcast button show whether the broadcast is up.

## 0.2.1 (2026-10-25)

- The EQ, gate, compressor, de-esser and limiter switches now read Off when they are switched off.

## 0.2.0 (2026-10-25)

- First release with in-app updates.
