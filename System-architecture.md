The current deployment with `docker-compose` launches four services:
* NGINX proxy server that forwards all requests to Flask over a socket
* Flask, which exposes two endpoints
* A Postgres database
* A [gRPC](https://grpc.io/docs/) service written in golang that searches over indexed data

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/architecture.svg?sanitize=true)

Flask exposes two endpoints:
* POST /index
* GET /search

Users can POST a piece in symbolic 

Messages between Flask and the searching service are sent using [protocol buffers](https://developers.google.com/protocol-buffers/).
The definitions for these messages are found in the `proto/` subfolder, and the `Makefile` has targets for generating python and golang code from these protobuf definitions.

two databases / two flavours of data we're storing, "Data Storage"

search algorithm
Once the query has been received by the flask application, a search request is made to the dedicated Search micro-service, which loops through all pieces in its data store and makes an FFI call to a [music retrieval algorithm](https://ieeexplore.ieee.org/document/6012173) implemented in C. The results of each search are returned by the microservice to the Flask application, where they are sorted and filtered.

(GRPC)

indexing

highlighted excerpts