The search algorithm thinks of notes as two-dimensional points, where the X axis is a note's [offset](https://web.mit.edu/music21/doc/moduleReference/moduleBase.html?highlight=offset#music21.base.Music21Object.offset) (measured in [quater notes](https://web.mit.edu/music21/doc/moduleReference/moduleDuration.html)) and the Y axis represents a note's chromatic pitch.

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/point_set_representation.png?sanitize=true)

Then, the algorithm finds an *occurrence* of your query if the 2-D notes representing your musical query can be translated up or down and/or stretched in or out, so that they line up with the 2-D points in the database. This means that duration is ignored when finding occurrences. The only effect a note's duration has is to delay the offset of a subsequent note.

For example, check out the queries on the right hand side:

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/lemstrom_query_examples.png?sanitize=true)

The original six-note query is modified five times: first, we remove one note; then, we augment the rhythm; then we augment the rhythm and remove a note; then we warp the rhythm; then we warp the rhythm and remove a note.
Notice that in the last row, even though the durations don't 

The search algorithm will find anything like the bottom right corner: notes are missing, and the rhythm is warped. You can then use the filters to refine what you're looking for.