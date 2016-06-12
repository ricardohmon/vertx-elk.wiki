To take fully advantage of the ELK stack, we need to configure each of the individual components, namely Logstash, Elasticsearch and Kibana.

## Logstash
Logstash is the component within the ELK stack that is in charge of aggregating the logs from each of the sources and forwarding them to the Elasticsearch instance.   
Configuring Logstash is straightforward with the help of Beats and Elasticsearch input/output plugins. However, we can further adapt it to our Vert.x applications by specifying the format of our logs so they can be split into fields that can be better indexed by Elasticsearch

## Elasticsearch
Elasticsearch is the central component that enables the log indexing and querying capabilities to the whole stack. To take the most advantage of Elasticsearch, we can provide an indexing template of our incoming logs, which can help to optimize the storage and match our query requirements.  
An example of this template is contained in the example and it is provided to Elasticsearch by Logstash.

## Kibana
Although we could fetch all our logs from Elasticsearch through its API, Kibana is a powerful component that allows a more friendly query and visualization.
Our Vert.x based example ships with a sample Dashboard that combines a set of visualizations that provides insight from the log messages according to their level, originating machine, and logger information.