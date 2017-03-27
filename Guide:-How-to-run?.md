How to run on Linux:

1. Pull the project.
2. Open the Console and go to "tweet-analysis/".
3. Type "mvn package" to create the .jar file in "tweet-analysis/target" folder, which is required by the Web App.
4. From the same directory, type "elasticsearch-5.1.1/bin/elasticsearch" to run Elasticsearch.
5. From the same directory, type "kibana-5.1.1-linux-x86_64/bin/kibana" to run Kibana (after Elasticsearch!!!).
6. Now go to "tweet-analysis/AnalysisDashboardWebApp".
7. In this directory type "node server.js", to start the server. NOTE: It is important to be in the directory specified in Step 6, because relative paths to this directory are used.
8. Then open the browser and go to this address: "127.0.0.1:8081".
9. You should now see the app running and you can type the keyword to search for.

Good luck! :+1: 
