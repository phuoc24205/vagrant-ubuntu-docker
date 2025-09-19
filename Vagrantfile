# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version.
Vagrant.configure("2") do |config|
  # Box cấu hình
  config.vm.box = "ubuntu/focal64"
  config.vm.box_version = "20240821.0.1"

  # # Network
  config.vm.network "private_network", ip: "172.20.20.20"
  # config.vm.network "public_network"

  # Sync folder
  config.vm.synced_folder "./sources", "/vagrant"

  # VirtualBox provider
  config.vm.provider "virtualbox" do |vb|
    vb.gui = true
    vb.memory = "4096"
    vb.cpus = 2
  end

  # Provision script
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y apache2
    apt-get install -y docker.io docker-compose
    sudo usermod -aG docker vagrant
    apt-get install -y make
    apt-get install -y git
    apt-get install -y net-tools
  SHELL

  config.vm.boot_timeout = 600
end
