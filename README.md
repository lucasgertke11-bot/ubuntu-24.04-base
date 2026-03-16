# Ubuntu 24.04 Base para Calamares

## O que é este arquivo?

Arquivo compactado (tar.xz) contendo a base mínima do Ubuntu 24.04 (~108MB) para ser usada pelo Calamares na instalação do sistema no PC do usuário.

## Como usar no Calamares

### 1. No seu LiveCD/LiveUSB
O Calamares deve ser configurado para:

1. **Baixar** o arquivo do GitHub Releases:
   ```
   https://github.com/lucasgertke11-bot/ubuntu-24.04-base/releases/download/v1.0/ubuntu-24.04-base.tar.xz
   ```

2. **Descompactar** no diretório de instalação (ex: `/target`):
   ```bash
   tar -xf ubuntu-24.04-base.tar.xz -C /target
   ```

3. **Configurar** o sistema:
   - Criar usuário e senha
   - Configurar rede
   - Instalar bootloader (GRUB)
   - Gerar fstab

### 2. Estrutura dos arquivos

Após descompactar, o Calamares encontrará:
- `/bin`, `/sbin`, `/usr` - binários e bibliotecas
- `/etc` - configurações do sistema
- `/var` - arquivos variáveis
- `/lib` - bibliotecas compartilhadas

### 3. Pós-instalação

Após a instalação base, você pode instalar:
- Interface gráfica (KDE Plasma, GNOME, etc)
- Drivers
- Aplicativos adicionais

Basta usar `apt install` normalmente após a instalação.

## Tamanho

- Compactado: ~108MB
- Descompactado: ~205MB

## Requisitos do sistema

- Kernel Linux (fornecido pelo seu LiveCD)
- Bootloader (GRUB)
- Arquitectura: amd64

## Download direto

```
https://github.com/lucasgertke11-bot/ubuntu-24.04-base/releases/download/v1.0/ubuntu-24.04-base.tar.xz
```