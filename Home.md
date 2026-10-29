<p align="center">
    <img width="911" height="274" alt="techne_logo_extended2-removebg-preview" src="https://github.com/user-attachments/assets/c1574ee7-f32c-4132-a9fa-c019c4c6a727" />
</p>

# TECHNE Wiki - Apresentação (Home)

## O que é um cluster?
<p align="center">
    <img width="300" height="300" alt="Server-amico" src="https://github.com/user-attachments/assets/1c3c8af3-205f-4da6-aeb7-5dc1adc8ad6b" />
</p>
Um cluster de computadores é um conjunto de máquinas interconectadas que trabalham de forma coordenada para executar tarefas de alto desempenho. 
Ele é utilizado em pesquisa científica, inteligência artificial, big data e simulações complexas.

## Como funciona?
Os usuários submetem tarefas (jobs) que são distribuídas entre os nós do cluster. O gerenciador de filas (Slurm) organiza esses jobs, 
garantindo que os recursos de CPU, GPU e memória sejam usados da melhor forma.

## Para que é usado?
- Treinamento de modelos de **IA e Machine Learning**
- Simulações científicas
- Processamento paralelo de grandes volumes de dados
- Computação de alto desempenho (HPC)

## Arquitetura 

### Estrutura Geral

O cluster **TECHNE** segue uma arquitetura **distribuída** composta por **seis nós** principais, cada um com uma função específica dentro da operação do sistema:

- **Slurm-Master** → Gerenciador central (controle, autenticação, SLURM, banco de dados)
    
- **GPU-Node01 / GPU-Node02** → Nós de computação (execução de jobs)
    
- **LLMNode01** → Nó especializado em inferência de modelos de linguagem (LLMs)
    
- **Storage Node** → Servidor de armazenamento compartilhado
    
- **Monitoring Node** → Coleta e visualização de métricas do cluster
    

---

### Função de Cada Nó

| **Nó**              | **IP**        | **Função Principal**                       | **Serviços Críticos**                                                                       | **Recursos de Hardware**    |
| ------------------- | ------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------- | --------------------------- |
| **Slurm-Master**    | `10.94.80.10` | Gerenciador do cluster (Head Node)         | `slurmctld`, `slurmd`, `MariaDB`, autenticação SSH, gerenciamento de usuários, montagem NFS | CPU padrão, sem GPU         |
| **GPU-Node01**      | `10.94.80.xx` | Nó de computação principal                 | `slurmd`, execução de jobs intensivos (CPU/GPU)                                             | 2 × NVIDIA L4 (48 GB total) |
| **GPU-Node02**      | `10.94.80.xx` | Nó de jobs leves                           | `slurmd`, execução de tarefas curtas e pequenos scripts GPU                                 | 1 × NVIDIA L4 (24 GB)       |
| **LLMNode01**       | `10.94.80.xx` | Nó dedicado a LLMs (Large Language Models) | `vLLM`, modelo **Phi-3-mini-4k-instruct**, API HTTP local                                   | 1 × NVIDIA L4               |
| **Storage Node**    | `10.94.80.xx` | Armazenamento compartilhado                | Servidor NFS com `/shared`, `/home` e `/outputs`                                            | 2.5 TB SSD/NVMe             |
| **Monitoring Node** | `10.94.80.xx` | Monitoramento e métricas                   | `Grafana`, `Prometheus`, `PostgreSQL`, `collect_metrics.py`                                 | CPU padrão                  |
|                     |               |                                            |                                                                                             |                             |

## Detalhes dos Serviços

### **SLURM (Simple Linux Utility for Resource Management)**

O **SLURM** é o sistema responsável por **gerenciar filas e agendar jobs** no cluster.  
Ele organiza o uso de CPU, GPU e memória, garantindo que os recursos sejam alocados de forma eficiente.

- `slurmctld` → Daemon principal do controlador (executa no **Slurm-Master**)
    
- `slurmd` → Daemon de execução presente em cada nó de computação (`GPU-Node01`, `GPU-Node02`, `LLMNode01`)
    
- `slurmdbd` → Banco de dados do SLURM (armazenado via **MariaDB**)
    

---

### **Serviços de LLM**

O nó **LLMNode01** é dedicado a **inferência e testes de modelos de linguagem** (LLMs).  
Ele utiliza o **vLLM** como servidor de inferência, atualmente rodando o modelo:

- `Gemma-3-27b`
    
- API HTTP local acessível para integração de aplicações internas
    

---

### **NFS – Network File System**

O **Storage Node** atua como servidor de arquivos, exportando os diretórios principais via NFS:

- `/home` → Diretórios pessoais de usuários
    
- `/shared` → Área comum para projetos e datasets
    
- `/outputs` → Resultados de execuções e logs
    

---


### **Monitoramento e Métricas**

O **Monitoring Node** concentra os serviços de **coleta e visualização de métricas** de hardware e software:

- `Prometheus` → Coleta de métricas dos nós
    
- `Grafana` → Visualização em dashboards
    
- `collect_metrics.py` → Script interno que alimenta o Prometheus
    
- `PostgreSQL` → Armazena dados históricos e logs de performance

## Guia de Acesso ao Cluster TECHNE (NCAD-UFPI)

###  1. Processo de Credenciais

O acesso ao **Cluster TECHNE** é controlado pelo administrador do sistema (`manager`).  
Cada usuário possui uma conta **local** criada manualmente no nó de controle (**Slurm-Master**).

- Contas são criadas com:
```bash
sudo adduser <nome_do_usuario> 
```

- Diretório pessoal: 
```
/home/<usuario>/
```

- O administrador define a senha inicial e as permissões conforme o tipo de usuário
### 2. Acesso via SSH

O **Slurm-Master (`10.94.80.10`)** é o **único ponto de entrada** do cluster.  
Todo o acesso de usuários é realizado por este nó.

**Comando de acesso:**
```
ssh <usuario>@10.94.80.10
```
Durante o login, o sistema solicitará a senha configurada pelo administrador.  
Após autenticação, o usuário é direcionado ao seu diretório pessoal:
```
/home/<usuario>/
```
> È possível trocar a senha com o comando:
```bash
passwd 
```
### 3. Transferência de Arquivos

O **Slurm-Master** também atua como **gateway de transferência**.  
Os usuários podem enviar e receber arquivos utilizando **SCP** ou **SFTP**.
>**Importante:** os comandos de transferência devem ser executados **na máquina local**, não dentro da sessão SSH.
#### Upload de arquivo:
```
# 1. Arquivo:
scp <caminho_para_o_arquivo> usuario@10.94.80.10:/<diretorio_de_destino>
	
# 2. Diretório
scp -r <caminho_para_o_diretório> usuario@10.94.80.10:/<diretorio_de_destino>
```
#### Download de arquivo:
```
#1. Arquivo:
scp usuario@10.94.80.10:<caminho_para_o_arquivo> <diretório_de_destino>
	
# 2. Diretório
scp -r <caminho_para_o_diretório> usuario@10.94.80.10:/<diretorio_de_destino>
	
```
#### Sessão SFTP interativa:
- **Upload**
```
# 1. Inicia a conexão com o servidor remoto
sftp usuario@10.94.80.10
	
# 2. Envia o arquivo (da pasta onde foi iniciada a coneção) para o server remoto 
sftp> put arquivo.txt
	
```
- **Download**
```
# 1. Inicia a conexão com o servidor remoto
sftp usuario@10.94.80.10
	
# 2. Envia o arquivo (da pasta onde foi iniciada a coneção) para o server remoto 
sftp> get arquivo.txt
	
```
>Use `ls`, `cd`, `pwd`, `lpwd` e `exit` dentro do SFTP para navegar.

---
### 4. Resumo rápido

| Item                          | Valor / Situação Atual          |
| ----------------------------- | ------------------------------- |
| **Ponto de Acesso**           | `ssh <usuario>@10.94.80.10`     |
| **Gerenciamento de Usuários** | Local, via `adduser`            |
| **Autenticação**              | Senha local (PAM)               |
| **Transferência de Arquivos** | `scp` / `sftp` via Slurm-Master |
| **Administrador**             | `manager`                       |

## Como Usar o Cluster (Jobs e SLURM)

### 1. Fundamentos do SLURM

O **SLURM (Simple Linux Utility for Resource Management)** é o sistema responsável por gerenciar filas, agendar e monitorar *jobs* (tarefas) no **Cluster TECHNE**.  
Ele distribui eficientemente o uso de **CPU**, **GPU** e **memória** entre os nós de computação.

Cada tarefa submetida ao SLURM é chamada de **job** — um script que descreve os recursos necessários e o comando a executar.

---

####  Principais comandos SLURM

| Comando   | Função                             | Exemplo                   |
| --------- | ---------------------------------- | ------------------------- |
| `srun`    | Executa um comando interativamente | `srun hostname`           |
| `sbatch`  | Submete um job em lote             | `sbatch meu_script.slurm` |
| `squeue`  | Lista os jobs na fila              | `squeue -u <usuario>`     |
| `scancel` | Cancela um job específico          | `scancel <jobid>`         |
| `sinfo`   | Exibe o status dos nós e partições | `sinfo -N -l`             |

---

### 2. Accounts, Partições e Recursos do Cluster

 - **Accounts** em Slurm são usado em clusters de Computação de Alto Desempenho (HPC) com a finalidade da utilização de recursos e gerenciar limites de grupos. As contas são organizadas hierarquicamente, permitindo que associações entre usuários, clusters, partições e projetos gerenciem o acesso e prioridades de jobs, principalmente gerenciadas via [sacctmgr].

- Atualmente o cluster possui **três partições ativas** chamadas de  `debug: Partição para jobs rápidos ou testes`, `gpu: Partição responsável por jobs por intermediários` e `long: Partição de jobs que necessitam de um longo período de tempo de execução` que agrega, no momento, somente os nós de computação (GPU).

- Para ter acesso a uma determinada partição é necessário que seu usuário esteja vinculado a account correspondente. `debug: Todos os usuários do cluster tem acesso`, `gpu: Todos os usuários vinculados aos laboratórios de seus respectivos orientadores` e `long: Somente os professores têm acesso a essa partição`. 

#### Configuração Real

| Partição     | Nós incluídos            | GPUs          | CPUs Totais | MaxTime | Accounts Permitidas                      |  Prioridade |      
| ------------ | -------------------------| ------------- | ----------- | --------| ---------------------------------------- | ----------- |
| **debug**    | `gpunode01`, `gpunode02` | 3 × NVIDIA L4 | 28 vCPUs    | 30 min | `ncad`                                    |  `100`      |
| **gpu**      | `gpunode01`, `gpunode02` | 3 × NVIDIA L4 | 28 vCPUs    | 2 dias | `laboratórios`                            |  `50`       |
| **long**     | `gpunode01`, `gpunode02` | 3 × NVIDIA L4 | 28 vCPUs    | 7 dias | `professores`                             |  `10`       |

---

#### Detalhamento por Nó

| Nó            | Função                            | GPUs          | CPUs | Memória | Estado | 
| ------------- | --------------------------------- | ------------- | ---- | ------- | ------ | 
| **gpunode01** | Nó de alto desempenho (intensivo) | 2 × NVIDIA L4 | 16   | 62 GB   | UP     |
| **gpunode02** | Nó de jobs leves (rápidos)        | 1 × NVIDIA L4 | 12   | 31 GB   | UP     | 
| **llmnode01** | Nó dedicado a inferência de LLMs  | 1 × NVIDIA L4 | 12   | 31 GB   | UP     |

---

### 3. Submissão de Jobs (`sbatch`)

Os jobs são submetidos por meio de **scripts de submissão** com extensão `.slurm`.  
Cada script contém instruções para o SLURM sobre o uso de recursos e o comando a executar.

#### Estrutura básica de um script

```bash
#!/bin/bash
#SBATCH --job-name=meu_job        # Nome do job
#SBATCH --output=saida_%j.out     # Arquivo de saída (%j = JobID)
#SBATCH --error=erro_%j.err       # Arquivo de erro
#SBATCH --partition=gpu           # Partição
#SBATCH --nodes=1                 # Número de nós
#SBATCH --ntasks=1                # Número de tarefas
#SBATCH --gres=gpu:1              # Número de GPUs
#SBATCH --cpus-per-task=4         # CPUs por tarefa
#SBATCH --mem=8G                  # Memória total
#SBATCH --time=01:00:00           # Tempo máximo (hh:mm:ss)

# Carregar módulos necessários
module load cuda/12.5

# Comando do usuário
python3 meu_script.py
```
#### Exemplo 2 — Job GPU (Treinamento de IA)

Utiliza 1 GPU em `gpunode01` ou `gpunode02`.
``` bash
#!/bin/bash
#SBATCH --job-name=gpu_treinamento
#SBATCH --output=gpu_%j.out
#SBATCH --partition=gpu
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=02:00:00

module load cuda/12.5
python3 treino_modelo.py --epochs 50
```
#### Exemplo 3 — Job LLM (Inferência no llmnode01)

Executa uma tarefa de inferência utilizando o serviço **vLLM** no nó LLM.
``` bash
#!/bin/bash
#SBATCH --job-name=llm_inferencia
#SBATCH --output=llm_%j.out
#SBATCH --partition=debug
#SBATCH --nodelist=llmnode01
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=00:30:00

curl -X POST http://localhost:8000/infer -d '{"prompt": "Olá, TechNE!"}'
```
### 4. Monitoramento e Controle de Jobs
| Comando                   | Ação                  | Descrição                             |
| ------------------------- | --------------------- | ------------------------------------- |
| `squeue -u $USER`         | Ver seus jobs ativos  | Mostra ID, estado e tempo de execução |
| `scancel <jobid>`         | Cancelar um job       | Cancela o job especificado            |
| `sinfo -N`                | Ver nós disponíveis   | Exibe status e partições dos nós      |
| `scontrol show partition` | Detalhes de partições | Lista limites e parâmetros            |

### 5. Resumo rápido
| Item                     | Valor                                 |
| ------------------------ | ------------------------------------- |
| **Partições disponíveis**| `debug`, `gpu`, `long`                |            |
| **Nós de execução**      | `gpunode01`, `gpunode02`, `llmnode01` |
| **Total de GPUs**        | 4 × NVIDIA L4                         |
| **Comando de submissão** | `sbatch <script.slurm>`               |
| **Ver jobs ativos**      | `squeue -u <usuario>`                 |
| **Cancelar job**         | `scancel <jobid>`                     |


## Tecnologias utilizadas
- **Proxmox** → Virtualização
- **Slurm** → Gerenciamento de jobs e recursos
- **MariaDB** → Banco de dados do Slurm

## Arquivos de configuração principais
- `slurm.conf` → Configuração do cluster, parâmetros de jobs, filas e recursos.  
- `slurmdbd.conf` → Configuração do banco de dados para armazenar os jobs submetidos.  
- **Permissões e Usuários** → Cada usuário possui diretório próprio em `/home/<usuario>/`  
- **Manager** → Usuário administrador responsável por gerenciar permissões e configurações.

