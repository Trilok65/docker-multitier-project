Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/jammy64"
  config.vm.boot_timeout = 600

  config.vm.define "docker-build" do |build|
    build.vm.hostname = "docker-build"

    build.vm.network "private_network", ip: "192.168.56.20"

    build.vm.provider "virtualbox" do |vb|
      vb.name = "docker-multitier-build"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

  config.vm.define "harbor" do |harbor|
    harbor.vm.hostname = "harbor"

    harbor.vm.network "private_network", ip: "192.168.56.30"

    harbor.vm.provider "virtualbox" do |vb|
      vb.name = "docker-multitier-harbor"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

  config.vm.define "docker-deploy" do |deploy|
    deploy.vm.hostname = "docker-deploy"

    deploy.vm.network "private_network", ip: "192.168.56.40"

    deploy.vm.provider "virtualbox" do |vb|
      vb.name = "docker-multitier-deploy"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

end