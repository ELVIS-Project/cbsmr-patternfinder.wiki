# Content-based symbolic music retrieval (CBSMR) Wiki

This wiki will overview the CBSMR system built to integrate with SIMSSADB as part of the ELVIS-project.

This system will search a corpus of sheet music by its content using a written musical query and return highlighted excerpts of the sheet music where the query was found.

### Dependencies
This project is built on top of notable music processing software mentioned here:
* [verovio humdrum viewer](https://verovio.humdrum.org/) in the front-end web application to let users type out their queries
* [music21](https://web.mit.edu/music21/) to parse a variety of symbolic music encodings