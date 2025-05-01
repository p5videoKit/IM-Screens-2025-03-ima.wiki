***********************************************************
https://github.com/Lukalkh/ims2025_Luka

Project name: Draggggg

Author: Luka Luo Luka Luo

Project Overview.

What I did in this project is an immersive interactive artwork made with p5.js, ml5.js and handPose. The project invites users to create fantastic ripple effects and interact with the central breathing planet using intuitive gestures detected by the webcam. It combines elegant visuals, motion responsiveness, and generative design to explore the fusion of human movement with a real-time generative environment.

Concept

At the heart of this project is the visualization of the intersection between gesture, gravity and cosmic interaction. The user becomes the medium of motion in a serene universe: each pinch of the finger creates expanding water ripples that can be dragged through space. At the center, a softly breathing planet gently responds to the nearby ripples, adding a sense of life and presence.

The design is inspired by the following themes

Meditative movement and breathing

human-computer co-creation

celestial forms and gravity fields

The main goal of the design is to provide poetic interactions with minimal user interface, relying on natural gestures to explore the digital universe.

Functional Features

Hand tracking using ml5's HandPose model

Dynamic ripple generation through pinch gestures (index finger + thumb)

Drag the ripples with your hand

Center planet breathes and changes color over time

Visual reaction of the planet as the ripple passes nearby

Background camera image with translucent effect

Full screen toggle button for immersive experience

Floating particles as environmental movement elements

Technical details

Gesture + Interaction

The webcam is used to detect the user's hands.

When the tip of the index finger and the tip of the thumb are close enough to each other, a ripple is created at that location.

When the ripple is close enough to the pinch point and stays pinched, the user can drag the ripple.

Ripples

Each ripple is a multi-ring animation with glowing edges and a fade-out time.

Ripples can be created by pinching multiple times in succession.

Dragging is handled by hand proximity logic and only one ripple can be dragged per hand.

Planets

Located in the center of the canvas.

Has a dynamic radius based on sinusoidal breathing motion.

Constantly changes color using HSB hue oscillations.

As the ripple approaches it, it gently rotates, simulating a response to gravitational interactions.

Floating Particles

To add depth and vibrancy, a layer of ambient floating particles is added.

The particles move in a circular motion from the bottom up.

Adds a sense of serenity and vibrancy to the background.

Creative Direction and Aesthetics

The color palette leans towards cooler tones: blues, purples, and teals - evoking a deep space or underwater vibe. All movements are fluid and organic, designed to create a soothing meditative effect.

The planet pulsates with a breath-like rhythm that mimics the vibrancy of life, while its ever-changing hue suggests that it is reacting to an intangible environment, symbolizing an emotional or cosmic state.

The absence of a traditional user interface (buttons, sliders) reinforces intuitive exploration, leaving room for the user's movements to speak directly to the canvas.

Installation and Deployment

Run locally using a basic HTML/JS environment or upload to any platform that supports p5.js (e.g. OpenProcessing, p5.js Web Editor, GitHub Pages).

Required libraries:

p5.js

p5.dom.js

ml5.js

Make sure your browser allows webcam access.

Works best on desktop/laptop (due to webcam and screen size).

Future Improvements

Add audio feedback (e.g. sound when ripples hit planets)

Add more celestial bodies with different gravity effects

Enable multi-user interaction (split screen or remote webcam input)

Use integrated touch support for phones/tablets

Allow users to record/export interactive videos

Credits and Tools

p5.js: for rendering and interaction

ml5.js: for easy-to-use machine learning in the browser

Webcam: for hand tracking input

Visual design and implementation by Luka Luo
