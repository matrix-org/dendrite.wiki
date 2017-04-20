Requirements:
 - Unix-based system (https://kafka.apache.org/documentation/#os)
 - Go 1.7+
 - Postgres 9.5+
 - For Kafka: (n.b. in future we expect to support simpler alternatives to Kafka too)
   - JDK 1.8+ / OpenJDK 1.8+
   - Apache Kafka 0.10.2+ (see https://github.com/matrix-org/dendrite/blob/master/travis-install-kafka.sh for up-to-date version numbers)

Developer Installation:
```
# Assumes Go 1.7 and JDK 1.8 are already installed and are on PATH

# Get the code
$ git clone git@github.com:matrix-org/dendrite.git
$ cd dendrite

# Build it
$ go get github.com/constabulary/gb/...
$ gb build

# Install and start Kafka
$ ./travis-install-kafka.sh
```

