# 04 - Provisionamento e Pós-Instalação do Host Local com Debian 13 (`entropia`)

## 1. Sistema Operacional Base (Debian 13)
Realizei uma instalação mínima utilizando a imagem **Debian 13 (Trixie) `netinst`**, sem ambiente gráfico (*headless*), mantendo apenas os utilitários essenciais e o servidor SSH para acesso remoto e baixo consumo de recursos.

## 2. Atualização do Sistema
Atualizei a lista de pacotes e os programas instalados logo após o primeiro acesso:

```bash
sudo apt update && sudo apt upgrade -y
```

## 3. Configuração de Energia (Operação com Tampa Fechada)
Impedi que o notebook entre em suspensão ou hibernação ao fechar a tampa:

1. Editei o arquivo de configuração do `logind`:
```bash
sudo vi /etc/systemd/logind.conf
```

2. Descomentei as seguintes linhas e defini o valor como `ignore`:
```ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

3. Apliquei as alterações reiniciando o serviço:
```bash
sudo systemctl restart systemd-logind
```

## 4. Desligamento Automático da Tela no Modo Texto (TTY)
Configurei o gerenciador de boot (GRUB) para passar o parâmetro `consoleblank=60` ao kernel do Linux na inicialização, fazendo o driver de vídeo do modo texto (TTY) desligar a tela após 60 segundos sem atividade no teclado local:

1. Editei o arquivo de configuração do GRUB:
```bash
sudo vi /etc/default/grub
```

2. Alterei a linha `GRUB_CMDLINE_LINUX_DEFAULT` para incluir `consoleblank=60`:
```ini
GRUB_CMDLINE_LINUX_DEFAULT="quiet consoleblank=60"
```

3. Atualizei as configurações do GRUB e reiniciei o servidor para aplicar:
```bash
sudo update-grub && sudo reboot
```


