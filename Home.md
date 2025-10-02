
<img width="911" height="274" alt="techne_logo_extended2-removebg-preview" src="https://github.com/user-attachments/assets/c1574ee7-f32c-4132-a9fa-c019c4c6a727" />


# TECHNE Wiki - Apresentação (Home)

## O que é um cluster?
Um **cluster de computadores** é um conjunto de máquinas interconectadas que trabalham de forma coordenada para executar tarefas de alto desempenho. 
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
O cluster **TECHNE** foi configurado em uma máquina virtual que atua como **controlador e nó de trabalho**.  
Possui os seguintes recursos:
- **Memória RAM:** 32 GB  
- **CPU:** 4 vCPUs  
- **GPU:** 2 NVIDIA (L4)  
- **Armazenamento:** 200 GB  
- **Sistema Operacional:** Ubuntu 24.04.2 LTS

## Tecnologias utilizadas
- **Proxmox** → Virtualização
- **Slurm** → Gerenciamento de jobs e recursos
- **MariaDB** → Banco de dados do Slurm

## Arquivos de configuração principais
- `slurm.conf` → Configuração do cluster, parâmetros de jobs, filas e recursos.  
- `slurmdbd.conf` → Configuração do banco de dados para armazenar os jobs submetidos.  
- **Permissões e Usuários** → Cada usuário possui diretório próprio em `/home/<usuario>/`  
- **Manager** → Usuário administrador responsável por gerenciar permissões e configurações.

