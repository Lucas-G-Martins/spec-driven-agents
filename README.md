# Agente Autonomo

Projeto de agente autonomo com memoria, reflection e evals, desenvolvido por mim durante a pos-graduacao em Engenharia de Software com IA Aplicada.

## Visao geral

Este repositorio registra a evolucao de um framework de agentes orientado por contratos, com foco em:

- planejamento e execucao de tarefas
- observabilidade e analise de traces
- diferentes arquiteturas cognitivas
- integracao com tools mockadas e externas
- memoria de curto e longo prazo
- evals para selecao de ferramentas e impacto de memoria

## Agentes do projeto

### `monitor-agent`
Agente principal do repositorio, voltado para monitoramento e diagnostico de incidentes operacionais. Ao longo do projeto evolui com modos `task_based`, `interactive`, `goal_oriented` e `autonomous`, alem de arquiteturas como ReAct, Plan-Execute e Reflection.

### `trace-analyzer`
Agente de observabilidade que inspeciona traces de execucao e gera diagnosticos estruturados sobre comportamento, desempenho e falhas.

### `backlog-decomposer`
Agente orientado a objetivos que transforma um objetivo de produto em backlog estruturado, com foco em product + engineering.

## Stack

- Python
- OpenAI API
- YAML para contratos e suites de eval
- MCP
- NumPy

## Como rodar

Exemplo com a versao mais completa do projeto:

```bash
cd AGENTE-AUTONOMO
pip install -r runtime/requirements.txt
python runtime/main.py memory-eval --agente monitor-agent --suite evals/suites/memory_impact_eval.yaml
```

Para uma execucao mais rapida:

```bash
python runtime/main.py memory-eval --agente monitor-agent --suite evals/suites/memory_impact_eval.yaml --max-casos 2
```

## Exemplo de caso de uso

O `monitor-agent` recebe um alerta operacional, consulta ferramentas e memoria relevante, compara contexto anterior e produz um diagnostico final com recomendacao de acao.
