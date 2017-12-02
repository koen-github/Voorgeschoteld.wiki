# LiveFeedInformation

More about the KV78Turbo api:

http://data.ndovloket.nl/docs/kv78turbo/Documentatie%20KV78%20turbo-0.5.pdf


Live feed information can be retrieved from this place:

http://data.ndovloket.nl/REALTIME.TXT

Subscribe using ZeroMQ to this URL: tcp://pubsub.besteffort.ndovloket.nl:7658

For syntus information use this as subscription: /SYNTUS/KV6posinfo


It make use of GZIP compression, so to decode you have to 'unzip' it.

**Note: the live feed information is IP-connected so will only work when signing a contract with NDovloket**

# Qt
Maybe this will work out for the subscription to NDOvloket:
https://github.com/jonnydee/nzmqt/
