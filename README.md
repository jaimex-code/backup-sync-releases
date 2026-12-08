# Backup-Sync (Repositório Oficial - Arch Linux)

Este é o repositório oficial de distribuição de binários do **Backup-Sync** para usuários do Arch Linux e derivados.

**Nota:** Este repositório contém apenas os pacotes pré-compilados (`.pkg.tar.zst`). O código-fonte deste aplicativo é proprietário e de código fechado.

## O que é o Backup-Sync?
Uma ferramenta robusta de backup e sincronização que conta com verificação de integridade (proteção contra bitrot), gestão inteligente de lixeira e interface gráfica amigável.

## Instalação

1. Edite o arquivo `pacman.conf` (como root):

    sudo nano /etc/pacman.conf

2. Adicione as seguintes linhas ao final do arquivo:

    [backup-sync]
    SigLevel = Optional TrustAll
    Server = https://jaimex-code.github.io/backup-sync-releases/

3. Atualize a lista de pacotes e instale o aplicativo:

    sudo pacman -Syu
    sudo pacman -S backup-sync

## Atualizações
Para atualizar o aplicativo no futuro, basta rodar o comando padrão de atualização do sistema:

    sudo pacman -Syu
