The search algorithm thinks of notes as two-dimensional points, where the X axis is a note's [offset](https://web.mit.edu/music21/doc/moduleReference/moduleBase.html?highlight=offset#music21.base.Music21Object.offset) (measured in [quater notes](https://web.mit.edu/music21/doc/moduleReference/moduleDuration.html)) and the Y axis represents a note's chromatic pitch.

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/point_set_representation.png?sanitize=true)

Then, the algorithm finds an *occurrence* of your query if the 2-D notes representing your musical query can be translated up or down and/or stretched in or out, so that they line up with some 2-D points in the database.