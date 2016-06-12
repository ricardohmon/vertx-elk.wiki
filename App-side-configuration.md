Besides setting up Filebeat to forward our app logs to ELK, we need to configure the format and the destination file in the machine hosting the app.

## App logging configuration
As described in the Vert.x [documentation](http://vertx.io/docs/vertx-core/java/#_logging) a different logging framework can be used as an alternative to the default JUL implementation. The LOG4J framework is one alternative and it can be configured as described next.

### Log4j2 Logging
In order to enable Log4j, its binaries have to be declared as dependencies in our Maven POM file. We are leveraging the use of Log4j through the SLF4J API, hence we declare as dependencies: the SLF4J API, Log4j-SLF4J Bridge, Log4j API and core.   
Additionally, in Vert.x applications it is important to keep the logging functions asynchronous, therefore we include the LMAX Disruptor binaries in the classpath, as specified in the Log4J2 [docs](https://logging.apache.org/log4j/2.x/manual/async.html).

    <dependency>
      <groupId>org.slf4j</groupId>
      <artifactId>slf4j-api</artifactId>
      <version>${slf4j.version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-slf4j-impl</artifactId>
      <version>${log4j2.version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-api</artifactId>
      <version>${log4j2.version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-core</artifactId>
      <version>${log4j2.version}</version>
    </dependency>
    <dependency>
      <groupId>com.lmax</groupId>
      <artifactId>disruptor</artifactId>
      <version>${disruptor.version}</version>
    </dependency>

An additional step to enable asynchronous Log4j logging in Vert.x involves setting two system properties: `vertx.logger-delegate-factory-class-name`, to configure the alternate logging framework; and `Log4jContextSelector`, to instruct Log4J to log asynchronously. These properties are declared in our POM file and passed over as Environment Variables when the Docker image is built and, ultimately, used to launch the application packaged in a _fat jar_.

One last step concerning Log4j configuration involves specifying the format of the Log output. The option followed in our example is through xml files placed in the Resources folder of the application, which will be automatically found by the logging framework at runtime. Within this configuration, we set our logs to be saved to the filesystem to a path that will be required next.

## Filebeat configuration
Now that we have configured our Vert.x application to output the logs to the file system, we leverage to Filebeat the work of forwarding the logs to the Logstash instance.  
In the example, Filebeat is configured via a YAML file with the location where the Vert.x logs are found and the pattern to interpret multiline logs. Also, the Logstash output plugin is configured with the host location and secured using the certificate in the machine hosting Logstash.

    filebeat: 
      prospectors: 
        - 
          document_type: vertx
          paths: 
            - /var/log/vertx.log
          multiline:
            pattern: "^[0-9]+"
            negate: true
            match: after
    output: 
      logstash: 
        enabled: true
        hosts: 
          - elk:5044
        timeout: 15
        tls:
          insecure: true
          certificate_authoritites:
            - /etc/pki/tls/certs/logstash-beats.crt