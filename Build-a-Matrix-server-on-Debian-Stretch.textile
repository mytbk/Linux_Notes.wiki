apt update
apt upgrade
apt install lighttpd curl htop apt-transport-https
curl https://matrix.org/packages/debian/repo-key.asc | apt-key add -
echo 'deb https://matrix.org/packages/debian/ stretch main' > /etc/apt/sources.list.d/synapse.list
apt install matrix-synapse postgresql python-psycopg2
