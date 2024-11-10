# App Structure

## Timeline

This app allows users who are animators to plan a motion. Everything created in the viewport of this app is placed on a timeline listing frames vertically.

Layers are shown horizontally next to each other.

The app saves the timeline and all Layers and Motion Blocks it contains to the local storage of the browser and to a cloud server for logged in Patreon supporters.

### Timeline Options

* Starting Frame (number of the first frame on the timeline)
* Add Layer

## Layer

A timeline can hold multiple layers. The layers contain multiple Motion Blocks stacked vertically back to back.

### Layer Options

* Name
* Icon
* Delete layer
* Add motion (below last motion of the layer)
* Drag and drop handle for changing the order

## Motion Block

A Motion Block shows the length and spacing pattern of a motion depending on what options are set. The visual representation is similar to a traditional timing chart indicating the spacing through Motion Segments along a vertical line.

Motion Blocks must be placed directly below each other. The only way to space them out across the timeline is to put a Motion Block of the type "Hold" in between. This ensures that even held poses can have notes and are easy to convert e.g. to a moving hold by switching the motion type.

### Motion Block Options

* Delete motion
* Drag and drop handle for changing the order
* Segments: Integer 0 - 50
* Motion Type: Ease Out, Ease In, Constant, Hold
* Pose Type: Key, Breakdown, Anticipation, Overshoot
* Steps: Ones, Twos, Threes, Fours
* Favor: Start, End, Both
* Notes: Text field

## Motion Segments

Motion segments are placed automatically along a vertical line inside the Motion to indicate the spacing pattern of inbetweens resulting from the chosen motion type.