# PRD da plataforma de sinuca

Escrito em 27 de dezembro de 2026. As features estão em [historias.md](historias.md) e o desenho técnico em [arquitetura.md](arquitetura.md).

## Visão

A plataforma transforma uma mesa de sinuca de casa em transmissão ao vivo: placar na TV, chances a cada bola, ranking entre amigos e, com a câmera, marcação automática.

Hoje o campeonato entre amigos vive no papel ou no grupo do WhatsApp. O placar se perde, ninguém sabe quem está melhor e a graça acaba junto com o jogo. O primeiro campeonato na chácara, com cinco jogadores e marcação pelo celular, já testou o placar, as chances e as cartinhas.

**Para quem é**

- **Jogador:** se inscreve, joga, acompanha as próprias estatísticas e compartilha o card.
- **Organizador:** cria o campeonato, escolhe o formato, inicia na mesa e corrige erros.
- **Espectador:** assiste pela TV da mesa ou pelo celular, de qualquer lugar.

**O que orienta as escolhas**

- **Funciona sem câmera.** A visão é mais uma forma de marcar, nunca a única.
- **Montar de longe.** O campeonato fica pronto de qualquer lugar e só é iniciado na mesa.
- **Reproduzível e opinativo.** Outra pessoa consegue montar igual com o guia: câmera, modelo e suporte definidos, sem trocar peça por peça.
- **Projeto de portfólio** de Rafael e Taly, sem prazo curto e com qualidade de produto.

## Riscos e decisões em aberto

O maior risco é a câmera confundir bolas ou perder a bola que caiu. Por isso H07 e H31 valem tanto quanto o modelo.

| Risco | O que pode acontecer | Como reduzir |
| --- | --- | --- |
| Bola lisa e listrada parecidas de cima | Dependendo do giro, a listra some e o modelo troca a bola | Comparar com a leitura anterior: uma bola que já caiu não volta |
| Luz e reflexo da garagem | O acerto muda entre dia e noite | Luminária fixa sobre a mesa e fotos de treino nas duas condições |
| Gente na frente da câmera | A leitura falha com braço ou taco sobre a mesa | Só ler com a mesa parada e livre, e repetir se faltar bola |
| Faltas que a foto não mostra | Bola errada primeiro e dois toques não aparecem no antes e depois | Continuam marcadas pelo celular |
| Internet da chácara | A fila salva as jogadas, mas a TV para se o motor só existir na nuvem | Escrever o motor como biblioteca, para também rodar no nó local |
| Licença do YOLO | Algumas versões usam licença que obriga a abrir o código | Conferir a licença antes de escolher a versão |

**Para Rafael e Taly decidirem**

- [ ] Onde a visão roda primeiro: no notebook levado à chácara ou em um Raspberry Pi comprado para isso?
- [ ] A VPS de cerca de R$ 39,90 por mês entra desde o começo, ou dá para iniciar em um serviço gratuito?
- [ ] Qual é a regra oficial da casa para bola 8 na saída, falta e definição de lisas e listradas?
- [ ] O terceiro modo de visibilidade é o Competitivo, em que todos só veem a chance depois da tacada?
- [ ] Como comparar no ranking geral grupos que nunca jogaram entre si?
- [ ] Quem faz o quê entre os dois, e qual é o nome do projeto?
