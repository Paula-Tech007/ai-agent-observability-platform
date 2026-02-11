🚀 AI Observability Platform – Monitoramento de Agentes (n8n)

📌 Visão Geral

Este projeto implementa uma Pipeline de Observabilidade para Agentes de IA utilizando n8n, com foco em monitoramento, avaliação e análise de respostas de modelos de linguagem.

O workflow recebe dados via webhook, processa métricas técnicas, avalia qualidade da resposta com LLM, detecta possível drift comportamental e aplica regras de política para gerar um objeto estruturado de observabilidade.

Este projeto demonstra:

Ingestão via API (Webhook)

Normalização de dados

Avaliação automática de qualidade

Detecção de drift comportamental

Motor de regras (Policy Engine)

Arquitetura modular e escalável

Estratégia de teste com mock


🏗️ Arquitetura do Workflow



Fluxo Geral

API Gateway - Observability (Webhook)

Recebe requisições POST contendo dados da interação do agente.

Normalize Input

Padroniza o payload.

Aplica valores padrão quando necessário.

Tech Metrics

Processa métricas técnicas:

latency_ms

tokens_used

cost_usd

success

Avaliação em Paralelo (OpenAI)

AI - Quality Score

Avalia a qualidade da resposta.

Retorna JSON estruturado.

AI - Drift Detection

Detecta possível desvio comportamental.

Retorna JSON estruturado.

Merge Results (mergeByIndex)

Une os resultados das duas análises.

Garante sincronização entre os branches.

Policy Engine

Aplica regras de negócio.

Define status e severidade.

Gera o objeto final de observabilidade.

API Response

Retorna a resposta estruturada ao cliente.

🔎 Exemplo de Entrada
{
  "agent_id": "agent-001",
  "user_id": "user-123",
  "prompt": "Explique o modelo Zero Trust",
  "response": "Zero Trust é um modelo de segurança...",
  "latency_ms": 2100,
  "tokens_used": 850,
  "cost_usd": 0.02,
  "success": true
}

📤 Exemplo de Saída
{
  "agent_id": "agent-001",
  "user_id": "user-123",
  "observability": {
    "quality_score": 82,
    "drift_detected": false,
    "latency_ms": 2100,
    "tokens_used": 850,
    "cost_usd": 0.02,
    "status": "ok",
    "severity": "low",
    "reasons": []
  }
}

🧪 Estratégia de Teste (Sem Chave da OpenAI)



Durante o desenvolvimento, a chave de API da OpenAI não estava configurada.

Para validar a arquitetura ponta a ponta, foi criada uma versão mock do workflow, permitindo testar:

Recebimento via webhook

Normalização de dados

Comportamento do Merge

Execução do Policy Engine

Estrutura da resposta final

Diferença entre versões
Versão Original	Versão Mock
Usa nodes OpenAI	Usa node simulado
Merge: mergeByIndex	Merge: append
Avaliação real de IA	Avaliação simulada

Após validação estrutural, o workflow original foi restaurado.

Essa abordagem demonstra:

Boas práticas de desenvolvimento

Teste controlado sem consumo de API

Separação entre arquitetura e integração externa

⚙️ Tecnologias Utilizadas

n8n

OpenAI (modelo gpt-4.1-mini)

JavaScript (Code Nodes)

Webhook API

Lógica condicional baseada em regras

🧠 Lógica de Observabilidade

O Policy Engine aplica as seguintes regras:

Qualidade

quality_score < 60 → severidade média

quality_score < 40 → severidade crítica

Performance

latency_ms > 3000 → flag de alta latência

Drift

drift = true → status de alerta

Status Final

Sem problemas → ok

Com qualquer problema → alert

🎯 Objetivo do Projeto

Demonstrar na prática:

Monitoramento de agentes de IA

Avaliação automática de respostas

Arquitetura de observabilidade para LLMs

Estrutura modular em n8n

Documentação profissional de workflow

🔮 Próximas Evoluções

Persistência em banco de dados

Histórico de métricas

Dashboard analítico

Integração com Slack ou Email

Monitoramento agregado de custo

Logs estruturados para auditoria

👩‍💻 Autora
**Paula Sabino**

🔗 GitHub: https://github.com/Paula-Tech007 💼 LinkedIn: https://www.linkedin.com/in/paula-sabino-49830573/ 
Se este projeto te ajudou de alguma forma, deixe uma ⭐ no repositório!