# Manual Mestre do Analista de Suporte Técnico N1 (Windows & Linux)

**Autora:** Ricarda Alves da Motta  
**Área:** Suporte Técnico em Informática, Service Desk & Infraestrutura (N1)  
**Propósito:** Guia operacional consolidado de diagnóstico, scripts de automação, procedimentos de bancada e documentação de chamados.

---

## Sumário

- [Parte I: Ambiente Windows](#parte-i-ambiente-windows)
  - [1. Diagnóstico e Resolução de Impressão (Spooler e Rede)](#1-diagnóstico-e-resolução-de-impressão-spooler-e-rede)
  - [2. Scripts de Automação Windows (.BAT e PowerShell .PS1)](#2-scripts-de-automação-windows-bat-e-powershell-ps1)
  - [3. Diagnóstico de Rede e Conectividade (CMD)](#3-diagnóstico-de-rede-e-conectividade-cmd)
  - [4. Reparo de Sistemas de Arquivos (CHKDSK)](#4-reparo-de-sistemas-de-arquivos-chkdsk)
- [Parte II: Ambiente Linux (Mint / Ubuntu)](#parte-ii-ambiente-linux-mint--ubuntu)
  - [5. Fundamentos de Terminal e De-Para (MS-DOS para Linux)](#5-fundamentos-de-terminal-e-de-para-ms-dos-para-linux)
  - [6. Gerenciamento de Impressão no Linux (CUPS)](#6-gerenciamento-de-impressão-no-linux-cups)
  - [7. Saúde de Discos (S.M.A.R.T.) e Recuperação de Dados](#7-saúde-de-discos-smart-e-recuperação-de-dados)
  - [8. Scripts Shell de Manutenção e Diagnóstico (.SH)](#8-scripts-shell-de-manutenção-e-diagnóstico-sh)
- [Parte III: Operação de Service Desk, Atendimento e Simulados](#parte-iii-operação-de-service-desk-atendimento-e-simulados)
  - [9. Protocolos de Atendimento, Gestão de Contas e LGPD](#9-protocolos-de-atendimento-gestão-de-contas-e-lgpd)
  - [10. Modelo de Ordem de Serviço / Registro de Chamado (N1)](#10-modelo-de-ordem-de-serviço--registro-de-chamado-n1)
  - [11. Banco de Simulados Práticos Comentados (Impressão & Rede)](#11-banco-de-simulados-práticos-comentados-impressão--rede)

---

## Parte I: Ambiente Windows

### 1. Diagnóstico e Resolução de Impressão (Spooler e Rede)

#### 1.1 Recuperação via Interface Gráfica
* **Reiniciar o Spooler de Impressão:** Pressione `Windows + R`, digite `services.msc` e pressione `Enter`. Localize **Spooler de Impressão**, clique com o botão direito e selecione **Reiniciar**.
* **Limpeza Manual da Fila (`PRINTERS`):** Em `services.msc`, pare o serviço **Spooler de Impressão**. Pressione `Windows + R`, digite `spool`, abra a pasta `PRINTERS` e exclua todos os arquivos internos (não exclua a pasta). Inicie o Spooler novamente.
* **Conferência de Status:** Em *Configurações > Bluetooth e dispositivos > Impressoras e scanners*, abra a fila e desmarque **Pausar impressão** e **Usar impressora offline**.

#### 1.2 Reinstalação Limpa de Driver e IP Fixo
* **Remover Pacote Corrompido:** Remova a impressora nas configurações do Windows. Pressione `Windows + R`, execute `printui.exe /s /t2`, selecione o driver na aba *Drivers*, clique em **Remover** e marque **Remover driver e pacote de driver**. Reinicie o PC e instale o driver oficial do fabricante.
* **Fixar IP de Impressora em Rede:** Imprima a folha de status de rede pelo painel da impressora para obter o IP e o endereço MAC. No roteador, configure a **Reserva DHCP** vinculando o MAC ao IP desejado. No Windows, atualize a porta em *Propriedades da impressora > Portas > Standard TCP/IP Port*.

#### 1.3 Checklist de Atendimento (Impressão Windows)
1. **Triagem Inicial:** Verificar se ocorre em todos os aplicativos e se afeta outros usuários.
2. **Inspeção Física:** Checar cabos (preferir portas USB traseiras em desktops), energia, papel e LEDs de erro.
3. **Fila e Spooler:** Desmarcar Offline/Pausada e limpar a pasta `PRINTERS`.
4. **Conectividade:** Executar `ping [IP_da_Impressora]` no CMD.
5. **Porta e IP:** Confirmar correspondência entre o IP da impressora e a porta TCP/IP.
6. **Validação:** Reinstalar driver via `printui.exe /s /t2` (se necessário) e imprimir Página de Teste.

---

### 2. Scripts de Automação Windows (.BAT e PowerShell .PS1)

#### 2.1 Script Batch (`Limpar_Spooler_Windows.bat`)
Salve com extensão `.bat` e execute clicando com o botão direito > **Executar como administrador**.

```bat
@echo off
title Limpeza do Spooler de Impressao - Suporte Tecnico
color 0A

echo ========================================================
echo      LIMPEZA AUTOMATIZADA DO SPOOLER DE IMPRESSAO
echo ========================================================
echo.

net session >nul 2>&1
if %errorLevel% neq 0 (
    echo [ERRO] Execute este script como Administrador!
    echo Clique com o botao direito e escolha "Executar como administrador".
    echo.
    pause
    exit /b 1
)

echo [1/3] Parando o servico Spooler de Impressao...
net stop spooler /y >nul 2>&1

echo [2/3] Limpando arquivos travados na fila (PRINTERS)...
del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*" >nul 2>&1

echo [3/3] Iniciando o servico Spooler de Impressao...
net start spooler >nul 2>&1

echo.
echo [OK] Fila de impressao limpa e Spooler reiniciado com sucesso!
echo.
pause
```

#### 2.2 Script PowerShell (`Limpar_Spooler_Windows.ps1`)
Salve com extensão `.ps1` e execute no PowerShell como Administrador.

```powershell
<#
.SYNOPSIS
    Script de Limpeza e Reinicializacao do Spooler de Impressao do Windows.
.DESCRIPTION
    Para o servico Spooler, limpa todos os arquivos presos em System32\spool\PRINTERS
    e reinicia o servico automaticamente. Requer privilegios de Administrador.
#>

$isAdmin = ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

if (-not $isAdmin) {
    Write-Host "[ERRO] Execute o PowerShell como Administrador para rodar este script." -ForegroundColor Red
    Read-Host "Pressione Enter para sair"
    exit 1
}

Write-Host "========================================================" -ForegroundColor Cyan
Write-Host "     LIMPEZA DO SPOOLER DE IMPRESSAO (POWERSHELL)" -ForegroundColor Cyan
Write-Host "========================================================" -ForegroundColor Cyan

Write-Host "`n[1/3] Parando o servico Spooler..." -ForegroundColor Yellow
Stop-Service -Name Spooler -Force -ErrorAction SilentlyContinue

Write-Host "[2/3] Removendo arquivos temporarios da fila..." -ForegroundColor Yellow
$spoolPath = "$env:SystemRoot\System32\spool\PRINTERS\*"
Remove-Item -Path $spoolPath -Force -Recurse -ErrorAction SilentlyContinue

Write-Host "[3/3] Iniciando o servico Spooler..." -ForegroundColor Yellow
Start-Service -Name Spooler

$status = (Get-Service -Name Spooler).Status
Write-Host "`n[OK] Processo concluido. Status atual do Spooler: $status" -ForegroundColor Green
Read-Host "`nPressione Enter para finalizar"
```

---

### 3. Diagnóstico de Rede e Conectividade (CMD)

| Objetivo do Teste | Comando Windows (CMD) | Função Técnica |
| :--- | :--- | :--- |
| **Ver IP, Máscara, Gateway e DNS** | `ipconfig /all` | Exibe configuração completa de todas as placas de rede. |
| **Renovar concessão DHCP** | `ipconfig /release` e `ipconfig /renew` | Libera o IP atual e solicita um novo IP livre ao roteador/DHCP. |
| **Limpar cache local de DNS** | `ipconfig /flushdns` | Apaga registros antigos de nomes para forçar nova consulta DNS. |
| **Testar conectividade externa** | `ping 8.8.8.8` (ou `ping -t 8.8.8.8`) | Verifica saída para a internet sem depender de resolução de nomes. |
| **Testar resolução de nomes** | `nslookup google.com` | Confirma se o servidor DNS está traduzindo domínios em IPs. |
| **Rastrear rota e gargalos** | `tracert google.com` | Mostra cada salto de roteador e latência (ms) até o destino. |

---

### 4. Reparo de Sistemas de Arquivos (CHKDSK)

Execute no Prompt de Comando (`CMD`) como Administrador para verificar e corrigir unidades:

```bat
chkdsk D: /f /r
```
* `/f`: Corrige erros lógicos na tabela de alocação de arquivos (MFT/FAT).
* `/r`: Localiza setores defeituosos físicos e recupera informações legíveis (já inclui `/f`).
* *Nota:* Ao executar na unidade do sistema (`C:`), confirme com `S` para agendar a verificação na próxima reinicialização.

---

## Parte II: Ambiente Linux (Mint / Ubuntu)

### 5. Fundamentos de Terminal e De-Para (MS-DOS para Linux)

| Objetivo Técnico | Comando MS-DOS | Equivalente Linux | Exemplo Prático |
| :--- | :--- | :--- | :--- |
| **Exibir pasta atual** | `CD` *(sozinho)* | `pwd` | `pwd` |
| **Listar arquivos e permissões** | `DIR /A` | `ls -la` | `ls -la` |
| **Criar pasta** | `MD nome` | `mkdir nome` | `mkdir suporte_n1` |
| **Entrar em pasta / Voltar** | `CD nome` / `CD..` | `cd nome` / `cd ..` | `cd ..` *(espaço obrigatório)* |
| **Copiar / Mover / Renomear** | `COPY` / `MOVE` / `REN` | `cp` / `mv` | `mv antigo.txt novo.txt` |
| **Apagar arquivo / Pasta** | `DEL` / `DELTREE` | `rm` / `rm -r` | `rm -r pasta_teste` |
| **Gravar e ler texto** | `ECHO` / `TYPE` | `echo` / `cat` / `less` | `cat log.txt` |
| **Buscar texto em arquivo** | `FIND "termo"` | `grep "termo" arq` | `grep "erro" syslog` |
| **Testar rede / Ver IP** | `PING` / `IPCONFIG` | `ping -c 4` / `ip a` | `ping -c 4 8.8.8.8` |
| **Rastrear rota / Cache DNS** | `TRACERT` / `/flushdns` | `traceroute` / `resolvectl` | `sudo resolvectl flush-caches` |
| **Espaço em disco / Processos** | `CHKDSK` / Gerenciador | `df -h` / `top` (`htop`) | `df -h` |
| **Atualizar e instalar pacotes** | Windows Update / `.exe` | `sudo apt update && sudo apt install` | `sudo apt install smartmontools` |

#### Regras Essenciais do Terminal Linux
* **Case Sensitive:** Diferencia maiúsculas de minúsculas (`Arquivo.txt` != `arquivo.txt`).
* **Autocompletar (`Tab`):** Completa nomes de arquivos, pastas e comandos automaticamente.
* **Permissões (`ls -la`):** Primeiro caractere indica o tipo (`d` = pasta, `-` = arquivo). Os 9 caracteres seguintes definem leitura (`r`), escrita (`w`) e execução (`x`) para Dono, Grupo e Outros.
* **Cancelar linha incompleta (`>`):** Pressione `Ctrl + C` para sair de prompts de continuação.

---

### 6. Gerenciamento de Impressão no Linux (CUPS)

No Linux Mint e Ubuntu, o serviço **CUPS** (*Common Unix Printing System*) equivale ao Spooler do Windows.

* **Painel Web Oficial:** Acesse `http://localhost:631` no navegador para gerenciar impressoras, limpar filas e ver erros detalhados.
* **Comandos Principais:**
  ```bash
  systemctl status cups                 # Verifica status do serviço
  lpstat -o                             # Lista trabalhos presos na fila
  cancel -a                             # Cancela todos os trabalhos da fila
  sudo systemctl restart cups           # Reinicia o serviço CUPS
  lpstat -p                             # Verifica se a impressora está pausada
  sudo cupsenable NOME_IMPRESSORA       # Reativa impressora pausada
  sudo cupsaccept NOME_IMPRESSORA       # Libera recebimento de novos trabalhos
  tail -n 30 /var/log/cups/error_log    # Lê as últimas 30 linhas de log de erro
  ```
* **Instalação de Impressoras Epson EcoTank (Wi-Fi/USB):** Instale o driver moderno com `sudo apt update && sudo apt install printer-driver-escpr`, reinicie o CUPS (`sudo systemctl restart cups`) e adicione via *Menu > Impressoras > + Adicionar*.

---

### 7. Saúde de Discos (S.M.A.R.T.) e Recuperação de Dados

> **Regra de Ouro:** Nunca grave arquivos recuperados no mesmo disco ou partição de origem. Utilize sempre uma unidade externa (HD USB ou pendrive).

#### 7.1 Diagnóstico Físico via S.M.A.R.T. (`smartmontools`)
```bash
sudo apt update && sudo apt install -y smartmontools
lsblk -d -o NAME,MODEL,SIZE,TRAN      # Identifica os discos (sda, sdb, nvme0n1)
sudo smartctl -H /dev/sda             # Veredito rápido (PASSED ou FAILED)
sudo smartctl -A /dev/sda             # Tabela completa de atributos S.M.A.R.T.
sudo smartctl -t short /dev/sda       # Inicia autoteste rápido (~2 min)
sudo smartctl -l selftest /dev/sda    # Consulta resultado dos autotestes
```
* **Atributos Críticos (`RAW_VALUE`):** `ID 5` (*Reallocated_Sector_Ct* > 0), `ID 197` (*Current_Pending_Sector*), `ID 198` (*Offline_Uncorrectable*) e `ID 194` (*Temperature_Celsius*, ideal < 45 °C).

#### 7.2 Reparo de Partições e Resgate (`fsck`, `ntfsfix`, `TestDisk` e `PhotoRec`)
* **Desmontar antes de reparar:** Nunca rode ferramentas de reparo em partições montadas (`sudo umount /dev/sdX1`).
* **Partição Linux (`ext4`):** `sudo fsck -y -f /dev/sdb1`
* **Partição Windows (`NTFS` travada por hibernação/dirty bit):** `sudo ntfsfix -d /dev/sdb2`
* **Resgate de Partições e Arquivos (`sudo apt install -y testdisk`):**
  * `sudo testdisk`: Recupera tabelas de partição perdidas ou unidades em formato RAW.
  * `sudo photorec`: Recupera arquivos apagados ou formatados pela assinatura dos blocos brutos (mais de 480 formatos), salvando em unidade externa.

---

### 8. Scripts Shell de Manutenção e Diagnóstico (.SH)

Para tornar qualquer script `.sh` executável no Linux Mint: `chmod +x nome_do_script.sh` e execute com `sudo ./nome_do_script.sh`.

#### 8.1 Script de Limpeza do CUPS (`Limpar_CUPS_Linux.sh`)
```bash
#!/bin/bash
# Script de Limpeza e Destravamento do CUPS (Linux Mint / Ubuntu)

if [ "$EUID" -ne 0 ]; then
  echo "[AVISO] Execute usando: sudo bash $0"
  exit 1
fi

echo "[1/5] Exibindo status atual das impressoras e filas..."
lpstat -p -d

echo "[2/5] Cancelando todos os trabalhos presos na fila..."
cancel -a -x 2>/dev/null

echo "[3/5] Parando o servico CUPS e limpando cache de spool..."
systemctl stop cups
rm -rf /var/spool/cups/c* /var/spool/cups/d* /var/spool/cups/tmp/* 2>/dev/null

echo "[4/5] Reiniciando o servico CUPS..."
systemctl start cups
sleep 2

echo "[5/5] Reabilitando todas as impressoras pausadas..."
for printer in $(lpstat -p | awk '{print $2}'); do
    cupsenable "$printer" 2>/dev/null
    cupsaccept "$printer" 2>/dev/null
    echo "-> Impressora '$printer' habilitada e pronta."
done

lpstat -t
```

#### 8.2 Menu Interativo de Limpeza e Saúde S.M.A.R.T. (`limpeza_mint.sh`)
```bash
#!/bin/bash

VERDE='\033[0;32m'
AMARELO='\033[1;33m'
AZUL='\033[0;34m'
VERMELHO='\033[0;31m'
SEM_COR='\033[0m'

if [ "$EUID" -ne 0 ]; then
  echo -e "${VERMELHO}ERRO: EXECUTE ESTE SCRIPT COM SUDO! (sudo ./limpeza_mint.sh)${SEM_COR}"
  exit 1
fi

USUARIO_REAL=${SUDO_USER:-$USER}
HOME_USUARIO=$(eval echo ~$USUARIO_REAL)

pausar() {
  echo ""
  read -p "Pressione ENTER para voltar ao menu..."
}

limpar_apt() {
  echo -e "${AZUL}[1] Limpando cache e pacotes orfaos do APT...${SEM_COR}"
  apt update -qq
  apt autoremove --purge -y
  apt autoclean -y
  apt clean
  echo -e "${VERDE}Concluido!${SEM_COR}"
}

limpar_logs() {
  echo -e "${AZUL}[2] Reduzindo logs antigos do sistema (journalctl > 7 dias)...${SEM_COR}"
  journalctl --vacuum-time=7d
  echo -e "${VERDE}Concluido!${SEM_COR}"
}

limpar_flatpak() {
  echo -e "${AZUL}[3] Removendo runtimes e dependencias nao utilizadas do Flatpak...${SEM_COR}"
  if command -v flatpak &> /dev/null; then
    flatpak uninstall --unused -y
    echo -e "${VERDE}Concluido!${SEM_COR}"
  else
    echo -e "${AMARELO}Flatpak nao instalado neste sistema.${SEM_COR}"
  fi
}

limpar_cache_usuario() {
  echo -e "${AZUL}[4] Limpando miniaturas e caches antigos de desenvolvimento...${SEM_COR}"
  rm -rf "$HOME_USUARIO/.cache/thumbnails/"*
  rm -rf "$HOME_USUARIO/.npm/_cacache/"*
  rm -rf "$HOME_USUARIO/.gradle/caches/"*
  rm -rf "$HOME_USUARIO/.cache/pip/"*
  echo -e "${VERDE}Concluido!${SEM_COR}"
}

verificar_saude_discos() {
  echo -e "${AZUL}[5] Verificando saude S.M.A.R.T. dos discos conectados...${SEM_COR}"
  if ! command -v smartctl &> /dev/null; then
    apt install -y smartmontools
  fi
  lsblk -d -o NAME,MODEL,SIZE,TYPE | grep disk
  read -p "Digite o nome do disco para testar (ex: sda, sdb, nvme0n1): " DISCO
  if [ -b "/dev/$DISCO" ]; then
    smartctl -H /dev/$DISCO
    smartctl -A /dev/$DISCO | grep -E "ID#|Reallocated_Sector|Current_Pending|Offline_Uncorrectable|Temperature_Celsius|Power_On_Hours"
  else
    echo -e "${VERMELHO}Dispositivo /dev/$DISCO nao encontrado.${SEM_COR}"
  fi
}

while true; do
  clear
  echo -e "${VERDE}========================================================${SEM_COR}"
  echo -e "${VERDE}     MENU DE LIMPEZA E DIAGNOSTICO - LINUX MINT${SEM_COR}"
  echo -e "${VERDE}========================================================${SEM_COR}"
  echo "  [1] Limpar cache e pacotes orfaos do APT"
  echo "  [2] Limpar logs antigos do sistema (journalctl > 7 dias)"
  echo "  [3] Remover runtimes inuteis do Flatpak"
  echo "  [4] Limpar miniaturas e caches de dev (npm, Gradle, pip)"
  echo "  [5] Verificar saude S.M.A.R.T. dos discos (smartctl)"
  echo "  [6] EXECUTAR TODAS AS LIMPEZAS ACIMA (Opcoes 1 a 4)"
  echo "  [0] Sair"
  read -p "Digite a opcao desejada e aperte ENTER: " OPCAO

  case $OPCAO in
    1) limpar_apt; pausar ;;
    2) limpar_logs; pausar ;;
    3) limpar_flatpak; pausar ;;
    4) limpar_cache_usuario; pausar ;;
    5) verificar_saude_discos; pausar ;;
    6) limpar_apt; limpar_logs; limpar_flatpak; limpar_cache_usuario; pausar ;;
    0) exit 0 ;;
    *) echo -e "${VERMELHO}Opcao invalida!${SEM_COR}"; sleep 1 ;;
  esac
done
```

---

## Parte III: Operação de Service Desk, Atendimento e Simulados

### 9. Protocolos de Atendimento, Gestão de Contas e LGPD

* **Gestão de Identidades (Active Directory / Microsoft 365):**
  * *Offboarding (Desligamento):* Prioridade máxima. Bloquear imediatamente o login de rede, suspender o e-mail corporativo e encerrar todas as sessões ativas antes de qualquer outra ação.
  * *Onboarding (Novo Colaborador):* Criar usuário marcando obrigatoriamente **"O usuário deve alterar a senha no próximo logon"** e espelhar permissões (RBAC) a partir de uma **conta espelho** do mesmo cargo/setor.
* **Etiqueta de Acesso Remoto e LGPD:** Solicitar autorização explícita antes de iniciar a conexão (AnyDesk, TeamViewer, RustDesk ou Assistência Rápida), orientar o usuário a fechar dados confidenciais na tela e jamais encerrar janelas pessoais sem permissão.
* **Bases de Conhecimento e IA Corporativa:** Consultar primeiro a documentação interna (**Confluence** ou **SharePoint**) ou a IA homologada da empresa. Nunca inserir nomes reais de clientes, senhas, CPFs ou dados internos em IAs públicas.

---

### 10. Modelo de Ordem de Serviço / Registro de Chamado (N1)

| Campo do Registro | Preenchimento Padrão |
| :--- | :--- |
| **Nº Chamado / OS** | `[ #0000 ]` — Data/Hora Abertura: `[ DD/MM/AAAA - 00:00 ]` |
| **Prioridade / Canal** | `[ ] Baixa  [ ] Média  [ ] Alta` — `[ ] Remoto  [ ] Presencial` |
| **Técnico(a) / Status** | `[ Nome do(a) Técnico(a) ]` — `[ ] Resolvido  [ ] Escalado N2` |
| **Solicitante / Setor** | `[ Nome completo ]` — `[ Setor / Ramal / E-mail ]` |
| **Ativo / Sistema / IP** | `[ Equipamento / Patrimônio ]` — `[ SO / IP: 192.168.x.x ]` |
| **Relato do Problema** | `[ Sintoma objetivo relatado, mensagens de erro e alterações recentes ]` |
| **Checklist Executado** | `[ ] Física  [ ] Conectividade  [ ] Serviços  [ ] Logs  [ ] Cache/Fila  [ ] Validação` |
| **Solução / Escalonamento** | `[ Comandos rodados, drivers/ajustes aplicados ou evidências para o N2 ]` |
| **Encerramento** | Fechamento: `[ DD/MM/AAAA - 00:00 ]` — Tempo Total: `[ 00h 00min ]` |

---

### 11. Banco de Simulados Práticos Comentados (Impressão & Rede)

#### 11.1 Cenários de Impressão e Automação (#4101 a #4105)
* **#4101 — Impressora de Rede Offline após queda de energia:** O roteador atribuiu novo IP via DHCP. *Solução:* Imprimir folha de status na impressora, testar `ping [IP]`, atualizar porta TCP/IP no Windows e configurar reserva DHCP no roteador.
* **#4102 — Documento travado em "Excluindo - Imprimindo":** O `spoolsv.exe` reteve o arquivo aberto. *Solução:* `net stop spooler`, apagar arquivos `.spl` e `.shd` em `C:\Windows\System32\spool\PRINTERS` e rodar `net start spooler`.
* **#4103 — Impressão sai com caracteres estranhos:** Driver genérico incompatível (IPP Class Driver). *Solução:* Remover impressora, excluir pacote via `printui.exe /s /t2` e instalar driver oficial do fabricante.
* **#4104 — Impressora USB não imprime em PC específico:** Portas USB frontais com baixa alimentação ou fila pausada. *Solução:* Conectar em porta USB traseira da placa-mãe e desmarcar *Pausar impressão / Usar offline*.
* **#4105 — "Erro de sistema 5 - Acesso negado" ao rodar `.bat`:** Falta de privilégios elevados. *Solução:* Clicar com o botão direito no `.bat` e escolher **Executar como administrador**.

#### 11.2 Cenários de Diagnóstico de Rede (#5011 a #5015)
* **#5011 — Sistema local abre, mas sites externos falham:** Falha de DNS. *Diagnóstico:* `ping 8.8.8.8` responde, mas `ping google.com` falha. *Solução:* Configurar DNS `8.8.8.8` / `1.1.1.1` ou testar com `nslookup`.
* **#5012 — Conflito de IP e rede intermitente:** Duas máquinas com mesmo IPv4. *Solução:* Executar `ipconfig /release` seguido de `ipconfig /renew`.
* **#5013 — IP `169.254.x.x` (APIPA) e Gateway em branco:** Falha de comunicação com servidor DHCP. *Solução:* Verificar porta do switch/cabo, VLAN ou serviço DHCP do roteador.
* **#5014 — Lentidão para acessar servidor da matriz:** Gargalo na rota. *Solução:* Executar `tracert [IP_ou_dominio]` (Windows) ou `traceroute` (Linux) para identificar em qual salto ocorre perda ou alta latência.
* **#5015 — Portal interno atualizado abre versão antiga:** Cache DNS local desatualizado. *Solução:* Executar `ipconfig /flushdns` (Windows) ou `sudo resolvectl flush-caches` (Linux).
