This section includes examples of functions used in the script and their usage.

### Code breakdown:
**ModDrawCharacterWithFiltering(3, 10, "sprite/normal/iri1_def2_", "1", "right", 1, 160, 0, FALSE, 0, 0, 0, 0, 0, 20, 300, TRUE );**
* 3 is the sprite layer
* 10 is the character's voice folder
* "sprite/normal/iri1_def2_" is the sprite image to use minus the last character
* "1" is which sprite to use if lipsync is disabled
* "right" is the mask that controls the fade-in animation
* 160 is the horizontal coordinates to draw the character at
* 20 is the level that characters are drawn at (if they overlap, the one with a lower level is drawn on top of the other)
* 300 is the speed in milliseconds the sprite fades in
* the last FALSE determines if the system should continue before the sprite finishes drawing (setting it to TRUE allows you to have multiple sprites fading in at once)

