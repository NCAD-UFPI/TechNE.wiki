# Cluster TECHNE - Acesso e Utilização

## Como acessar o cluster?

<p align="center">
    <img width="300" height="300" alt="Add User-amico" src="https://github.com/user-attachments/assets/bd665f5e-6e67-458f-b57f-f20ce037854d" />
</p>

Para acessar a máquina virtual do cluster, utilize o comando no terminal:

```bash
ssh <usuario>@<ip-do-cluster>
```
- Após inserir o comando, você será solicitado a digitar sua senha.

---

Uma vez conectado, você estará no seu diretório de usuário `(/home/<seu_nome_de_usuario>)`. É uma boa prática organizar seus scripts e arquivos de dados em subdiretórios.

#### Cada usuário possui seu diretório em `/home/<usuario>/` com a seguinte estrutura:

```
/home/<usuario>/
 ├── jobs/        # scripts de submissão do SLURM (.sh)
 ├── scripts/     # códigos Python de teste (.py)
 └── outputs/     # saídas e logs dos jobs (.out e .err)
```

## Transferência de arquivos
Para transferir arquivos (datasets, scripts, etc) para o cluster, utilize `scp`:
‼️**DO TERMINAL DO SISTEMA E NÃO NO TERMINAL DO CLUSTER**

```bash
scp arquivo.py <usuario>@<ip-do-cluster>:/home/<usuario>/scripts/
scp dataset.zip <usuario>@<ip-do-cluster>:/home/<usuario>/datasets/

# Mais detalhado

# Para transferir um arquivo local para o cluster
scp /caminho/para/o/seu/arquivo.py <seu_nome_de_usuario>@libra:/home/<seu_nome_de_usuario>/

# Para transferir um diretório inteiro
scp -r /caminho/para/o/seu/diretorio <seu_nome_de_usuario>@libra:/home/<seu_nome_de_usuario>/
```

## Submissão de jobs
<p align="center">
    <img width="300" height="300" alt="Version control-cuate" src="https://github.com/user-attachments/assets/7ce3981c-ed7d-4029-abfc-4f341eac9ba2" />
</p>

O Slurm não executa seu programa diretamente. Em vez disso, você cria um script de shell `(normalmente com a extensão .sh)` que contém as diretivas `#SBATCH` para solicitar recursos do cluster.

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
---

### Submeter um job

#### Quando seu script estiver pronto, use o comando `sbatch` para enviá-lo ao agendador.

```bash
sbatch /home/<usuario>/jobs/job.sh
```
- O Slurm responderá com o ID do job, por exemplo: `Submitted batch job 123.`

---

### Cancelar um job
```bash
scancel <job_id>
```

---

### Verificar status da fila
#### Você pode verificar o status do seu job na fila do Slurm.
* Verificar a fila: O comando squeue mostra os jobs ativos e pendentes.

```bash
squeue
```

1. `PD`: Job Pendente (aguardando recursos).

2. `R`: Job em Execução.

3. `CF`: Job em Configuração (alocando recursos).

#### Monitorar jobs em execução

```bash
scontrol show job <job_id>
```

---

### Acessando a Saída do seu Job
* Por padrão, o Slurm cria um arquivo de saída `(slurm-<jobid>.out)` no diretório de outputs em que você submeteu o job. Este arquivo contém a saída padrão `(stdout)` e os erros `(stderr)` do seu programa. Use o comando `cat` ou `less` para visualizá-lo.

```Bash
cat slurm-123.out
```

#### Conteúdo do Arquivo de saída: Dentro desse arquivo, você encontrará:
   1. As mensagens de echo que você incluiu no seu script de job.
   2. A saída padrão (stdout) do seu programa.
   3. Mensagens de erro (stderr) geradas pelo seu programa.

* O que esperar no arquivo de saída
Vamos considerar um exemplo de um job simples que solicita 1 GPU e executa um script Python para imprimir a ID da GPU.

Script de Job `(gpu_info.sh)`:

```Bash

#!/bin/bash
#SBATCH --job-name=gpu_info
#SBATCH --partition=debug
#SBATCH --gres=gpu:1
#SBATCH --time=00:05:00

# Exemplo de script Python que imprime a ID da GPU
python3 -c "import os; print(f'GPU alocada: {os.environ.get("SLURM_STEP_GPUS", "Nenhuma GPU")}')"

echo "Job concluído com sucesso."
```

* O que você espera ver no arquivo `slurm-<jobid>.out`:
```
GPU alocada: 0
Job concluído com sucesso.`
```
* Se o seu job não solicitou GPUs ou falhou, a saída pode ser diferente. A chave é que o arquivo de log reflete exatamente o que o seu programa imprimiria se fosse executado diretamente no terminal.

---

### Verificando a Saída
Para ver o conteúdo do arquivo, use o comando cat.

```Bash

# Depois que seu job for concluído (por exemplo, jobid 123)
cat slurm-123.out
```
#### Compreender a saída é crucial para depurar jobs que falharam ou para confirmar que a sua execução foi bem-sucedida.