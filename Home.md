
<img width="911" height="274" alt="techne_logo_extended2-removebg-preview" src="https://github.com/user-attachments/assets/c1574ee7-f32c-4132-a9fa-c019c4c6a727" />


# TECHNE Wiki
# Cluster HPC TECHNE - Documentação

## 1. Introdução

O **Cluster HPC TECHNE** foi projetado para oferecer um ambiente de alta performance em computação (HPC), voltado para workloads intensivos em CPU e GPU.  
O cluster é gerenciado com **Slurm (versão 23.11.4)** como agendador de jobs e conta com **2 GPUs NVIDIA L4**, além de um sistema de monitoramento robusto baseado em **PostgreSQL + Grafana**.

### Principais etapas da implantação:
- Configuração do Slurm (jobs, contabilidade, banco de dados).
- Criação e gerenciamento de usuários e permissões.
- Implementação de um sistema de monitoramento customizado (Python + cron + PostgreSQL).
- Integração com Grafana para visualização em tempo real.
- Depuração de problemas de coleta de métricas (GPU util %, timestamps inválidos, etc.).

---

## 2. Configuração do Slurm

### 2.1. Arquivo `slurm.conf`
- `JobCompType=jobcomp/none` → simplificação do registro de jobs concluídos.  
- `JobAcctGatherType=jobacct_gather/cgroup` → coleta de métricas baseada em cgroups.  
- `AccountingStorageType=accounting_storage/slurmdbd` → persistência no banco.

### 2.2. Banco de Dados do Slurm
- Banco: **MariaDB** (`slurm_acct_db`).  
- Serviço `slurmdbd` configurado para registrar jobs e permitir auditoria e relatórios históricos.  
- Contabilidade integrada com `sacct` e `sreport`.  

---

## 3. Usuários e Permissões

### Usuários criados:
- **andre**
- **kelson**
- **gavelino**
- **rlira**

### Usuário Manager:
- `AdminLevel=Manager`  
- Pode rodar `sacct -a` para consultar jobs de todos os usuários.  
- Pode inspecionar filas e status de jobs via `squeue`.  

---

## 4. Submissão e Monitoramento de Jobs

### 4.1. Script de exemplo
```bash
#!/bin/bash
#SBATCH --job-name=gpu_stress_test
#SBATCH --partition=debug
#SBATCH --gres=gpu:2
#SBATCH --cpus-per-task=4
#SBATCH --time=00:30:00

echo "Job iniciado no nó: $(hostname)"
/opt/shared_venv/bin/python3 /home/<usuario>/scripts/gpu_stress_test.py
```

### 4.2. Comandos principais
- Submissão de jobs:  
  ```bash
  sbatch script.sh
  ```
- Verificar jobs ativos/pendentes:  
  ```bash
  squeue
  ```
- Histórico de jobs:  
  ```bash
  sacct -a
  ```

### 4.3. Transferência de Arquivos
```bash
scp <usuario>@<ip_cluster>:/caminho/remoto /caminho/local/
```

---

## 5. Monitoramento com Grafana e PostgreSQL

### 5.1. Coletor de métricas
- Script: `/opt/cluster_monitor/collect_metrics.py`  
- Linguagem: Python 3.12  
- Dependências: `psutil`, `nvidia-smi`, `psycopg2`  
- Execução via cron:  
  ```
  * * * * * /opt/shared_venv/bin/python3 /opt/cluster_monitor/collect_metrics.py
  ```

### 5.2. Métricas coletadas
- **Slurm**: `sinfo`, `squeue`, `sacct`  
- **GPU (nvidia-smi)**: ID, nome, utilização, memória, temperatura  
- **Sistema (psutil)**: CPU, RAM, Disco  

### 5.3. Banco de Dados PostgreSQL
- Banco: **grafana_techne**  
- Principais tabelas: `gpu_log`, `job_log`, `queue_state`, `utilization`, `filesystem_data`, `node_state`  

---

## 6. Dashboards do Grafana

- Uso da GPU (utilização % e temperatura).  
- Jobs por estado (RUNNING, PENDING).  
- Uso de CPU e memória.  
- Uso de disco.  
- Histórico de jobs detalhado.  

---

## 7. Problemas Encontrados e Soluções

### 7.1. Utilização da GPU incorreta (0 ou 2)
- **Problema:** parsing incorreto.  
- **Solução:** ajuste do parsing `util=float(util)`.  

### 7.2. Erro de timestamp "Unknown"
- **Problema:** valores inválidos.  
- **Solução:** salvar `NULL` quando inválido.  

### 7.3. Primeira coleta correta às 10:26
- **Correção:** ajustes no parsing e tipos no banco.  

---

## 8. Estrutura de Diretórios
```
/etc/slurm/              → Configurações do Slurm
/home/<usuario>/          → Diretório de cada usuário
/home/<usuario>/jobs/     → Scripts de submissão
/home/<usuario>/outputs/  → Logs de saída
/opt/cluster_monitor/     → Scripts de monitoramento
/opt/shared_venv/         → Ambiente Python compartilhado
```

---

## 9. Ferramentas Utilizadas
- **Slurm 23.11.4** → agendamento.  
- **MariaDB** → contabilidade.  
- **PostgreSQL** → métricas.  
- **Python 3.12** → scripts.  
- **psutil** → monitoramento.  
- **nvidia-smi** → GPU.  
- **Grafana** → dashboards.  
- **cron** → execução periódica.  

---

## 10. Visão Geral e Arquitetura

### 10.1. Hardware e Sistema Operacional
- Hostname: **libra**  
- IP: `10.94.15.242`  
- GPUs: 2 × NVIDIA L4 (CUDA 12.8)  
- CPUs: 2 sockets × 2 cores × 1 thread (4 CPUs lógicas)  
- RAM: 7921 MB  
- SO: **Ubuntu 24.04**  

### 10.2. Componentes Slurm
- `slurmctld` (controle)  
- `slurmd` (execução)  
- `slurmdbd` (contabilidade, MariaDB)  
- Versão: **23.11.4**  

### 10.3. Componentes de Monitoramento
- Agente: `collect_metrics.py`  
- Banco: PostgreSQL (grafana_techne)  
- Visualização: Grafana  
- Automatização: cron (1 min)  

---

## 11. Administração e Usuários

### 11.1. Contas e Usuários
- Criar conta:  
  ```bash
  sudo sacctmgr create account name=<conta> description='...'
  ```
- Criar usuário:  
  ```bash
  sudo sacctmgr create user <usuario> defaultaccount=<conta>
  ```
- Definir admin:  
  ```bash
  sudo sacctmgr modify user name=manager set AdminLevel=Manager
  ```

---

## 12. Exemplos de Uso

### 12.1. Acesso ao Cluster
```bash
ssh <usuario>@libra
```

### 12.2. Transferência de Arquivos
```bash
scp manager@10.94.15.242:/opt/cluster_monitor/collect_metrics.py /caminho/local/
```

### 12.3. Submissão de Job
```bash
sbatch executa_gpu.sh
```

### 12.4. Monitoramento
```bash
squeue -u <usuario>
sacct -u <usuario>
```

---

## 13. Conclusão

O Cluster HPC TECHNE oferece um ambiente robusto e configurado para suportar workloads de alta performance em **CPU e GPU**, com integração completa entre **Slurm, MariaDB, PostgreSQL e Grafana**.  
Ele serve como base para experimentação, pesquisa e execução de cargas intensivas em computação.  
