The search algorithm thinks of notes as two-dimensional points, where the X axis is a note's [offset](https://web.mit.edu/music21/doc/moduleReference/moduleBase.html?highlight=offset#music21.base.Music21Object.offset) (measured in [quater notes](https://web.mit.edu/music21/doc/moduleReference/moduleDuration.html)) and the Y axis represents a note's chromatic pitch.

For example, an excerpt from Schubert's *Der Leiermann* is shown first in sheet music, then its two-dimensional reduction.

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/geometric_search/leiermann.mscz.png?sanitize=true)

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/geometric_search/leiermann.pointset.png?sanitize=true)

Now consider "Query A", a monophonic line we'd like to investigate.

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/geometric_search/lemstrom_query_a.png?sanitize=true)

As a pointset, it looks like this:

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/geometric_search/lemstrom_query_a.pointset.png?sanitize=true)

The search algorithm will find an *occurrence* of Query A where the 2-D pointset can be translated up / down or stretched in / out, so that the Query A pointset lines up in the *Der Leiermann* pointset.

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/geometric_search/query_a_on_leiermann.pointset.edited.png?sanitize=true)

Because these pointsets are only two-dimensional, the duration of the query is ignored when finding occurrences. The only effect a note's duration has is to delay the offset of a subsequent note.


For example, check out the queries on the right hand side:

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/lemstrom_query_examples.png?sanitize=true)

Each query is found in the piece on the left hand side, with the occurrence outlined by purple arrows.

The six queries arise from transformations on a single model (A): first, we remove one note (B); then, we augment the rhythm (C); then we augment the rhythm and remove a note (D); then we warp the rhythm (E); then we warp the rhythm and remove a note (F).
Notice that, even though the final note of the queries (right hand side) doesn't have the same duration as the final note in the matched occurrence (left hand side), it will still find an occurrence because notes are 2-dimensional objects: duration is ignored.

The search algorithm will find anything like the bottom right corner: notes are missing, and the rhythm is warped. Also, chromatic transpositions are allowed too. You can then use the filters to refine what you're looking for.