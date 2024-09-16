1. We would like to be able to see a list of all movies that a particular actor has been part of.

2. We would like to be able to see a list of all movies that a particular director has directed.

3. Make the backend able to fetch data again - and check if there are new movies in the TMDb API. If there are new movies, add them to the database. If there are movies that are no longer in the TMDb API, remove them from the database.

4. Fetch the movies from the TMDb API in parallel (more pages at the same time) by using Futures. Make sure to limit the number of parallel requests to the TMDb API. You can use the ExecutorService class to do this.