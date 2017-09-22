Welcome to the sonarqube wiki!

This project hosts a Docker file and bunch of libraries that are most commonly used. This covers static code analysis for Java, Web (HTML, CSS, LESS, java script and type script), Android and Objective C.

This includes support for version control systems SVN and GitHub.

This can be built as a docker image and run on any container service. This piece of software can be run on MySQL.

Following are the commands.

docker build -t <IMAGE_NAME>

docker run -p 9000:9000 -e SONARQUBE_JDBC_USERNAME=<username>-e SONARQUBE_JDBC_PASSWORD=admin -e SONARQUBE_JDBC_URL="jdbc:mysql://<hostname>
:<portnumber>/sonarqube?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance" <IMAGE_NAME>