
# Overview
Welcome to the entire **developer documentation** for the Company 2 Scheduler! 

The Scheduler is a web-app complete with a user facing frontend, backend for data storage and algorithm 1 and 2 packages tasked with scheduling a full university year of courses. 


![alt text](https://github.com/seng499-company2/Documentation/blob/main/imgs/Scheduler%20System%20Architecture.png)

Frontend has the purpose of generating a browser friendly GUI that allows users to interact with the application and visualize its features. Interaction are that use data or need processing are forwarded to the backends REST API via HTTTP requests. 

The purpose of backend is data storage and fetching, as well as integrating with algorithms 1 and 2. Backend hosts the REST API which allows frontend to communicate with the database without actually querying it directly. The API also allows frontend to send a request to generate a schedule which is what algorithm 1 and 2 do.

Algorithm 1 has the purpose of generating a valid schedule based on a selected list of inputs such as courses and professors. Algorithm 1 is simply a package imported by the backend and therefore is run on the backend infrastructure. 

Algorithm 2 has the purpose of generating class capacities and max capacities for a given schedule. Algorithm 2 is also a package imported by backend and therefore is also run on the backend infrastructure. 

The technical documentation for the project can be found in the following wiki pages:

[[Frontend|Frontend]]

[[Backend|Backend]]

[[Algorithm 1|Algorithm 1]]

[[Algorithm 2|Algorithm 2]]

[[API Specification: Users |API Specification: Users]]

[[API Specification: Courses |API Specification: Courses]]

[[API Specification: Preferences |API Specification: Preferences]]

[[API Specification: Schedule |API Specification: Schedule]]

[[Integration|Integration]]
