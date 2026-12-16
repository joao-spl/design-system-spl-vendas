# Pattern institucional

O pattern institucional em vetor (SVG), imagem (PNG) e, nos quatro módulos, PDF para gráfica. Os SVG vêm com o módulo quadrado de 20 mm (o módulo inteiro mede 240 × 120 mm); os PNG do módulo têm 3.840 px de largura. Cores fixas em cada arquivo, por papel.

- `pattern-institucional-marinho`: módulo contínuo, a versão principal. Fundo #072455, tom principal #254781, tom médio #5675A8, azul #149CD8, azul claro #8ACDEC, contraste #D7DAD9, acento #EC6D5D.
- `pattern-institucional-branco`: fundo #FFFFFF, tom principal #072455, tom médio #254781, azul #149CD8, azul claro #8ACDEC, contraste #D7DAD9, acento #EC6D5D.
- `pattern-institucional-tom`: tom sobre tom. Fundo #072455, tons #153469 e #254781, sombra #01143A, claro #5675A8.
- `pattern-institucional-claro`: marca-d'água. Fundo #FFFFFF, peças em #E0E7F2, #EBEDED, #F5F7F7, #DCF0F9, #F1F5FA e #FCE5E1.
- `pattern-institucional-faixa-marinho`, `pattern-institucional-faixa-branco`: a última fileira do módulo, 12 peças inteiras (240 × 20 mm). Repete na horizontal.
- `pattern-institucional-dissolucao-marinho`, `pattern-institucional-dissolucao-branco`: 16:9 (480 × 270 mm, módulo quadrado de 45 mm), com o lado livre à esquerda e uma coluna de peças em tom na borda (#153469 no marinho, #E0E7F2 no branco).
- `pattern-institucional-recorte-marinho`, `pattern-institucional-recorte-branco`: 6 × 6 módulos (120 × 120 mm), com o círculo grande inteiro. PNG de 2.048 px.
- `pattern-institucional-pecas`: as seis peças e as quatro figuras em marinho #072455, para montar formatos especiais.

Cada SVG traz o fundo num retângulo (`fundo`), os quadrados de cor das peças vazadas (`modulos-…`) e as peças em camadas nomeadas pelo token da cor (`pecas-marinho-700`, `pecas-coral-500` e assim por diante); `pecas-vazadas` são os quartos na cor do fundo. Os módulos que se encaixam ficam em `Pattern-institucional-modulos/` (sem ilustrações), `Pattern-institucional-simbolo/` (com o símbolo) e `Pattern-institucional-ilustrado/` (com ilustrações). No Illustrator, arraste o módulo para o painel Amostras: o retângulo de fundo já define a repetição.
