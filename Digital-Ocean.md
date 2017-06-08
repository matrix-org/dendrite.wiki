Installing On Digital Ocean
===========================

```go
set -eux

export DEBIAN_FRONTEND=noninteractive

apt-get update
adduser --disabled-password --gecos "" dendrite || true

# Setup a firewall
iptables -F
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 8008 -j ACCEPT
iptables -A INPUT -p tcp --dport 8448 -j ACCEPT
iptables -A INPUT -j REJECT

ip6tables -F
ip6tables -A INPUT -i lo -j ACCEPT
ip6tables -A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
ip6tables -A INPUT -p tcp --dport 22 -j ACCEPT
ip6tables -A INPUT -p tcp --dport 8008 -j ACCEPT
ip6tables -A INPUT -p tcp --dport 8448 -j ACCEPT
ip6tables -A INPUT -j REJECT

apt-get install iptables-persistent -y

iptables-save > /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6

# Install postgresql.
apt-get install -y postgresql
su - postgres <<EOF
createuser dendrite
createdb dendrite
EOF

# Install java.
apt-get install -y openjdk-8-jre-headless

# Install go.
GOVERSION="go1.8.1"
wget "https://storage.googleapis.com/golang/$GOVERSION.linux-amd64.tar.gz" -O"$GOVERSION.tgz"
mkdir "/usr/local/$GOVERSION"
tar -C "/usr/local/$GOVERSION" --strip-components 1 -xf "$GOVERSION.tgz"
chmod -R a+rX /usr/local/$GOVERSION/
ln -snf "/usr/local/$GOVERSION" "/usr/local/go"
```

```go

set -eux

: ${SERVER_NAME:=localhost}
: ${BRANCH:=master}

export GOPATH=$HOME
export PATH=$PATH:/usr/local/go/bin
export PGHOST=/var/run/postgresql
export ZOOKEEPER_URIS="localhost:2181"
export KAFKA_URIS="localhost:9092"
export DATABASE="dbname=dendrite"
export TOPIC_INPUT_ROOM_EVENT=room.input
export TOPIC_OUTPUT_ROOM_EVENT=room.output
export KAFKA_HEAP_OPTS="-Xmx128M -Xms128M"
export SERVER_NAME

# Download dendrite
cd $HOME
test -d dendrite || git clone https://github.com/matrix-org/dendrite
cd dendrite
git fetch
git checkout $BRANCH
git pull

# Build it
go get github.com/constabulary/gb/...
$HOME/bin/gb build

# Install and run kafka
MIRROR=http://mirror.ox.ac.uk/sites/rsync.apache.org/kafka/0.10.2.0/kafka_2.11-0.10.2.0.tgz

# Only download the kafka if it isn't already downloaded.
test -f kafka.tgz || wget $MIRROR -O kafka.tgz
# Unpack the kafka over the top of any existing installation
mkdir -p kafka && tar xzf kafka.tgz -C kafka --strip-components 1

echo "delete.topic.enable=true" >> kafka/config/server.properties

kafka/bin/zookeeper-server-start.sh -daemon kafka/config/zookeeper.properties

KAFKA_HEAP_OPTS="-Xmx1G -Xms1G" \
kafka/bin/kafka-server-start.sh -daemon kafka/config/server.properties


kafka/bin/kafka-topics.sh --zookeeper "$ZOOKEEPER_URIS" --create \
    --topic $TOPIC_INPUT_ROOM_EVENT --replication-factor 1 --partitions 1

kafka/bin/kafka-topics.sh --zookeeper "$ZOOKEEPER_URIS" --create \
    --topic $TOPIC_OUTPUT_ROOM_EVENT --replication-factor 1 --partitions 1

# Setup keys.
test -f server.key || openssl req -x509 -newkey rsa:4096 -keyout server.key -out server.crt -days 365 -nodes -subj /CN=$(hostname)

export TLS_FINGERPRINT=$(openssl x509 -noout -fingerprint -sha256 -inform pem -in server.crt | python3 -c \
    'import base64; print(base64.b64encode(base64.b16decode(input()[19:].replace(":",""))).decode("utf8").rstrip("="))'\
)

test -f server.ed25519 || python3 -c \
    'import base64; r = lambda n: base64.b64encode(open("/dev/urandom", "rb").read(n)).decode("utf8").rstrip("="); print("ed25519:"+r(4), r(32))' \
    > "server.ed25519"

export SERVER_KEY="$(cat server.ed25519)"

# Start the room server
BIND_ADDRESS=:7777 bin/dendrite-room-server &
export ROOMSERVER_URL=http://localhost:7777

# Start the federation API server
BIND_ADDRESS=:7779 bin/dendrite-federation-api-server &

# Start the federation API proxy
bin/federation-api-proxy --bind-address ":8448" \
    --federation-api-url "http://localhost:7779" &

# Start the client API server
export CLIENTAPI_OUTPUT_TOPIC=$TOPIC_INPUT_ROOM_EVENT
BIND_ADDRESS=:7778 bin/dendrite-client-api-server &

# Start the sync API server
cat > sync-server-config.yaml <<EOF
consumer_uris: ["$KAFKA_URIS"]
roomserver_topic: "$TOPIC_OUTPUT_ROOM_EVENT"
roomserver_url: "$ROOMSERVER_URL"
database: "$DATABASE"
server_name: "$SERVER_NAME"
EOF
bin/dendrite-sync-api-server --config sync-server-config.yaml --listen ":7776" &

# Start the media API server
cat > media-server-config.yaml <<EOF
database: "$DATABASE"
server_name: "$SERVER_NAME"
dynamic_thumbnails: true
base_path: "media"
max_file_size_bytes: 10485760
EOF
bin/dendrite-media-api-server --config media-server-config.yaml --listen ":7780" &

# Start the client API proxy
bin/client-api-proxy --bind-address ":8008" \
    --client-api-server-url "http://localhost:7778" \
    --media-api-server-url "http://localhost:7780" \
    --sync-api-server-url "http://localhost:7776" &
```

