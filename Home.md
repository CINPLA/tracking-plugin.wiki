# Welcome to the tracking-plugin wiki!

The tracking-plugin repository contains everything you need to integrate animal tracking in open-field experiments in the Open Ephys system (http://www.open-ephys.org/). We also provide a Bonsai script (http://bonsai-rx.org/)  to extract LED position from a Pointgrey camera and input the tracking data in the Open Ephys GUI.

## Installation
To install the plugin, copy the Tracking folder in the `Sources/Plugins` folder of the Open Ephys GUI and follow these steps:  [Installation - Open Ephys GUI](https://open-ephys.atlassian.net/wiki/spaces/OEW/pages/491544/Installation)

## Tracking plugins

### Tracking Port
The Tracking Port plugin allows to stream tracking data into the GUI. The data are streamed from an OSC (Open Sound Message) server and each packet contains 4 floats: x, y positions, width, and height of the field.
Add and delete new sources using the `+` and `-` buttons. Set the port, address, and choose the color from the dropdown list of colors available.

Note that the Tracking Port only support 'localhost' at the moment.

[[https://github.com/CINPLA/tracking-plugin/blob/master/Wiki/images/trackingport.png]]

### Tracking Visualizer
The Tracking Visualizer displays the tracking data received from the Tracking Port (or any other plugin sending Tracking Data binary events) in real-time. The available Tracking Data sources are shown in the `Sources` list box on the left and multiple selection is allowed. The `clear` button clears the path trajectories. Note that by clicking the `clear` button the data are not lost, as they are saved by the Tracking Port plugin.

In the figure we show a simulated spiral-like trajectory.

[[https://github.com/CINPLA/tracking-plugin/blob/master/Wiki/images/trackvisualizer.png]]

### Tracking Stimulator
The Tracking Stimulator plugin allows to perform tracking-based closed-loop experiments. It is originally design to stimulate place cells and grid cells inside or outside their field with electrical or optogenetics stimulation.

The user can manually draw, drag, resize (double click), copy (`ctrl+c`), paste (`ctrl+v`), and delete (`del`) circles, or can input circles information (x_position, y_position and radius - from 0 to 1) using the editable labels on the right. Each circle can be inactivated using the `ON` toggle button.

On the top right, the user can decide which source to track - `Input source` dropdown list - and which TTL output channel to trigger - `Output channel` dropdown list - when the current position is within the selected circles.

Stimulation is triggered **ONLY** when the toggle button in the editor (bottom left) is set to ON.

When within the selected circles, the tracking cue becomes red and TTL events are generated on the selected `Output channel`. There are two operation modes controlled by the buttons `UNIFORM` - `GAUSS`:

- **UNIFORM** stimulation: a TTL train with a constant frequency `fmax` (user-defined) is generated when the position is within selected regions. In this mode, the colors of the circles are uniformly orange/yellow.

[[https://github.com/CINPLA/tracking-plugin/blob/master/Wiki/images/stimuni.png]]

- **GAUSSIAN** stimulation: the frequency of the TTL train is gaussian modulated. When the position is in the center of each circle, the frequency is `fmax`, when it is on the border of a circle the frequency is `sd` * `fmax`. In the case displayed in the following figure, the frequency in the center is 2 Hz and the frequency on the borders is 0.5 * 2 = 1 Hz. In this mode, the colors of the circles are graded, darker in the center and lighter on the borders.

[[https://github.com/CINPLA/tracking-plugin/blob/master/Wiki/images/stimgauss.png]]

## Bonsai

## Python