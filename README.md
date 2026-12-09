# Simulador de Soldagem SENAI · v7

Simulador 3D interativo (Three.js) da oficina de soldagem do SENAI, em um único arquivo HTML.

**Abrir no navegador:** https://simulador-soldagem-senai-v6.vercel.app/

No Android, abra o link no Chrome e use **⋮ → Adicionar à tela inicial** para criar um atalho (funciona como aplicativo).

## Processos

- **MIG**: arame tubular E71T-1C, com escória (solde puxando e remova a escória).
- **MAG**: arame maciço ER70S-6, sem escória (gás ativo, solde empurrando).
- **TIG** e **Eletrodo revestido**.
- **Oxicorte**: regulagem de oxigênio e acetileno (acetileno nunca acima de 1 bar), tipo de chama pela mistura, bico pela espessura da chapa, ordem de acender e apagar, preaquecimento até o vermelho-cereja, alavanca do oxigênio de corte e avaliação própria dos defeitos de corte (ISO 9013) com dicas "Foque nisto".

## Novo na v7

- **Chapa chanfrada em V** (60°, 10 mm; 6 mm no TIG, com fresta e nariz) nas posições 1G, 2G, 3G e 4G, além do topo reto.
- **Soldagem completa**: raiz → enchimento(s) → acabamento, um passe sobre o outro, com EPS própria de cada passe, remoção de escória entre passes (MIG e eletrodo), defeitos entre passes (falta de penetração na raiz, falta de fusão lateral, inclusão de escória, bordas sem cobertura) e nota da junta com macrografia em camadas. Ou **passe único** (só a raiz). Filetes continuam em passe único.
- Texturas do bisel e da bancada e oficina mais completa (cortinas de solda, painel de ferramentas, luminária, faixas no piso), simplificadas no modo leve.

Inclui ficha EPS, inspeção do cordão/corte, quizzes e suporte a controle por Arduino (mapa de teclas).

## Arquivos

- `index.html`: o simulador completo.
- `manifest.webmanifest` e `icon.svg`: instalação como atalho na tela inicial do Android (Chrome → ⋮ → Adicionar à tela inicial).
