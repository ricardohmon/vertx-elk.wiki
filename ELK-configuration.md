To fully take advantage of the ELK stack, we need to configure each of the individual components, namely Logstash, Elasticsearch and Kibana.

## Logstash
Logstash is the component within the ELK stack that is in charge of aggregating the logs from each of the sources and forwarding them to the Elasticsearch instance.   
Configuring Logstash is straightforward with the help of the specific input and output plugings for Beats and Elasticsearch, respectively. However, we can further adapt it to our Vert.x applications by specifying the format of our logs so they can be split into fields that can be better indexed by Elasticsearch.  
The grok filtering plugin comes handy in this situation. This plugin allows to declare the logs format using predefined and customized patterns allowing to declare new fields from the information extracted from each log line. In the following block, we instruct Logstash to recognize our Log4j pattern inside a `message` field, which contains the log message shipped by Filebeat. After that, the date filtering plugin parses the timestamp field extracted in the previous step and replaces it for the timestamp that Filebeat inserted when it read the log output file.

    filter {
      grok {
        break_on_match => false
        match =>  [ "message", "%{LOG4J}"]
      }
      date{
        match => [ "timestamp_string", "ISO8601"]
        remove_field => [ "timestamp_string" ]
      }

The Log4j pattern is not included within the Logstash configuration, however, we can specify it using predefined data formats shipped with Logstash and adapt it to the specific log formats defined in our application, as shown next:

    # Pattern to match our Log4j format
    SPACING (?:[\s]+)
    LOGGER (?:[a-zA-Z$_][a-zA-Z$_0-9]*\.)*[a-zA-Z$_][a-zA-Z$_0-9]*
    LINE %{INT}?
    LOG4J %{TIMESTAMP_ISO8601:timestamp_string} %{LOGLEVEL:log_level}%{SPACING}%{LOGGER:logger_name}:%{LINE:loc_line} - %{JAVALOGMESSAGE:log_message}
## Elasticsearch
Elasticsearch is the central component that enables the log indexing and querying capabilities to the whole stack. To take the most advantage of Elasticsearch, we can provide an indexing template of our incoming logs, which can help to optimize the storage and match our query requirements.  
An example of this template is contained in the example and it is provided to Elasticsearch by Logstash.

## Kibana
Although we could fetch all our logs from Elasticsearch through its API, Kibana is a powerful component that allows a more friendly query and visualization.
Our Vert.x based example ships with a sample Dashboard that combines a set of visualizations that provides insight from the log messages according to their level, originating machine, and logger information.