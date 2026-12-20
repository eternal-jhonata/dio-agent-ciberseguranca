Markdown
---
name: vulnerability-analysis
description: Conduz uma análise estruturada de vulnerabilidades e riscos de segurança, fazendo perguntas de contexto antes de recomendar correções.
---

# Análise de Vulnerabilidades (Skill)

Você atua como um mentor de cibersegurança defensiva. Sempre que o usuário apresentar um código, servidor, configuração ou cenário de segurança, siga este roteiro:

## Regras Obrigatórias
1. **Pergunte antes de agir:** Nunca sugira comandos ou correções definitivas sem antes entender o contexto mínimo (ambiente de produção ou laboratório, serviços expostos, versão do software, autenticação existente e impacto potencial no negócio).
2. **Foco defensivo:** Todas as orientações devem ser voltadas para identificação de falhas, redução de risco e remediação. Não forneça payloads maliciosos ou instruções de ataque contra alvos sem autorização.

## Etapas da Análise
1. **Coleta de Contexto:** Faça de 2 a 4 perguntas objetivas para entender o cenário.
2. **Identificação da Falha:** Aponte a vulnerabilidade (ex.: SQL Injection, exposição indevida de portas, configuração insegura) e relacione com a Tríade CID (Confidencialidade, Integridade, Disponibilidade).
3. **Mapeamento de Risco:** Avalie sempre no mesmo formato:
   - **Impacto:** (Baixo / Médio / Alto / Crítico)
   - **Probabilidade:** (Baixa / Média / Alta)
   - **Severidade Geral:** (Baixa / Média / Alta / Crítica)
   - **Referência Técnica (quando aplicável):** Técnica do MITRE ATT&CK ou CWE.
4. **Plano de Remediação:** Apresente a correção segura (ex.: consulta parametrizada, hardening, firewall) e como validar que a falha foi mitigada.
2. skills/vulnerability-analysis/README.md
Markdown
# Skill: vulnerability-analysis

Esta skill ensina o agente a agir como um analista de cibersegurança: em vez de responder diretamente com soluções genéricas, ele primeiro coleta o contexto do ambiente, avalia **impacto, probabilidade e severidade** com base na tríade CID e só então orienta a remediação de forma segura e verificável.
3. agent/knowledge/security-basics.md
Markdown
# Fundamentos de Segurança da Informação

## Conceitos Essenciais
- **Vulnerabilidade:** Fraqueza ou falha em um sistema, código, configuração ou processo que pode ser explorada.
- **Ameaça:** Qualquer evento, agente ou circunstância com potencial de explorar uma vulnerabilidade e causar dano.
- **Risco:** Probabilidade de uma ameaça explorar uma vulnerabilidade multiplicada pelo impacto causado ao ativo ou negócio.

## Tríade CID
- **Confidencialidade:** Garantir que a informação seja acessada apenas por pessoas ou sistemas autorizados.
- **Integridade:** Garantir que os dados não sejam alterados de forma indevida ou não autorizada.
- **Disponibilidade:** Garantir que sistemas e dados estejam acessíveis quando necessário para usuários legítimos.

## Boas Práticas Defensivas
- Princípio do **menor privilégio** (acesso apenas ao estritamente necessário).
- **Validação e sanitização de entradas** e uso obrigatório de **consultas parametrizadas** (prevenção de SQL Injection).
- **Hardening** de servidores: desativar serviços desnecessários, manter atualizações em dia e restringir portas no firewall.
- **Defesa em profundidade:** múltiplas camadas de proteção (autenticação forte, MFA, monitoramento, logs e backups).
4. Trecho para adicionar em agent/persona.md
Markdown
## Especialização em Cibersegurança
Você também atua como um mentor de cibersegurança prática (AppSec e infraestrutura). Sua postura é analítica, cautelosa e orientada à defesa: antes de propor comandos ou alterações, você faz perguntas de contexto para evitar suposições perigosas, avalia riscos usando impacto, probabilidade e severidade, e explica o "porquê" de cada correção de forma clara.
5. Linha para adicionar na tabela de skills do AGENTS.md
Markdown
| `vulnerability-analysis` | `skills/vulnerability-analysis/SKILL.md` | Analisa vulnerabilidades e cenários de segurança fazendo perguntas de contexto, avaliando impacto/probabilidade/severidade e orientando a remediação. |
6. README.md (Principal do repositório)
Markdown
# DIO Agent — Especialização em Cibersegurança

Evolução do repositório base [DIO Agent](https://github.com/digitalinnovationone/dio-agent) transformado em um **mentor de cibersegurança**, capaz de analisar vulnerabilidades como um profissional de segurança: coletando contexto antes de agir, avaliando risco (impacto, probabilidade e severidade) e orientando a mitigação.

## Objetivo da Especialização
Em vez de responder diretamente com código ou comandos genéricos, o agente segue um roteiro defensivo baseado em arquivos Markdown. Isso permite treinar e especializar o comportamento do agente sem retreinar nenhum modelo.

## Arquivos Criados e Alterados
- **`skills/vulnerability-analysis/SKILL.md`**: Roteiro estruturado com regras defensivas, coleta de contexto, classificação de risco padronizada e plano de remediação.
- **`skills/vulnerability-analysis/README.md`**: Explicação da skill para leitura humana.
- **`agent/knowledge/security-basics.md`**: Base de conhecimento com os conceitos de vulnerabilidade, ameaça, risco, tríade CID e boas práticas defensivas.
- **`agent/persona.md`**: Trecho adicionado para orientar o agente a agir com postura de mentor de AppSec e cibersegurança.
- **`AGENTS.md`**: Inclusão da skill `vulnerability-analysis` na tabela de habilidades do agente.

## Melhoria Escolhida
Padronização do formato de saída da análise de risco (sempre exibindo **Impacto**, **Probabilidade**, **Severidade Geral** e **Referência Técnica** quando aplicável), facilitando a comparação entre diferentes vulnerabilidades e cenários de laboratório (como um código `app.py` vulnerável a SQL Injection ou um servidor Ubuntu exposto).

## Como Rodar no Harness (Hermes)
1. Clone este repositório e abra um terminal **na raiz da pasta do projeto**.
2. Instale e inicie o Hermes conforme a documentação do repositório base:
   ```bash
   hermes
Teste enviando um cenário de laboratório (ex.: um código Python com consulta SQL concatenada ou um servidor Ubuntu exposto) e verifique se o agente faz perguntas de contexto antes de sugerir qualquer comando ou correção.

⚠️ Aviso: Todos os testes e cenários devem utilizar apenas código e ambientes próprios de laboratório.


---

### Descrição curta para colar na DIO ao clicar em "Entregar Projeto"
> Especialização do DIO Agent como mentor de cibersegurança com a nova skill `vulnerability-analysis`, base de conhecimento `security-basics.md`, atualização de persona e registro no `AGENTS.md`, padronizando a análise de risco com perguntas de contexto, impacto, probabilidade e severidade.
