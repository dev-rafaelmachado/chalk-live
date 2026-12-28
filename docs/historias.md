# Histórias em ordem de dependência

São 42 histórias, e nenhuma depende de um número maior que o dela. Fazendo de cima para baixo, nada trava. A coluna “Depende de” mostra só o que vem logo antes. Na última coluna, troque “A decidir” por “Entra” ou “Fica fora”.

## Fundação

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H01** Motor de regras | Como jogador, quero que o sistema conheça as regras, para ninguém discutir de quem é a vez. | A mesma lista de jogadas sempre gera o mesmo estado: vez, grupos, faltas, bola 8 e vencedor. Cobre Bola 8 e Livre, com testes. | Nada | A decidir |
| **H02** API e tempo real | Como espectador, quero ver cada jogada na hora, sem recarregar a página. | Uma jogada enviada por um aparelho aparece nos outros em menos de 1 segundo e fica salva. | H01 | A decidir |
| **H03** Contas | Como jogador, quero minha conta, para meu histórico me acompanhar. | Dá para criar conta, entrar, sair e jogar como convidado sem conta. | H02 | A decidir |
| **H04** Grupos | Como organizador, quero um grupo de amigos, para separar nosso ranking dos outros. | Convite por link funciona, e há papéis de organizador e membro. | H03 | A decidir |
| **H05** Mesas | Como organizador, quero cadastrar a mesa da chácara, para os jogos apontarem para ela. | A mesa tem nome, dono, regra padrão e código próprio. | H04 | A decidir |

## Jogo

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H06** Marcação pelo celular | Como jogador, quero marcar bola, erro, defesa e falta com um toque, para jogar sem câmera. | Uma partida inteira é marcada pelo celular, e cada jogada guarda o horário. | H02 | A decidir |
| **H07** Correção | Como organizador, quero desfazer ou corrigir uma jogada, para um erro não estragar o placar. | Corrigir uma jogada antiga recalcula tudo o que veio depois, e fica registrado quem corrigiu. | H06 | A decidir |
| **H08** Acompanhar ao vivo | Como espectador, quero abrir um link e ver a partida, mesmo longe da chácara. | O link mostra placar, bolas restantes e lances, só para leitura. | H06 | A decidir |

## Campeonatos

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H09** Campeonato e inscrição | Como organizador, quero criar um campeonato e abrir a inscrição, para a galera entrar sozinha. | Dá para definir data e vagas, inscrever-se pelo link e fechar a lista. | H04 | A decidir |
| **H10** Pontos corridos | Como organizador, quero todos contra todos com semifinal e final, como no primeiro campeonato. | A ordem evita jogos seguidos da mesma pessoa quando possível. O desempate funciona até com todos iguais. | H06, H09 | A decidir |
| **H11** Mata-mata | Como organizador, quero mata-mata direto, para um campeonato rápido. | Funciona com qualquer número de jogadores, com folga na primeira rodada quando preciso. | H10 | A decidir |
| **H12** Dupla eliminação | Como jogador, quero uma segunda chance na chave de baixo, para não sair na primeira derrota. | As chaves de cima e de baixo andam sozinhas até a final. | H11 | A decidir |
| **H13** Suíço | Como organizador, quero rodadas entre pessoas de campanha parecida, para grupos grandes. | Ninguém repete adversário enquanto houver outra opção. | H10 | A decidir |
| **H14** Montagem livre | Como organizador, quero montar meu próprio formato, para fugir dos modelos. | Dá para combinar fases, melhor de 1, 3 ou 5 e número de classificados. | H11 | A decidir |
| **H15** Recomendador | Como organizador, quero dizer quantas pessoas e quanto tempo tenho, e receber um formato que caiba. | Para 4 pessoas e 60 minutos, sugere um formato com duração estimada. A média real das partidas substitui o chute inicial. | H11 | A decidir |
| **H16** Montar de longe, iniciar na mesa | Como organizador, quero deixar tudo pronto de casa e só iniciar na mesa. | O campeonato fica agendado para a mesa e começa com um toque. | H05, H10 | A decidir |

## TV e dispositivos

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H17** Pareamento | Como organizador, quero parear a TV e a câmera com o código da mesa, para o sistema saber o que é cada tela. | Cada aparelho tem um papel: câmera, TV oficial ou espectador. O pareamento sobrevive a reiniciar. | H05 | A decidir |
| **H18** Placar na TV | Como espectador, quero a TV mostrando placar, bolas e próximos jogos, para acompanhar sem celular. | A página abre em tela cheia, é legível de longe em 24 polegadas e troca de jogo sozinha. | H08, H17 | A decidir |

## Ranking, estatísticas e gamificação

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H19** Estatísticas | Como jogador, quero ver vitórias, acerto, sequência e faltas, para saber como estou evoluindo. | O perfil mostra os números por período, só com partidas da conta. | H03, H06 | A decidir |
| **H20** Rating | Como jogador, quero um rating tipo Elo, geral e por grupo, para vencer alguém forte valer mais. | Os dois rankings se atualizam no fim da partida. Corrigir um resultado recalcula o rating. | H04, H06 | A decidir |
| **H21** Chances ao vivo | Como espectador, quero ver a chance de cada um vencer, para a partida ter emoção. | A chance parte do rating e do histórico e muda a cada bola. | H20 | A decidir |
| **H22** Card do jogador | Como jogador, quero um card compartilhável, para mandar no grupo. | O card sai como imagem e link, com foto, rating e melhores números. O jogador escolhe a foto e pode deixar o card privado. | H19, H20 | A decidir |
| **H23** Desafios | Como jogador, quero desafiar alguém de rating maior, para ganhar mais pontos. | O convite mostra quanto cada um ganha ou perde antes do aceite. | H20 | A decidir |
| **H24** Conquistas | Como jogador, quero selos por feitos, como matar a 8 de tabela ou vencer alguém 200 pontos acima. | O selo aparece na hora e fica no perfil. | H19, H20 | A decidir |
| **H25** Temporadas | Como jogador, quero o ranking recomeçando a cada três meses, para sempre ter chance. | A temporada fecha sozinha, guarda o pódio e dá selo permanente a quem venceu. | H20 | A decidir |
| **H26** Rivalidades | Como jogador, quero o histórico contra meu maior rival, para ter zoeira com dados. | Depois de um número definido de confrontos, a dupla vira clássico, com placar acumulado. | H19 | A decidir |

## Câmera e visão

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H27** Nó da câmera | Como organizador, quero ligar a câmera de cima da mesa e calibrar uma vez, para ela só funcionar. | O nó pareia pelo código, encontra as bordas e as caçapas e avisa se a câmera saiu do lugar. | H17 | A decidir |
| **H28** Modelo das bolas | Como desenvolvedor, quero um YOLO nano treinado na mesa real, para reconhecer cada bola. | Há fotos anotadas da câmera definitiva, e o acerto por bola é medido em fotos fora do treino. | H27 | A decidir |
| **H29** Leitura da mesa parada | Como sistema, quero ler a mesa só quando tudo para, para rodar em hardware simples. | Um detector leve de movimento dispara a leitura, que devolve a posição de cada bola. | H28 | A decidir |
| **H30** Jogadas automáticas | Como jogador, quero que a câmera marque as bolas que caíram, para ninguém largar o taco. | O nó compara a mesa antes e depois e envia eventos como “a 5 caiu” ou “a branca caiu”. O motor decide a vez. | H29 | A decidir |
| **H31** Revisão de dúvida | Como organizador, quero que a câmera pergunte quando não tiver certeza, para não marcar errado. | Abaixo de uma confiança mínima, o celular pede confirmação antes de valer. | H07, H30 | A decidir |
| **H32** Fila sem internet | Como organizador, quero que nenhuma jogada se perca se a internet cair. | O nó guarda os eventos em ordem e envia tudo quando a conexão volta, sem repetir nenhum. | H30 | A decidir |
| **H33** Mesa real na TV | Como espectador, quero ver a mesa desenhada com as bolas no lugar certo. | A TV mostra as posições reais logo depois que a mesa para. | H18, H29 | A decidir |

## Inteligência de jogada

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H34** Dificuldade da tacada | Como jogador, quero saber quão difícil era a tacada, para o mérito aparecer. | Cada tacada recebe uma chance de acerto calculada por ângulo de corte, distâncias e bolas no caminho, sem treinar outro modelo. | H29 | A decidir |
| **H35** Chance em cada bola | Como espectador, quero ver na TV a chance de cada bola cair, como em transmissão de verdade. | Cada bola válida mostra a porcentagem, com a mais fácil destacada. | H33, H34 | A decidir |
| **H36** Modos de visibilidade | Como organizador, quero escolher quem vê as chances, para não dar cola a quem joga. | Três modos por campeonato. **Festa:** tudo mostra. **Só celular:** a TV oficial esconde. **Competitivo:** todos veem só depois da tacada. | H35 | A decidir |
| **H37** Acerto acima do esperado | Como jogador, quero saber se acerto mais do que o esperado, como o gol esperado do futebol. | O perfil compara as bolas mortas com a soma das chances e lista as mais difíceis. | H19, H30, H34 | A decidir |
| **H38** Chances com a posição da mesa | Como espectador, quero que a chance de vitória leve em conta onde as bolas estão. | Com bolas fáceis na mesa, a chance de quem está na vez sobe. | H21, H34 | A decidir |

## Clipes

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H39** Gravação contínua | Como organizador, quero a câmera sempre gravando os últimos minutos, sem encher o disco. | O nó guarda de 2 a 3 minutos e apaga o resto. Nada sobe para a nuvem sozinho. | H27 | A decidir |
| **H40** Clipar pelo celular | Como espectador, quero apertar um botão e salvar o lance que acabou de acontecer. | O trecho sobe para a nuvem e vira link do grupo. Quem aparece pode pedir a remoção. | H08, H39 | A decidir |
| **H41** Lance da noite | Como jogador, quero que a jogada mais difícil que entrou vire clipe, para mandar no grupo. | No fim da noite, a plataforma escolhe o lance e publica o clipe com a chance que ele tinha. | H37, H40 | A decidir |

## Reprodução

| Feature | História | Pronto quando | Depende de | Decisão |
| --- | --- | --- | --- | --- |
| **H42** Guia de montagem | Como visitante do portfólio, quero montar a minha mesa igual, seguindo um passo a passo. | Alguém de fora monta do zero só com o guia, a lista de peças e o vídeo. | H30 | A decidir |

## Pacotes: o que cada objetivo traz junto

O lance da noite é o objetivo mais caro: exige 17 histórias antes. O campeonato na TV com marcação pelo celular fecha com 12 e não precisa de câmera.

| Objetivo | Você escolhe | Vem junto, em ordem | Total |
| --- | --- | --- | --- |
| Ranking, chances e card | H21, H22 | H01 a H04, H06, H19, H20 | 9 |
| Outra pessoa montar igual | H42 | H01 a H05, H17, H27 a H30 | 11 |
| Campeonato na TV, marcado no celular | H16, H18 | H01 a H06, H08 a H10, H17 | 12 |
| Câmera marcando com segurança | H31, H32 | H01 a H07, H17, H27 a H30 | 14 |
| Chance em cada bola, com os três modos | H36 | H01 a H06, H08, H17, H18, H27 a H29, H33 a H35 | 16 |
| Lance da noite | H41 | H01 a H06, H08, H17, H19, H27 a H30, H34, H37, H39, H40 | 18 |

Os pacotes dividem a mesma base. Depois do campeonato na TV, a câmera com revisão e fila pede só mais 7 histórias: H07 e H27 a H32.

## Mapa de dependências

A seta sai do que precisa estar pronto e chega em quem depende dele.

```mermaid
flowchart LR
  subgraph b0["Fundação"]
    H01["H01 Motor de regras"]
    H02["H02 API e tempo real"]
    H03["H03 Contas"]
    H04["H04 Grupos"]
    H05["H05 Mesas"]
  end
  subgraph b1["Jogo"]
    H06["H06 Marcação pelo celular"]
    H07["H07 Correção"]
    H08["H08 Acompanhar ao vivo"]
  end
  subgraph b2["Campeonatos"]
    H09["H09 Campeonato e inscrição"]
    H10["H10 Pontos corridos"]
    H11["H11 Mata-mata"]
    H12["H12 Dupla eliminação"]
    H13["H13 Suíço"]
    H14["H14 Montagem livre"]
    H15["H15 Recomendador"]
    H16["H16 Montar de longe, iniciar na mesa"]
  end
  subgraph b3["TV e dispositivos"]
    H17["H17 Pareamento"]
    H18["H18 Placar na TV"]
  end
  subgraph b4["Ranking, estatísticas e gamificação"]
    H19["H19 Estatísticas"]
    H20["H20 Rating"]
    H21["H21 Chances ao vivo"]
    H22["H22 Card do jogador"]
    H23["H23 Desafios"]
    H24["H24 Conquistas"]
    H25["H25 Temporadas"]
    H26["H26 Rivalidades"]
  end
  subgraph b5["Câmera e visão"]
    H27["H27 Nó da câmera"]
    H28["H28 Modelo das bolas"]
    H29["H29 Leitura da mesa parada"]
    H30["H30 Jogadas automáticas"]
    H31["H31 Revisão de dúvida"]
    H32["H32 Fila sem internet"]
    H33["H33 Mesa real na TV"]
  end
  subgraph b6["Inteligência de jogada"]
    H34["H34 Dificuldade da tacada"]
    H35["H35 Chance em cada bola"]
    H36["H36 Modos de visibilidade"]
    H37["H37 Acerto acima do esperado"]
    H38["H38 Chances com a posição da mesa"]
  end
  subgraph b7["Clipes"]
    H39["H39 Gravação contínua"]
    H40["H40 Clipar pelo celular"]
    H41["H41 Lance da noite"]
  end
  subgraph b8["Reprodução"]
    H42["H42 Guia de montagem"]
  end
  H01 --> H02
  H02 --> H03
  H03 --> H04
  H04 --> H05
  H02 --> H06
  H06 --> H07
  H06 --> H08
  H04 --> H09
  H06 --> H10
  H09 --> H10
  H10 --> H11
  H11 --> H12
  H10 --> H13
  H11 --> H14
  H11 --> H15
  H05 --> H16
  H10 --> H16
  H05 --> H17
  H08 --> H18
  H17 --> H18
  H03 --> H19
  H06 --> H19
  H04 --> H20
  H06 --> H20
  H20 --> H21
  H19 --> H22
  H20 --> H22
  H20 --> H23
  H19 --> H24
  H20 --> H24
  H20 --> H25
  H19 --> H26
  H17 --> H27
  H27 --> H28
  H28 --> H29
  H29 --> H30
  H07 --> H31
  H30 --> H31
  H30 --> H32
  H18 --> H33
  H29 --> H33
  H29 --> H34
  H33 --> H35
  H34 --> H35
  H35 --> H36
  H19 --> H37
  H30 --> H37
  H34 --> H37
  H21 --> H38
  H34 --> H38
  H27 --> H39
  H08 --> H40
  H39 --> H40
  H37 --> H41
  H40 --> H41
  H30 --> H42
```
