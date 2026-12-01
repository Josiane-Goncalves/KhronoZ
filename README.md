# KhronoZ

> Cronômetro de protocolos clínicos: registra cada etapa, mede o tempo de cada uma e mostra onde o atendimento atrasa.

**Protótipo de portfólio. Usa apenas dados fictícios e não deve ser usado em atendimento real.**

## Problema

Em protocolos de tempo crítico (como sepse, AVC e infarto), várias equipes precisam agir em sequência e dentro de metas de tempo. Quando o registro de cada etapa e o aviso entre as equipes não ficam centralizados, os atrasos passam despercebidos e fica difícil reconstruir depois o que aconteceu e quando.

## Solução

O KhronoZ começa a contar o tempo na **abertura do protocolo** e acompanha cada **marco**, isto é, cada etapa esperada (por exemplo, coletar lactato ou iniciar o antibiótico), comparando-o com sua **meta de tempo**. Cada marco cumprido fica registrado com horário e autor, e a linha do tempo mostra o que está dentro ou fora da meta até o **encerramento**.

O sistema registra e mede. Ele não decide conduta clínica.

## Visão

Acionamento e confirmação das equipes, relatório final em PDF e painel com gráfico de tempo real versus meta.

## Escopo da versão 1

API REST em Java e Spring Boot, com o protocolo de sepse como primeiro modelo, e uma tela mínima para acompanhar as ocorrências.

**Endpoints**

| Método e caminho | O que faz |
|---|---|
| `POST /ocorrencias` | Abre uma ocorrência de protocolo |
| `POST /ocorrencias/{id}/marcos` | Registra um marco cumprido |
| `POST /ocorrencias/{id}/encerramento` | Encerra a ocorrência |
| `GET /ocorrencias/{id}/linha-do-tempo` | Consulta a linha do tempo |

**Regras de negócio**

1. Cada paciente pode ter no máximo uma ocorrência ativa do mesmo protocolo.
2. Uma ocorrência encerrada não aceita novos registros.
3. O mesmo marco não pode ser registrado duas vezes na mesma ocorrência.

## Fora de escopo (por enquanto)

Acionamento de equipes, relatório em PDF, login e perfis de acesso, tempo real, vários hospitais e deploy.

## Limites e cuidados

- Todos os dados são fictícios. Nenhum dado real de paciente deve ser inserido.
- O sistema registra e mede o tempo das etapas. Não sugere diagnóstico nem conduta clínica.
- As metas de tempo são cadastradas como dados e variam entre instituições; as do protocolo de exemplo são ilustrativas.

## Como rodar

Em breve.
