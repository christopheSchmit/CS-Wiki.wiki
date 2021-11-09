Build docker (use DockerFile)		docker build -t cooperlink/services .\m2-connector\m2-services\.
Run docker				docker run -d -p 8090:8080 --name backend cooperlink/services
Show logs in real time			docker logs -f backend
Stop docker				docker stop backend
Remove docker				docker rm backend

Connect to browse directory		docker exec -t -i backend /bin/bash
Copy file 				docker cp backend:/usr/local/tomcat/logs/m2-services.log c:\cs\sources



DockerFile sample :
# This tomcat image allows the usage of installed fonts and is required
# to get the XLS to PDF conversion working
FROM tomcat:9-jdk8

# Increase java memory usage limit
ENV JAVA_OPTS "-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0 -XX:+HeapDumpOnOutOfMemoryError"

# Copy our server configuration
ENV CATALINA_HOME /usr/local/tomcat
COPY ./src/main/resources/tomcat-server.xml $CATALINA_HOME/conf/server.xml

# Copy application WAR in ROOT of tomcat server
RUN rm -rf $CATALINA_HOME/webapps/ROOT
COPY ./target/*.war $CATALINA_HOME/webapps/ROOT.war

# Copy fonts for PDF conversion
RUN mkdir -p /usr/share/fonts
COPY ./src/main/resources/fonts/ /usr/share/fonts
