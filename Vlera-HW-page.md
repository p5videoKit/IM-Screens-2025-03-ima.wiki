# Week 1 

I did the set up for the class for the required tools. I created a class repository on github in web and I linked it with github desktop. I also created a copy of all my sketches in p5.js in gitbhub and made a new repository called p5-mirror-vlera

# Week 2

I found a sketch on OpenProcessing that I really liked because of the patterns, so I decided to use it for the homework. I reviewed the code to understand how it was working, and I also modified it to be responsive for any type of screen. Additionally, I added a button that makes the sketch go full screen when pressed. Initially, I forgot to hide the button when it was in full screen mode, but after receiving feedback from the professor in class, I fixed that issue. Now the sketch works well."


# Week 3

Link to my class repo:
https://github.com/vm2291/ims-2025-vlera

Made a github page and edit it to fit the format. 

# Week 4 Final Project Proposal
For my final project, I am thinking to create an interactive kaleidoscope installation using p5VideoKit. The idea is that when people walk past or stand in front of the screen, their live video is mirrored and reflected into a shifting kaleidoscope pattern in real time. As they move, the visuals also move, creating a playful and beautiful effect.

The project will run on a public-facing screen and work without needing anyone to press buttons. It will just react to movement and presence. I plan to use the p5VideoKit library for the main video manipulation and build some of the reflection logic myself in p5.js. If possible, I might use basic hand tracking to trigger small changes, like switching symmetry styles or changing colors.

The goal is to make something simple, calm, and eye-catching that gives people a small moment of joy or curiosity as they pass by.

# Week 5

Received feedback from the professor to narrow down and define the idea for the final project more. Currently working on this and will be updating with any changes. 

# Final Project 

# Reflected Moments

## Concept
**Reflected Moments** 
This project is meant to turn everyday moments like someone walking by or standing in front of a screen into something beautiful. It takes real-time video of people and reflects it into symmetrical shapes, like a digital kaleidoscope. Even though the person might be doing something small, like waving or just passing by, their motion becomes part of an artwork.

The idea is to give people a small, quiet surprise in their day. Their presence alone creates the visuals. It is a way to show that even ordinary movements can become something interesting when reflected and repeated like how a kaleidoscope turns simple pieces into patterns. It turns ordinary gestures like someone simply waving or passing by into shared, symmetric patterns of light and color, so that everyday movement becomes a fleeting piece of public digital art.

It invites viewers to see the beauty in the mundane and experience how simple, anonymous interactions can compose a collaborative kaleidoscope.

## Technologies Used
- **p5.js** (WEBGL)  
- **ml5.js** (PoseNet)  
- **HTML / CSS / JavaScript**

## Key Features & Functions
- **Live Video Texture**  
  The hidden webcam feed is mapped onto triangular wedges emanating from the center.

- **Dynamic Slice Count**  
  Starts at 8 wedges; raising your right hand above your nose randomizes it between 6–10.

- **Hand-Raise Gesture**  
  PoseNet watches your right wrist and nose (confidence > 0.3) to trigger updates only on a clear gesture.

- **Pastel Color Blending**  
  Background and tint values ease 20% toward new RGB targets in the 180–240 range for soft transitions.

- **Responsive Design**  
  Kaleidoscope radius scales to 60% of the smaller window dimension; the canvas resizes on window changes.

- **Fullscreen Toggle**  
  A simple button enters fullscreen mode and hides itself until you exit.