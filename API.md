The system supports two main endpoints: `/index` to add a piece to the database, and `/search` to ask a symbolic-music query. All requests are handled by an nginx container that communicates over UNIX socket to a python-flask application.

To view the API documentation, vist [https://davidgarfinkle.github.io/](https://davidgarfinkle.github.io/)