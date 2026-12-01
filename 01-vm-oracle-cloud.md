# Configuração da VM na Oracle Cloud (Lab WAN)

Criei esta máquina virtual na camada gratuita (Always Free) da Oracle Cloud para usar como servidor remoto nos meus testes de rede, SSH e monitoramento.

## Especificações
- **Provedor:** Oracle Cloud (Região São Paulo / AD-1)
- **Sistema:** Ubuntu 20.04 LTS (Focal Fossa)
- **Shape:** VM.Standard.E2.1.Micro (1 OCPU AMD, 1 GB RAM)
- **Disco:** 47 GB (padrão)
- **Rede:** VCN com sub-rede pública e IPv4 público habilitado
- **Acesso:** Chave SSH (usuário padrão `ubuntu`)

## Preparação e pacotes instalados
Após o primeiro acesso, atualizei os repositórios e instalei as ferramentas complementares de rede e compilação:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install mtr-tiny tcpdump nmap dnsutils netcat-openbsd gcc -y
```

- **Já pré-instalados na imagem:** `mtr-tiny` (`mtr`), `tcpdump` e `netcat-openbsd` (`nc`).
- **Instalados manualmente:** `dnsutils` (`dig`/`nslookup`), `nmap` e `gcc`.
