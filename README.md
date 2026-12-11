# Laboratório Prático: Redes, Linux e Cloud

Minhas anotações de estudo montando um laboratório simples para praticar administração de servidores Linux, redes e nuvem.

## Máquinas do Lab

* **Nuvem:** VM Ubuntu 24.04 na Oracle Cloud (Always Free)
* **Servidor local:** Notebook antigo (`entropia`) rodando Debian 13 sem interface gráfica (Celeron 1017U, 1.7 GB RAM)
* **VM local:** Rocky Linux 9 rodando com Vagrant + KVM (`virbr0`)

## Anotações e Configurações

* [01 - Criando a VM na Oracle Cloud](./01-vm-oracle-cloud.md)
* [03 - Subindo a VM local com Rocky Linux 9](./03-vm-local-rocky-linux.md)
* [04 - Instalando e configurando o Debian 13 no notebook (`entropia`)](./04-host-local-debian.md)
* [05 - Configurando IP estático no Debian](./05-ip-estático-debian.md)

## Problemas que resolvi no caminho

* [02 - Erro de permissão na chave SSH](./02-erro-permissao-ssh.md)
* [06 - Sem internet / falha de DNS depois de fixar o IP no Debian](./06-troubleshooting-dns-debian.md)

## Próximo passo

Agora que o ambiente básico está rodando, comecei outro repositório focado em análise de tráfego (`tcpdump`/Wireshark), logs e segurança: **[network-linux-soc-labs](https://github.com)**
