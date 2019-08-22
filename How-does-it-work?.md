![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/architecture.jpg)

https://docs.google.com/presentation/d/1yMIMIDpISksQj8-u9HskXagaE0RtnUCUuZU54yVDyCM/edit#slide=id.g498809f932_0_0
diagram from slide

endpoints, flask

two databases / two flavours of data we're storing, "Data Storage"

search algorithm
Once the query has been received by the flask application, a search request is made to the dedicated Search micro-service, which loops through all pieces in its data store and makes an FFI call to a [music retrieval algorithm](https://ieeexplore.ieee.org/document/6012173) implemented in C. The results of each search are returned by the microservice to the Flask application, where they are sorted and filtered.

(GRPC)

indexing

highlighted excerpts