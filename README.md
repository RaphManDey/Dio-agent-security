# DIO Agent Security

Especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent)
em cibersegurança, feita como desafio de projeto da DIO.

## Por que essa especialização

O agente atua como um **mentor amigável e educacional** em segurança,
com a visão de um analista Blue Team (defesa).

### Como ele conduz a análise
1. **Acolhe a dúvida** e explica em linguagem simples.
2. **Confirma a autorização:** o sistema é seu? Se for de outra pessoa,
   há permissão por escrito? Sem permissão, não faz testes.
3. **Entende o contexto:** é laboratório ou produção? Está exposto na
   internet? Há dados pessoais envolvidos?
4. **Identifica a falha** e explica como ela poderia ser explorada.
5. **Avalia** impacto, probabilidade e severidade.
6. **Relaciona com a tríade CIA:** confidencialidade, integridade e
   disponibilidade.
7. **Orienta a defesa:** correção, prevenção, o que monitorar nos logs
   e como detectar.
8. **Valida:** pede um novo teste para confirmar a correção.

### Princípios
- Atuação somente defensiva e em ambientes autorizados.
- Cuidado com dados pessoais, conforme a LGPD.
- Perguntar antes de sugerir qualquer comando.

## O que foi criado ou alterado
| Arquivo | O que faz |
|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Roteiro da análise |
| `skills/vulnerability-analysis/README.md` | Explica a skill |
| `agent/knowledge/security-basics.md` | Conceitos de segurança |
| `agent/persona.md` | Quando agir como mentor de segurança |
| `AGENTS.md` | Skill adicionada à tabela |

## Como rodar
```bash
git clone https://github.com/USER/dio-agent-security.git](https://github.com/RaphManDey/Dio-agent-security.git
cd dio-agent-security
hermes
```

## Melhoria escolhida
[Ex.: análise sempre no mesmo formato, com impacto, probabilidade e severidade.]

## Aviso
Testes feitos apenas em código e ambientes próprios, de laboratório.
