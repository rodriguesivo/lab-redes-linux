# Erro de permissão na chave SSH ao conectar na VM

## O problema
Quando tentei acessar a VM da Oracle pela primeira vez usando a chave `.key` que baixei na pasta `Downloads`, o SSH recusou a conexão com este aviso:

```text
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions 0644 for 'ssh-key-2026-12-01.key' are too open.
Load key "ssh-key-2026-12-01.key": bad permissions
ubuntu@XXX.XXX.XXX.XXX: Permission denied (publickey).
```

## O que estava acontecendo
O arquivo veio com permissão `0644`, o que deixa outros usuários do sistema lerem a chave. Por segurança, o OpenSSH bloqueia chaves privadas que não estejam restritas apenas ao dono do arquivo.

## Como resolvi
Restringi a permissão do arquivo para `400` (apenas leitura para o meu usuário) e tentei conectar novamente:

```bash
chmod 400 ssh-key-2026-12-01.key
ssh -i ssh-key-2026-12-01.key ubuntu@XXX.XXX.XXX.XXX
```

Depois disso o acesso funcionou normalmente.

