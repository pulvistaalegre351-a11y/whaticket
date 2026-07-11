# WhiteLabel-2026

## VPS do zero – Ubuntu 24.04 LTS

### 1 Atualizar todos os pacotes do sistema
```bash
sudo apt update && sudo apt upgrade -y && sudo apt full-upgrade -y && sudo apt autoremove -y
```
### 2 Reiniciar a VPS
```bash
sudo reboot
```
### 3 Instalador Automatico
```bash
sudo apt install -y git && \
git clone https://SEU_TOKEN_AQUI@github.com/optimasolucoesdigitais-source/INSTALADOR.git && \
sudo chmod -R 777 INSTALADOR && \
cd INSTALADOR && \
sudo chmod -R 775 atualizador_remoto.sh && \
sudo chmod -R 775 instalador_apioficial.sh && \
sudo ./instalador_single.sh
```
### 4 Token Do GIT HUB
```bash
SEU_TOKEN_AQUI
```
### 5 Repositório WHITE LABEL
```bash
https://github.com/optimasolucoesdigitais-source/WhiteLabel-2026.git
```
