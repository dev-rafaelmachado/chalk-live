# Arquitetura do Chalk

Tudo que é organização mora na nuvem. Na chácara fica só o que precisa estar perto da mesa: câmera, nó de visão e TV.

```mermaid
flowchart TB
  subgraph nuvem["Nuvem (VPS)"]
    motor["Motor de regras<br/>Rust: vez e chances"]
    dados[("Dados<br/>histórico e clipes")]
    web["Web app<br/>Next.js"]
    api["API e tempo real<br/>contas, campeonatos, mesas e WebSocket"]
  end
  subgraph garagem["Garagem da chácara"]
    camera["Câmera<br/>no teto, reto para baixo"]
    no["Nó de visão<br/>YOLO, fila e buffer"]
    tv["TV oficial<br/>pareada por código"]
  end
  cel["Celulares<br/>em qualquer lugar"]
  motor <--> api
  dados <--> api
  web <--> api
  camera --> no
  no -- "a 5 caiu" --> api
  api -- "placar ao vivo" --> tv
  cel <-- "jogadas e placar" --> api
```

- **O motor é a única fonte da verdade.** Se a visão errar, alguém corrige pelo celular e o motor recalcula.
- **O nó de visão é só mais um cliente da API.** Hoje pode ser o notebook, amanhã um Raspberry Pi 5, sem mudar o resto. O ESP32 fica de fora porque não roda o modelo.
- **A visão roda local, sem VM com GPU.** Isso evita custo mensal alto e envio de vídeo pela internet da chácara. O modelo só lê a mesa quando ela para, então 2 quadros por segundo não são um limite.
- **Cada formato de campeonato é um módulo.** Ele recebe jogadores e resultados e devolve os próximos confrontos.
