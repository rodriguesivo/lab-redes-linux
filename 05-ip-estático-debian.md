# 05 - Configuração de IP Estático no Host Local (`entropia`)

Documentação da configuração de endereço IP fixo diretamente no Debian 13, sem necessidade de acessar o painel do roteador, para garantir que o servidor mantenha sempre o mesmo endereço na rede local (LAN).

---

## 1. Levantamento da Rede Atual
Antes de alterar a configuração, verifiquei o nome da interface de rede e o endereço do roteador (*gateway*) padrão:

```bash
ip -br a
ip route | grep default
```

## 2. Escolha do Endereço IP Livre
Como não tenho acesso ao roteador para reservar o IP pelo DHCP, escolhi um endereço no final da faixa da sub-rede (`.250`) e testei com `ping` para garantir que nenhum outro dispositivo estava usando esse endereço:

```bash
ping -c 3 192.168.1.250
```

## 3. Configuração no `/etc/network/interfaces`
1. Editei o arquivo de configuração de rede do Debian:
```bash
sudo vi /etc/network/interfaces
```

2. Alterei a interface principal de `dhcp` para `static`, definindo o IP fixo, o gateway e os servidores DNS:
```ini
allow-hotplug enp2s0
iface enp2s0 inet static
    address 192.168.1.250/24
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1 8.8.8.8
```

## 4. Aplicação e Validação
1. Reiniciei o serviço de rede para aplicar o novo IP:
```bash
sudo systemctl restart networking
```


```

