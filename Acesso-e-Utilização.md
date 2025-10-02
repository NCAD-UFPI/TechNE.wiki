# Cluster TECHNE - Acesso e Utilização

## Como acessar o cluster?
Para acessar a máquina virtual do cluster, utilize o comando no terminal:

```bash
ssh <usuario>@<ip-do-cluster>
```

Cada usuário possui seu diretório em `/home/<usuario>/` com a seguinte estrutura:

```
/home/<usuario>/
 ├── jobs/        # scripts de submissão do SLURM (.sh)
 ├── scripts/     # códigos Python de teste (.py)
 └── outputs/     # saídas e logs dos jobs (.out e .err)
```

## Transferência de arquivos
Para transferir arquivos (datasets, scripts, etc) para o cluster, utilize `scp`:

```bash
scp arquivo.py <usuario>@<ip-do-cluster>:/home/<usuario>/scripts/
scp dataset.zip <usuario>@<ip-do-cluster>:/home/<usuario>/datasets/
```

## Submissão de jobs
Um job é um script `.sh` que referencia o código Python e dataset a ser processado. Exemplo de `job.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=teste
#SBATCH --output=/home/<usuario>/outputs/output.out
#SBATCH --error=/home/<usuario>/outputs/error.err
#SBATCH --time=01:00:00
#SBATCH --gres=gpu:1
#SBATCH --mem=8G

srun python3 /home/<usuario>/scripts/treinamento.py /home/<usuario>/datasets/dataset.zip
```

### Submeter um job
```bash
sbatch /home/<usuario>/jobs/job.sh
```

### Cancelar um job
```bash
scancel <job_id>
```

### Verificar status da fila
```bash
squeue
```

### Monitorar jobs em execução
```bash
scontrol show job <job_id>
```
