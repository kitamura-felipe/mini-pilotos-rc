# Mini Pilotos RC

Jogo de corrida visto de cima com carrinhos de controle remoto. Cada versão é um único arquivo HTML.

- `index.html` — versão clássica multijogador (v4): direção inclinando o celular, até 4 jogadores por link de sala, sem login.
- `turbo.html` — versão Turbo: tudo da clássica, mais itens no estilo kart (caixas surpresa, pilha turbo, bolinha de gude, óleo, bolha, ímã, interferência).
- `v4-multiplayer.html` — cópia de segurança da versão clássica que funcionou bem em grupo.

A sala usa brokers MQTT públicos (EMQX e HiveMQ) por WebSocket seguro; não há servidor próprio.
