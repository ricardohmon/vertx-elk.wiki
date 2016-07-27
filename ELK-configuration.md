To take fully advantage of the ELK stack with respect to Vert.x and our app logs, we need to configure each of the individual components, namely Logstash, Elasticsearch and Kibana.

## Logstash
Logstash is the component within the ELK stack that is in charge of aggregating the logs from each of the sources and forwarding them to the Elasticsearch instance.   
Configuring Logstash is straightforward with the help of the specific input and output plugings for Beats and Elasticsearch, respectively. 
In the app logging configuration [section](https://github.com/ricardohmon/vertx-elk/wiki/App-side-configuration) we saw that we delegate the shipping job to Filebeat arguing that it can be easily coupled with Logstash. Now, we see that this can be done by just specifying Beat as the input plugin and set the parameters needed to be reached by our shippers (listening port, ssl key and certificate location).

    input {
      beats {
        port => 5044
        ssl => true
        ssl_certificate => "/etc/pki/tls/certs/logstash-beats.crt"
        ssl_key => "/etc/pki/tls/private/logstash-beats.key"
      }
    }

Now that we are ready to receive logs from the app, we can use Logstash filtering capabilities to specify the format of our logs and extract the fields so they can be indexed more efficiently by Elasticsearch.  
The grok filtering plugin comes handy in this situation. This plugin allows to declare the logs format using predefined and customized patterns based in regular expressions allowing to declare new fields from the information extracted from each log line. In the following block, we instruct Logstash to recognize our Log4j pattern inside a `message` field, which contains the log message shipped by Filebeat. After that, the date filtering plugin parses the timestamp field extracted in the previous step and replaces it for the timestamp that Filebeat placed when it read the log output file.

    filter {
      grok {
        break_on_match => false
        match =>  [ "message", "%{LOG4J}"]
      }
      date{
        match => [ "timestamp_string", "ISO8601"]
        remove_field => [ "timestamp_string" ]
      }
    }

The Log4j pattern is not included within the Logstash configuration, however, we can specify it using predefined data formats shipped with Logstash and adapt it to the specific log formats defined in our application, as shown next:

    # Pattern to match our Log4j format
    SPACING (?:[\s]+)
    LOGGER (?:[a-zA-Z$_][a-zA-Z$_0-9]*\.)*[a-zA-Z$_][a-zA-Z$_0-9]*
    LINE %{INT}?
    LOG4J %{TIMESTAMP_ISO8601:timestamp_string} %{LOGLEVEL:log_level}%{SPACING}%{LOGGER:logger_name}:%{LINE:loc_line} - %{JAVALOGMESSAGE:log_message}

## Elasticsearch
Elasticsearch is the central component that enables the efficient indexing and real-time search capabilities of the stack. To take the most advantage of Elasticsearch, we can provide an indexing template of our incoming logs, which can help to optimize the data storage and match the queries issued by Kibana at a later point.  
In the example below, we see a index template that would be applied to any index matching the pattern `_filebeat-*_`. Additionally, we declare our new log fields `_type_`, `_host_`, `_log_level_`, `_logger_name_`, and `_log_message_`, which are set as `_not_analyzed_` except for the last two that are set as `_analyzed_` allowing to perform queries based on regular expressions and not restricted by querying the full text. In the example, Logstash is configured to manage the log templates supplied to Elasticsearch.

    {
      "mappings": {
        "_default_": {
          "_all": {
            "enabled": true,
            "norms": {
              "enabled": false
            }
          },
          "dynamic_templates": [
            {
              "template1": {
                "mapping": {
                  "doc_values": true,
                  "ignore_above": 1024,
                  "index": "not_analyzed",
                  "type": "{dynamic_type}"
                },
                "match": "*"
              }
            }
          ],
          "properties": {
            "@timestamp": {
              "type": "date"
            },
            "offset": {
              "type": "long",
              "doc_values": "true"
            },
            **"type": { "type": "string", "index": "not_analyzed" }**,
            **"host": { "type": "string", "index": "not_analyzed" }**,
            **"log_level": { "type": "string", "index": "not_analyzed" }**,
            **"logger_name": { "type": "string", "index": "analyzed" }**,
            **"log_message": { "type": "string", "index": "analyzed" }**
          }
        }
      },
      "settings": {
        "index.refresh_interval": "5s"
      },
      **"template": "filebeat-*"*
    }

## Kibana
Although we could fetch all our logs from Elasticsearch through its API, Kibana is a powerful component that allows a more friendly query and visualization.
Besides the option to query our index data through the available index field names and search boxes allowing typing specific queries, Kibana provides the option to create our own Visualizations and Dashboards. Combined, they represent a powerful way to display data and gain insight in a customized manner.
Our Vert.x app example ships with a sample Dashboard that combines a set of visualizations that provides insight from the log messages according to their level, originating machine, and logger information.