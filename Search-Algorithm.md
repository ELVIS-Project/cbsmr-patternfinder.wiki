The search mechanism takes the musical query and executes a sequential search against the symbolic music in the database.

The algorithm performing this sequential search is written in C, hosted at https://github.com/davidgarfinkle/helsinki-ttwi.
It is an implementation of the "Most Compact Partial Occurrence" algorithm described in the following paper, <https://www.computer.org/csdl/proceedings-article/icme/2011/06012173/12OmNrAMEPZ>

This search method:
* considers only notes and ignores rests
* considers notes as 2-dimensional points of chromatic pitch and rhythmic offset (measured in absolute # of quarter notes since the beginning of the piece)
* collapses all voices into a single line
* finds all transpositions of a query
* ignores rhythmic differences

include picture examples

include edge-case examples of weird searches