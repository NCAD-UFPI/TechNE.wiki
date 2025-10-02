# Cluster TECHNE - Monitoramento

## Tecnologias utilizadas
O monitoramento é feito com **Grafana** e **Prometheus**, que coletam métricas do sistema e exibem em dashboards interativos.

## Como acessar o dashboard?
O dashboard pode ser acessado em:
```
http://10.94.15.242:3000/
```

## O que está disponível no dashboard?
- **Uso de CPU**
- **Uso de memória**
- **Utilização da GPU**
- **Status dos jobs submetidos**
- **Histórico de execuções**

## Coleta de dados
As métricas são coletadas por **scripts Python** que rodam periodicamente via `cron`, enviando informações para o banco de dados de monitoramento.

## Próximas implementações
- **Alertas automáticos** (exemplo: temperatura da GPU acima do limite)  
- **Notificações por e-mail/Slack** para administradores  
