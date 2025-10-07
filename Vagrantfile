Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "pg16"
  config.vm.network "forwarded_port", guest: 5432, host: 5416, auto_correct: true

  config.vm.provider "virtualbox" do |vb|
    vb.name = "pg16"
    vb.memory = 1024
    vb.cpus = 2
  end

  config.vm.provision "shell", inline: <<-SHELL
    set -eux
    export DEBIAN_FRONTEND=noninteractive

    apt-get update -y
    apt-get install -y wget ca-certificates lsb-release gnupg

    install -d /usr/share/postgresql-common/pgdg
    wget -qO /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc https://www.postgresql.org/media/keys/ACCC4CF8.asc
    echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list
    apt-get update -y

    apt-get install -y postgresql-16 postgresql-client-16

    sed -ri "s/^#?listen_addresses\\s*=.*/listen_addresses = '*'/" /etc/postgresql/16/main/postgresql.conf
    echo "host all all 0.0.0.0/0 scram-sha-256" >> /etc/postgresql/16/main/pg_hba.conf

    systemctl restart postgresql
    sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'postgres';"
  SHELL
end
