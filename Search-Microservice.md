The search [gRPC](https://grpc.io/) microservice is written in golang and has an internal database to store an indexed copy of the pieces held in the Postgres database.
The service accepts a `SearchRequest` protobuf message consisting of many `Note` messages. It then executes a search against the indexed data in the database by calling an algorithm through an FFI layer. 
The algorithm performing this sequential search is written in C, hosted at https://github.com/davidgarfinkle/helsinki-ttwi. It is an implementation of the "Most Compact Partial Occurrence" algorithm described in the following paper, <https://www.computer.org/csdl/proceedings-article/icme/2011/06012173/12OmNrAMEPZ>

This search algorithm:
* considers only notes and ignores rests
* considers notes as 2-dimensional points of pitch and rhythmic offset (measured in absolute # of quarter notes since the beginning of the piece)
* collapses all voices into a single line
* finds all transpositions of a query
* ignores rhythmic differences
