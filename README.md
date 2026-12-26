# Altspace Mics

Two microphones on stands for your Altspace world, made by Happyshortcircuit: one vintage, one modern.

## What they do

- Pick one up and talk, and you'll be heard across the room
- Let go close to the stand to put it back
- Or do a mic drop! It goes back to its stand by itself after 5 seconds
- Everyone in the world sees it move

## How to add one

Paste the code for the mic you want into your world as HTML. You don't need Unity.

**Vintage mic**

```html
<bs-snippet name="vintage-mic" title="Vintage Mic" single="true"
  asset="https://raw.githubusercontent.com/Happyscvr/altspace-mics/main/vintage-mic-and-stand-08b26425.bee"
  position="0 0 2"
  rotation="0 0 0"
  scale="1">
</bs-snippet>
```

**Modern mic**

```html
<bs-snippet name="modern-mic" title="Modern Mic" single="true"
  asset="https://raw.githubusercontent.com/Happyscvr/altspace-mics/main/modern-mic-and-stand-14b08fb2.bee"
  position="1 0 2"
  rotation="0 0 0"
  scale="1">
</bs-snippet>
```

## Placing it

- **position:** left/right, height, forward/back, in meters. Set the middle number to your floor height
- **rotation:** change the middle number to turn it
- **scale:** 1 is normal size

## Good to know

- Use only one of each mic per world
- Anyone within about 75 cm of the mic gets louder too
- It won't make voices louder if your world's megaphone is set to moderators only
- To be sure it's always there, download the .bee file and host your own copy
