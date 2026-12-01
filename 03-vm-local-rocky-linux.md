# Configuração da VM Local com Rocky Linux 9 (Lab LAN)

Subi uma máquina virtual local com Rocky Linux 9 usando Vagrant e KVM/libvirt para simular um ambiente local (LAN) e realizar testes de comunicação com a VM da Oracle Cloud.

## 1. Pré-requisito de Rede no libvirt (`virbr0`)

O Vagrant utiliza a rede virtual padrão `default` (`virbr0`) do `libvirt` em modo NAT para fornecer acesso à internet para a VM sem interferir na placa Wi-Fi física do computador (`wlp6s0`).

Caso essa rede esteja inativa no sistema (erro `failed to get mtu of bridge virbr0: No such device`), basta iniciá-la pelo `virt-manager` (na conexão de sistema `QEMU/KVM` -> *Detalhes da Conexão* -> *Redes Virtuais* -> iniciar `default`) ou via terminal:

```bash
sudo virsh --connect qemu:///system net-start default
sudo virsh --connect qemu:///system net-autostart default
```

## 2. Criação e Inicialização da VM

Criei a pasta do projeto, gerei o `Vagrantfile` padrão automaticamente usando a box `generic/rocky9` e iniciei a VM com o provedor `libvirt`:

```bash
mkdir -p ~/lab-rocky-lan
cd ~/lab-rocky-lan
vagrant init -m generic/rocky9
vagrant up --provider=libvirt
```

## 3. Acesso via SSH e Pacotes Instalados

Acessei a VM diretamente via SSH gerenciado pelo Vagrant:

```bash
vagrant ssh
```

Dentro do Rocky Linux, conferi o IP atribuído na rede virtual (`ip -br a`), atualizei o sistema e instalei as ferramentas de diagnóstico de rede:

```bash
sudo dnf update -y && sudo dnf install -y mtr tcpdump nmap  bind-utils nc
```

## 4. Gerenciamento Básico da VM

Comandos utilizados no dia a dia dentro da pasta `~/lab-rocky-lan`:

- **Acessar a VM:** `vagrant ssh`
- **Desligar a VM:** `vagrant halt`
- **Ligar novamente:** `vagrant up`
- **Remover a VM:** `vagrant destroy -f`
