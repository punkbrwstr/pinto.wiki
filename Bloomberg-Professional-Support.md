Pinto includes a supplier function that downloads historical data from the Bloomberg Professional API.  This function has been segregated into a separate project called pinto-extras because the Bloomberg API Java library is not available in the public Maven repository.  

To compile Pinto with Bloomberg support you need:

 1. Download library (v.3.8.8.2) from [Bloomberg labs](https://www.bloomberglabs.com/api/libraries/).  
 2. Install jar file into local Maven repository ```mvn install:install-file -Dfile=blpapi-3.8.8-2.jar -DgroupId=com.bloombergblp -DartifactId=blpapi -Dversion=3.8.7.2 -Dpackaging=jar```
 3. Compile from the pinto directory ```mvn compile```

To launch the Pinto interpreter with Bloomberg support enabled:
 ``` mvn exec:java -pl pinto-extras```
