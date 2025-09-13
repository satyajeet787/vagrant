Vagrant.configure("2") do |config|
  # Jenkins Master
  config.vm.define "jenkins-master" do |master|
    master.vm.box = "generic/centos9s"
    master.vm.hostname = "jenkins-master"

    # Bridged networking (replace with your adapter name if needed)
    master.vm.network "public_network", bridge: "Intel(R) Wi-Fi 6E AX211 160MHz"

    master.vm.provider "virtualbox" do |vb|
      vb.name = "jenkins-master"
      vb.memory = 4096
      vb.cpus = 2

      # Custom 50GB disk
      #vb.customize ["createhd", "--filename", "jenkins-master-disk.vdi", "--size", 51200]
      vb.customize ["storageattach", :id, "--storagectl", "SATA Controller",
                    "--port", 1, "--device", 0, "--type", "hdd",
                    "--medium", "jenkins-master-disk.vdi"]
    end
  end

  # Jenkins Slaves (3 nodes)
  (1..3).each do |i|
    config.vm.define "jenkins-slave#{i}" do |slave|
      slave.vm.box = "generic/centos9s"
      slave.vm.hostname = "jenkins-slave#{i}"

      # Bridged networking
      slave.vm.network "public_network", bridge: "Intel(R) Wi-Fi 6E AX211 160MHz"

      slave.vm.provider "virtualbox" do |vb|
        vb.name = "jenkins-slave#{i}"
        vb.memory = 2048
        vb.cpus = 1

        # Custom 50GB disk
        #vb.customize ["createhd", "--filename", "jenkins-slave#{i}-disk.vdi", "--size", 51200]
        vb.customize ["storageattach", :id, "--storagectl", "SATA Controller",
                      "--port", i+1, "--device", 0, "--type", "hdd",
                      "--medium", "jenkins-slave#{i}-disk.vdi"]
      end
    end
  end
end
