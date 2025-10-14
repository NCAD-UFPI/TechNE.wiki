# Problemas com o cluster.

## Estado do nó
### `State=IDLE`
- ✅ Está pronto para uso.
-----
### `State=Down`
- 🚫 Pode estar relacionado a falta de energia, nesse caso, será necessário reiniciar os processos do slurm: `slurmd` e `slurmctld`
```
sudo systemctl restart slurmd
sudo systemctl restart slurmctld
sudo scontrol update nodename=libra state=resume
```

Em seguida verificar o estado do nó através do comando:
```
sinfo
# ou
scontrol show nodes
```
-----
### `State=MIX` & `State=Alloc`

- 🚀 State=MIX → Está parcialmente ocupado _(Recursos disponíveis, ex: CPU, GPU)_
- 🔒 State=Alloc → Está totalmente ocupado, os Jobs a seguir ficarão pendentes.

