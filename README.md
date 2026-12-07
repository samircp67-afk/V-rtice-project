# VÉRTICE — Build 0.1 (Fase 1)

Fundação 3D jogável/inspecionável em navegador usando Three.js via CDN.

## Executar
O projeto usa módulos ES e precisa ser servido por HTTP (abrir `index.html` diretamente como `file://` pode bloquear imports).

### PC
1. Extraia o ZIP.
2. Na pasta `VERTICE`, execute `python -m http.server 8000`.
3. Abra `http://localhost:8000` no navegador.

### Android
1. Hospede a pasta em um serviço estático HTTPS (por exemplo, GitHub Pages) ou rode um servidor HTTP no PC e acesse pelo IP local do PC, na mesma rede Wi-Fi: `http://IP-DO-PC:8000`.
2. Abra no Chrome e use tela cheia pelo menu do navegador.
3. Arraste o lado direito para olhar; use o joystick à esquerda para se deslocar.

## Controles atuais
- PC: WASD/Setas para mover, mouse para olhar, Shift para acelerar.
- Android: joystick virtual para mover e arraste a tela para olhar.
- A câmera atual é uma câmera de inspeção do cenário, não o jogador final. A implementação de jogador, colisões completas e animações pertence à Fase 2.

## Implementado nesta build
- Cena Three.js com WebGL, fog, tone mapping e iluminação direcional/hemisférica.
- Terreno procedural com relevo variável, vales, cristas e canal fluvial esculpido diretamente na geometria.
- Água fluvial representada por geometria 3D.
- Vegetação procedural em InstancedMesh: troncos, copas variadas e camada de vegetação rasteira.
- Pedras distribuídas pelo terreno e duas cabanas procedurais simples em clareiras.
- Controles de inspeção para teclado/mouse e toque.
- Ajuste responsivo e limite de pixel ratio para dispositivos móveis.
- Estrutura modular reservada para sistemas futuros.

## Ainda não implementado
- Modelos de árvores/folhas de qualidade de produção, alpha-clipping com texturas reais, vento animado e LOD por distância.
- Erosão hidráulica simulada iterativamente em heightmap. O relevo atual é procedural e o vale fluvial altera a geometria, mas não é uma simulação física de erosão.
- Jogador final, colisões físicas, stamina, mãos/armas e lanterna.
- Armas, munição, baús, inventário e loot.
- Zumbis, navegação, animações e IA.
- Áudio espacial, chuva, ciclo dia/noite e eventos ambientais.
- Testes de desempenho em hardware real e empacotamento APK.

## Observações técnicas
- A cena é um primeiro bloco de mundo procedural, não uma alegação de fidelidade visual equivalente a jogos AAA.
- A versão carrega Three.js de `https://cdn.jsdelivr.net`; é necessária conexão com a internet na primeira abertura.
- Os arquivos de assets estão preparados, mas ainda vazios. Não há assets externos de licença duvidosa.
