# Simulador de Soldagem SENAI · v6

Simulador 3D interativo (Three.js) da oficina de soldagem do SENAI, em um único arquivo HTML.

**Abrir no navegador:** https://simulador-soldagem-senai-v6.vercel.app/

No Android, abra o link no Chrome e use **⋮ → Adicionar à tela inicial** para criar um atalho (funciona como aplicativo).

## Processos

- **MIG**: arame tubular E71T-1C, com escória (solde puxando e remova a escória).
- **MAG**: arame maciço ER70S-6, sem escória (gás ativo, solde empurrando).
- **TIG** e **Eletrodo revestido**.
- **Oxicorte** (novo na v6): regulagem de oxigênio e acetileno (acetileno nunca acima de 1 bar), tipo de chama pela mistura, bico pela espessura da chapa, ordem de acender e apagar, preaquecimento até o vermelho-cereja, alavanca do oxigênio de corte e avaliação própria dos defeitos de corte (ISO 9013) com dicas "Foque nisto".

Inclui ficha EPS, inspeção do cordão/corte, quizzes e suporte a controle por Arduino (mapa de teclas).

## Arquivos

- `index.html`: o simulador completo.
- `manifest.webmanifest` e ícones (`icon-*.png`, `icon.svg`): instalação como atalho na tela inicial.
