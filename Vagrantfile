NODES = [                                                                  # Liste des VMs
  { name: "k3s-master",  ip: "192.168.56.10", ram: 2048 },                  # Master : 2 Go
  { name: "k3s-worker1", ip: "192.168.56.11", ram: 2560 },                  # Worker 1 : 2,5 Go
  { name: "k3s-worker2", ip: "192.168.56.12", ram: 2560 },                  # Worker 2 : 2,5 Go
]
PUBKEY = File.read("lab_key.pub").strip                                     # Lit la clé publique WSL

Vagrant.configure("2") do |config|                                          # Début de config
  config.vm.box = "ubuntu/jammy64"                                          # Ubuntu 22.04
  config.vm.synced_folder ".", "/vagrant", disabled: true                   # Pas de dossier partagé
  NODES.each do |node|                                                      # Boucle sur les VMs
    config.vm.define node[:name] do |n|                                     # Définit la VM
      n.vm.hostname = node[:name]                                           # Nom d'hôte
      n.vm.network "private_network", ip: node[:ip]                         # IP fixe privée
      n.vm.provider "virtualbox" do |vb|                                    # Réglages VirtualBox
        vb.name = node[:name]                                               # Nom dans VirtualBox
        vb.memory = node[:ram]                                              # RAM de la VM
        vb.cpus = 2                                                         # 2 CPU
      end
      n.vm.provision "shell", inline: "echo '#{PUBKEY}' >> /home/vagrant/.ssh/authorized_keys"  # Autorise la clé WSL
    end
  end
end