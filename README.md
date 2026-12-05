# Laboratório Prático: Redes, Linux e Cloud

Repositório com anotações, configurações e resolução de problemas reais dos meus estudos práticos.

## Ambiente do Laboratório
- **Cloud (WAN):** VM Ubuntu 24.04 LTS na Oracle Cloud (Always Free)
- **Host Local (LAN)**: Notebook servidor físico (entropia — Debian 13 Trixie, Intel Celeron 1017U 1.60GHz, 2 cores, 1,7 GiB RAM, 465,8 GB)
- **Local (LAN):** VM Rocky Linux 9 (Vagrant + KVM/libvirt em rede NAT `virbr0`)


## Documentação e Estudos de Caso
- [01 - Provisionamento da VM na Oracle Cloud](./01-vm-oracle-cloud.md)
- [02 - Troubleshooting: Erro de permissão na chave privada SSH](./02-erro-permissao-ssh.md)
- [03 - Configuração da VM Local com Rocky Linux 9 (Vagrant + KVM/libvirt)](./03-vm-local-rocky-linux.md)
- [04 - Provisionamento e Pós-Instalação do Host Local com Debian 13 (entropia)](./04-host-local-debian.md)
- [05 - Configuração de IP Estático no Host Local (entropia)](./05-ip-estático-debian.md)
- [06 - Troubleshooting: Falha de resolução DNS após configurar IP estático no Debian 13](./06-troubleshooting-dns-debian.md)





