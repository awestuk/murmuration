# Murmuration

A starling murmuration simulator in a single web page. Thousands of birds sweep over a marsh at sunset, and no shape is drawn or scripted: each one comes from birds reacting to what is around them.

[![A flock of starlings arching across a sunset sky over a marsh](preview.jpg)](https://awestuk.github.io/murmuration/)

**[Try it here](https://awestuk.github.io/murmuration/)**

## Run it yourself

Open `index.html` in a browser. There is nothing to install or build. (The fonts load from Google Fonts; without a connection it falls back to system fonts.)

## Things to try

- **Move the three rule sliders.** Each runs from off to about 4.6 times the sweet spot, which is marked with a dot.
  - *Separation*: don't crowd your neighbours
  - *Alignment*: fly the way they fly
  - *Cohesion*: drift towards the middle of them
- **Break it** with the preset buttons, then go back to the sweet spot and watch the flock recover.
- **Scatter the birds** and watch them find each other again.
- **Click a bird** to follow it. You see its trail, the seven neighbours it is watching, and how hard each influence is pulling on it.
- **Ride along** on that bird's neck, or switch to first person. Drag to look around, click another bird to hop across to it, and press Esc to hop off. If your device is set to reduce motion, the horizon stays level.
- **Change the number of birds**, from 50 to 5,000. It looks best from about 1,500 up.
- **Look around:** drag or use the arrow keys to turn, and scroll, pinch or press `+` and `-` to move closer or further away.

## How it works

The three rules are Craig Reynolds' "boids" (1986). Each bird follows its seven nearest neighbours, however far away they are, as studies of real starlings suggest.

On their own, those rules settle into a ball. These additions bring out the shapes:

- **Turns spread.** Every few seconds one bird veers and those near it join in. The rest follow through alignment, and that delay stretches and folds the flock.
- **Birds bank for home** when they stray too far from the roost, and the roost itself drifts slowly.
- **Each bird has small whims** of its own, and catches a glimpse of one distant bird, which helps the flock stay together.

The strengths were tuned by eye and by measuring the flock's shape, not fitted to real flight data, so treat this as an illustration and not a scientific model.

The simulation is the `<script id="sim">` block in `index.html`. It has no page code in it, and its settings are in the `C` object at the top.

## Licence

[MIT](LICENSE)
