Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.hostname = "hardened-web-vm"
  config.vm.boot_timeout = 600

  # Prevent SSH timeouts during large apt downloads
  config.ssh.keep_alive = true
  config.ssh.connect_timeout = 60

  config.vm.network "forwarded_port", guest: 80, host: 8080, auto_correct: true

  config.vm.provider "virtualbox" do |vb|
    vb.gui = true
    vb.memory = "4096"
    vb.cpus = 2
    # Fix VirtualBox NAT drops on Windows hosts during large downloads
    vb.customize ["modifyvm", :id, "--audio-driver", "none"]
    vb.customize ["modifyvm", :id, "--uartmode1", "disconnected"]
    # vb.customize ["modifyvm", :id, "--nictype1", "virtio"]
    # vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
  end

  # Install packages sequentially in small batches to avoid NAT buffer saturation
  config.vm.provision "shell", inline: <<-SHELL
    export DEBIAN_FRONTEND=noninteractive
    export NEEDRESTART_MODE=a
    apt-get update
    apt-get install -y --no-install-recommends nginx lynis
    apt-get install -y --no-install-recommends ansible
  SHELL

  config.vm.provision "ansible_local" do |ansible|
    ansible.install = false
    ansible.playbook = "ansible/site.yml"
    ansible.compatibility_mode = "2.0"
  end
end