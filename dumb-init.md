## dumb-init

### debian

```
ENV DUMB_INIT_VERSION=1.2.0
RUN apt-get update && \
    apt-get install -y wget && \
    wget https://github.com/Yelp/dumb-init/releases/download/v${DUMB_INIT_VERSION}/dumb-init_${DUMB_INIT_VERSION}_amd64.deb && \
    dpkg -i dumb-init_${DUMB_INIT_VERSION}_amd64.deb && \
    rm dumb-init_${DUMB_INIT_VERSION}_amd64.deb && \
    rm -rf /var/lib/apt/lists/*
ENTRYPOINT ["/usr/bin/dumb-init"]
```