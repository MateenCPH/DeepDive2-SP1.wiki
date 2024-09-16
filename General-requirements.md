1. You are supposed to build part of a small backend, that can store and retrieve information about movies. The backend should be able to store information about movies, actors, genres, and directors. The backend should fetch movie data from the TMDb API (The Movie Database API).

2. After fetching data from the TMDb API, the backend should store the data in a database. The database should be built using JPA. It’s okay the run the fetching methods and data storing form a main-method. Once it works, it’s a once-only operation.

3. The JPA part should be implemented using Entities and DTOs. - The DTOs should be used to convert the movie json from the TMDb API with Jackson. - Also, the DTO’s should be used as return types and arguments for the DAO methods. This means that the DTOs should be used to transfer data between the service layer / Main / tests methods, and the DAO layer.

4. You should write DAO CRUD methods for the entities. The DAO methods should be implemented using JPA. You will also need to implement a service layer that uses the DAO methods.

          ![image](https://github.com/user-attachments/assets/00326e48-e1e2-46a9-a22d-80487c97f40b)


5. You should write enough tests to cover the functionality of the backend. The tests should be written using JUnit and test containers.

6. Use as many of the concepts you have learned as possible as functional programming, streams, lambdas, generics, JPA, Lombok etc.

7. Share the code on Github for each group, and make sure that the code is well documented and that the code is clean and readable.