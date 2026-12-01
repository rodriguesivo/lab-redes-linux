# Configuração da VM na Oracle Cloud (Lab WAN)

Criei esta máquina virtual na camada gratuita (Always Free) da Oracle Cloud para usar como servidor remoto nos meus testes de rede, SSH e monitoramento.

## Especificações
- **Provedor:** Oracle Cloud (Região São Paulo / AD-1)
- **Sistema:** Ubuntu 24.04 LTS
- **Shape:** VM.Standard.E2.1.Micro (1 OCPU AMD, 1 GB RAM)
- **Disco:** 47 GB (padrão)
- **Rede:** VCN com sub-rede pública e IPv4 público habilitado
- **Acesso:** Chave SSH (usuário padrão `ubuntu`)

## Pacotes instalados para diagnóstico
Após o primeiro acesso, atualizei o sistema e instalei as ferramentas básicas de rede que estou estudando:

```bash
sudo apt update && sudo apt install mtr-tiny tcpdump nmap dnsutils netcat-openbsd gcc -y
```
