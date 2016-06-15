The first step to forwarding the logs from our Vert.x app to the ELK stack involves deciding the method to ship them, we will delegate this job to Filebeat, a lightweight log data shipper which seamlessly couples Logstash, our gateway to the ELK stack.  
Filebeat's job is to read log files line by line and ship them, hence, besides configuring Filebeat to do this job, we need to define the output of our app logs and the format it will contain.  
The configuration shown next is done in each of the machines that represent a source of logs.

## App logging configuration
As described in the Vert.x [documentation](http://vertx.io/docs/vertx-core/java/#_logging), a different logging framework can be used as an alternative to the default JUL implementation. The Log4j framework is the alternative used in this example and it can be configured without modifying our source code.

### Log4j2 Logging
In order to enable Log4j, we take advantage of SLF4j's ability to attach different logging frameworks at runtime, therefore, we declare Log4j's binaries as dependencies in our Maven POM file, together with the SLF4J API. 
Additionally, in Vert.x applications it is important to keep the logging functions asynchronous, therefore, we include the LMAX Disruptor binaries in the classpath, as specified in the Log4J2 [docs](https://logging.apache.org/log4j/2.x/manual/async.html).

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

An additional step to enable asynchronous Log4j logging in Vert.x involves setting two system properties: `vertx.logger-delegate-factory-class-name`, to configure the alternate logging framework; and `Log4jContextSelector`, to instruct Log4J to log asynchronously. These properties are declared in our POM file and passed over as arguments and set as Environment Variables when the Docker image is built and, ultimately, used to launch the application packaged in a _fat jar_.

One last step concerning Log4j configuration involves specifying the format of the Log output. The option followed in our example is through xml files placed in the Resources folder of the application, which will be automatically read by the logging framework at runtime. Inside this configuration, we set our logs to be saved to a filesystem path that will be required by Filebeat.

## Filebeat configuration
Now that we have configured the log output of our Vert.x application to be stored in the file system, we delegate to Filebeat the work of forwarding the logs to the Logstash instance.  
In the example scenario, Filebeat is configured via a YAML file with the logs output location and the pattern to interpret multiline logs (i.e., stack traces). Also, the Logstash output plugin is configured with the host location and secured using the certificate from the machine hosting Logstash. We set the document_type to the type of instance that this log belongs, which could later on help us while indexing our logs inside Elasticsearch.

    filebeat: 
      prospectors: 
        - 
          document_type: trader_dashboard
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
          insecure: false
          certificate_authoritites:
            - /etc/pki/tls/certs/logstash-beats.crt