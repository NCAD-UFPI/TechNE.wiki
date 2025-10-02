# Cluster HPC TECHNE

## 1. Visão Geral do Cluster

O cluster **TECHNE** é um ambiente de computação de alto desempenho (HPC) gerenciado pelo **Slurm**. Ele foi projetado para executar jobs intensivos em CPU e GPU, com foco em pesquisa e desenvolvimento.

- **Nó de Controle**: `libra`
- **Agendador de Tarefas**: `Slurm`
- **GPUs Disponíveis**: 2 x NVIDIA L4

## 2. Acesso e Submissão de Jobs

### 2.1. Conectando ao Cluster
Para acessar o cluster, use o comando SSH a partir de um terminal:
```bash
ssh <seu_usuario>@libra
