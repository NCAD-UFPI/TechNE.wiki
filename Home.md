<p align="center">
    <img width="911" height="274" alt="techne_logo_extended2-removebg-preview" src="https://github.com/user-attachments/assets/c1574ee7-f32c-4132-a9fa-c019c4c6a727" />
</p>

# TECHNE Wiki - Apresentação (Home)

## O que é um cluster?
<p align="center">
    <img width="300" height="300" alt="Server-amico" src="https://github.com/user-attachments/assets/1c3c8af3-205f-4da6-aeb7-5dc1adc8ad6b" />
</p>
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
Possui os seguintes recursos para a máquina virtual `libra`:
- **Memória RAM:** 32 GB  
- **CPU:** 2 vCPUs  
- **GPU:** 2 NVIDIA (L4)  
- **Armazenamento:** 200 GB  
- **Sistema Operacional:** Ubuntu 24.04.2 LTS
- **Processador (CPU):** INTEL(R) XEON(R) GOLD 6526Y.
- **Controladora de Áudio:** 82801I (ICH9 Family) HD Audio Controller.
- **Controladora de Rede:** Virtio network device com a interface enp6s18 e o IP 10.94.15.242.

## Tecnologias utilizadas
- **Proxmox** → Virtualização
- **Slurm** → Gerenciamento de jobs e recursos
- **MariaDB** → Banco de dados do Slurm

## Arquivos de configuração principais
- `slurm.conf` → Configuração do cluster, parâmetros de jobs, filas e recursos.  
- `slurmdbd.conf` → Configuração do banco de dados para armazenar os jobs submetidos.  
- **Permissões e Usuários** → Cada usuário possui diretório próprio em `/home/<usuario>/`  
- **Manager** → Usuário administrador responsável por gerenciar permissões e configurações.

