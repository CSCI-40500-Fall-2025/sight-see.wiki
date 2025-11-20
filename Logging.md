# Logging Strategy
The application backend uses Spring Boot, which by default implements Logback for logging. Logback is a common framework for Java. It has five logging levels, four of which we used:
* Error: problem that requires immediate intervention. We used this for errors in creating/deleting data, errors in retrieving all data to populate the frontend, and failures during tests.
   * [Example](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/23ec8442a439fe648e4cd2a2db4c2701a9df3d14/sightsee-backend/src/main/java/io/github/CSCI_40500_Fall_2025/sightsee/sightsee_backend/controller/PostController.java#L56-L57)
* Warn: unexpected behavior that should be addressed but will not break the application. We used this mostly when individual data retrieval failed for some reason other than being absent from the database.
   * [Example](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/23ec8442a439fe648e4cd2a2db4c2701a9df3d14/sightsee-backend/src/main/java/io/github/CSCI_40500_Fall_2025/sightsee/sightsee_backend/controller/UserController.java#L69)
* Info: normal but interesting event. This was used to log data creation and deletion, when individual data were not retrieved because they were not being found in the database according to the search field (e.g. email, which the user might not have set), and for successes during tests.
   * [Example](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/23ec8442a439fe648e4cd2a2db4c2701a9df3d14/sightsee-backend/src/main/java/io/github/CSCI_40500_Fall_2025/sightsee/sightsee_backend/controller/PostController.java#L72)
* Debug: event that is uninteresting but may be useful for debugging. We used this to log successful data retrieval.
   * [Example](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/23ec8442a439fe648e4cd2a2db4c2701a9df3d14/sightsee-backend/src/main/java/io/github/CSCI_40500_Fall_2025/sightsee/sightsee_backend/controller/UserController.java#L38)

CI run logs:
* [UserController and UserControllerTest](https://github.com/CSCI-40500-Fall-2025/sight-see/actions/runs/19524326664/job/55893873730#step:5:270)
* [PostController and PostControllerTest](https://github.com/CSCI-40500-Fall-2025/sight-see/actions/runs/19524326664/job/55893873730#step:5:308)