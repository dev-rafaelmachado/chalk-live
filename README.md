# Chalk

O Chalk transforma uma mesa de sinuca de casa em transmissão ao vivo: campeonatos, placar na TV, chances a cada bola, ranking entre amigos e, com uma câmera no teto, marcação automática.

Projeto de portfólio de Rafael e Taly. **Fase atual: planejamento.** Ainda não há código, só a documentação.

## Documentação

- [PRD](docs/prd.md): visão, para quem é, riscos e decisões em aberto.
- [Arquitetura](docs/arquitetura.md): o que roda na nuvem, o que roda na garagem e como conversam.
- [Histórias](docs/historias.md): 42 histórias em ordem de dependência, pacotes e mapa.

## Stack pensada

| Parte | Tecnologia |
| --- | --- |
| Motor de regras e API | Rust, com WebSocket para o tempo real |
| Web app e tela da TV | Next.js |
| Nó de visão | Python e YOLO nano, em notebook ou Raspberry Pi 5 |

## Por onde começar

1. Responder as decisões em aberto no [PRD](docs/prd.md#riscos-e-decisões-em-aberto).
2. Marcar em [Histórias](docs/historias.md) o que entra e o que fica fora.
3. Começar pela H01, o motor de regras. Todas as outras dependem dela.
