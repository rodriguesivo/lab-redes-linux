## 1. Sistema Operacional Base(Debian 13)
Foi realizada uma instalação mínima utilizando a imagem **Debian 13(**Debian 13 (Trixie) `netinst`**, sem ambiente gráfico (*headless*), mantendo apenas os utilitários essenciais e o servidor SSH para acesso remoto e baixo consumo de recursos.

## 2. Atualizei o sistema
```bash
sudo apt update && sudo apt upgrade -y
```

## 3. Impedi que o notebook entre em suspenção ou hibernação ao fechar a tampa

* editei o arquivo de configuação do logind:
```bash
sudo vi /etc/systemd/logind.conf
```

* descomentei as seguinte linhas e defeni como ignore:
```ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

## 4. Apliquei as alterações reiniciando o serviço:
```bash
sudo systemctl restart systemd-logind
```

## 5. Instruí o gerenciador de boot (GRUB) a passar o parâmetro consoleblank=60 diretamente para o kernel do Linux toda vez que o sistema inicia, configurando o driver de vídeo do modo texto (TTY) para desligar a saída de vídeo após 60 segundos sem atividade no teclado local.

1. Editei o arquivo do GRUB:

```bash
sudo vi /etc/default/grub
```
2. Alterei a linha `GRUB_CMDLINE_DEFAULT` para incluir `consoleblank=60`:

```ini
GRUB_CMDLINE_LINUX_DEFAULT="quiet consoleblank=60"
```
3. Atualizei e reiniciei o GRUB:

```bash
sudo update-grub && sudo reboot
```




