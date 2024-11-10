# App Structure

## Timeline

This app allows users who are animators to plan a motion. Everything created in the viewport of this app is placed on a timeline listing frames vertically.

Layers are shown horizontally next to each other.

The app saves the timeline and all Layers and Motions it contains to the local storage of the browser and to a cloud server for logged in Patreon supporters.

### Timeline Options

* Starting Frame (number of the first frame on the timeline)
* Add Layer

## Layer

A timeline can hold multiple layers. The layers contain multiple motions stacked vertically.

### Layer Options

* Name
* Icon
* Delete layer
* Add motion (below last motion of the layer)
* Drag and drop handle

## Motion

A Motion block shows the length and spacing pattern of a motion depending on what options are set. The visual representation is similar to a traditional timing chart indicating the spacing through motion segments along a vertical line.

### Motion Options

* Delete motion
* Drag and drop handle
* Segments: Integer 0 - 50
* Motion Type: Ease Out, Ease In, Constant, Hold
* Steps: Ones, Twos, Threes, Fours
* Favor: Start, End, Both

## Motion Segments

Motion segments are placed automatically along a vertical line inside the Motion to indicate the spacing pattern resulting from the chosen motion type.