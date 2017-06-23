Installing On Digital Ocean
===========================

```bash
set -eux

export DEBIAN_FRONTEND=noninteractive

apt-get update < /dev/null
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

apt-get install iptables-persistent -y < /dev/null

iptables-save > /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6

# Install postgresql.
apt-get install -y postgresql < /dev/null
su - postgres <<EOF
createuser dendrite
createdb -O dendrite dendrite_account
createdb -O dendrite dendrite_device
createdb -O dendrite dendrite_serverkey
createdb -O dendrite dendrite_mediaapi
createdb -O dendrite dendrite_roomserver
createdb -O dendrite dendrite_syncapi
createdb -O dendrite dendrite_federationsender
EOF

# Install java.
apt-get install -y openjdk-8-jre-headless < /dev/null

# Install go.
GOVERSION="go1.8.1"
wget "https://storage.googleapis.com/golang/$GOVERSION.linux-amd64.tar.gz" -O"$GOVERSION.tgz"
mkdir "/usr/local/$GOVERSION"
tar -C "/usr/local/$GOVERSION" --strip-components 1 -xf "$GOVERSION.tgz"
chmod -R a+rX /usr/local/$GOVERSION/
ln -snf "/usr/local/$GOVERSION" "/usr/local/go"

# Done
```

```bash

set -eux

: ${SERVER_NAME:=localhost}
: ${BRANCH:=master}

export GOPATH=$HOME
export PATH=$PATH:/usr/local/go/bin
export PGHOST=/var/run/postgresql
export ZOOKEEPER_URIS="localhost:2181"
export KAFKA_URIS="localhost:9092"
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

sleep 2

KAFKA_HEAP_OPTS="-Xmx1G -Xms1G" \
kafka/bin/kafka-server-start.sh -daemon kafka/config/server.properties

sleep 2

kafka/bin/kafka-topics.sh --zookeeper "$ZOOKEEPER_URIS" --create \
    --topic $TOPIC_INPUT_ROOM_EVENT --replication-factor 1 --partitions 1

kafka/bin/kafka-topics.sh --zookeeper "$ZOOKEEPER_URIS" --create \
    --topic $TOPIC_OUTPUT_ROOM_EVENT --replication-factor 1 --partitions 1

# Setup keys.
test -f server.key || openssl req -x509 -newkey rsa:4096 -keyout server.key -out server.crt -days 365 -nodes -subj /CN=$(hostname)

test -f matrix.key || python3 > matrix.key <<EOF
import base64;
r = lambda n: base64.b64encode(open("/dev/urandom", "rb").read(n)).decode("utf8");
print("-----BEGIN MATRIX PRIVATE KEY-----")
print("Key-ID:", "ed25519:" + r(3).rstrip("="))
print(r(32))
print("-----END MATRIX PRIVATE KEY-----")
EOF

cat > dendrite.yaml <<EOF
version: v0
matrix:
    server_name: "$SERVER_NAME"
    private_key: "matrix.key"
    federation_certificates: ["server.crt"]
kafka:
    addresses: ["$KAFKA_URIS"]
    topics:
        input_room_event: $TOPIC_INPUT_ROOM_EVENT
        output_room_event: $TOPIC_OUTPUT_ROOM_EVENT
media:
    base_path: media
database:
    account: "dbname=dendrite_account"
    device: "dbname=dendrite_device"
    media_api: "dbname=dendrite_mediaapi"
    server_key: "dbname=dendrite_serverkey"
    sync_api: "dbname=dendrite_syncapi"
    room_server: "dbname=dendrite_roomserver"
    federation_sender: "dbname=dendrite_federationsender"
listen:
    room_server: "localhost:7770"
    client_api: "localhost:7771"
    federation_api: "localhost:7772"
    sync_api: "localhost:7773"
    media_api: "localhost:7774"
    federation_sender: "localhost:7775"
EOF

# Start various and sundry servers.
bin/dendrite-room-server --config dendrite.yaml &
bin/dendrite-federation-api-server --config dendrite.yaml &
bin/dendrite-client-api-server --config dendrite.yaml &
bin/dendrite-sync-api-server --config dendrite.yaml &
bin/dendrite-media-api-server --config dendrite.yaml &
#bin/dendrite-federation-sender-server --config dendrite.yaml &

# Start the federation API proxy
bin/federation-api-proxy --bind-address ":8448" \
    --federation-api-url "http://localhost:7772" &

# Start the client API proxy
bin/client-api-proxy --bind-address ":8008" \
    --client-api-server-url "http://localhost:7771" \
    --media-api-server-url "http://localhost:7774" \
    --sync-api-server-url "http://localhost:7773" \
    --tls-cert "" &
```
