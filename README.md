# SolarSys — Explorador do Sistema Solar

Simulação 3D do sistema solar em tempo real, com física orbital, catálogo de
**100 corpos** (planetas, luas, sondas) e um modo infravermelho que mapeia
temperatura em falsa cor.

**[▶ ver rodando](https://skotalexsander.github.io/solarsys/)**

Um arquivo HTML. Sem build, sem `npm install`, sem framework. Baixe e abra.

![O sistema solar em escala orbital logarítmica: os oito planetas, suas órbitas e o painel de missão](docs/imagens/01-sistema-solar.png)

---

## O problema central não é o render — é a escala

As distâncias reais do sistema solar tornam qualquer visualização honesta
inutilizável. Netuno está a **30 UA** do Sol; Mercúrio, a **0,39**. Numa escala
linear em que Mercúrio seja visível, Netuno fica a 77 vezes essa distância — o
usuário passa a maior parte do tempo atravessando vazio.

A solução é uma escala orbital logarítmica:

```js
function logOrbit(au) { return Math.log(1 + au * 4) * 180; }
```

O `1 +` evita o `log(0)` do Sol. O `* 4` antes do log controla o quanto as
órbitas internas se abrem — sem ele, Mercúrio, Vênus e Terra colapsam umas nas
outras. O `* 180` é só a conversão para unidades de cena.

O que isso preserva: **a ordem e a proporção relativa**. O que isso descarta: a
distância absoluta. É uma troca consciente — a visualização passa a ser sobre a
estrutura do sistema, não sobre o seu tamanho.

## Modo infravermelho: a mesma cena, outra leitura

Alterna o render para falsa cor por temperatura, de **50 K a 5800 K** — do gelo
de Tritão à fotosfera do Sol. A escala também é logarítmica, pelo mesmo motivo:
linearmente, tudo que não é o Sol vira a mesma cor.

```js
const t = Math.log(tempK / 50) / Math.log(5800 / 50);
```

Ele existe para mostrar que **uma cena carrega mais de uma camada de
informação**, e que escolher qual exibir já é uma leitura, não uma opção de
menu.

A composição atmosférica de cada corpo usa o mesmo raciocínio: as barras são
escaladas em `log10`, senão os gases-traço — que são frequentemente a parte
interessante — desapareceriam ao lado do componente dominante.

![Modo infravermelho: cada corpo em falsa cor pela temperatura, com a escala de 50 K a 5800 K e a leitura de cada planeta](docs/imagens/02-infravermelho.png)

A imagem acima é a mesma cena da primeira. Vênus, que a olho nu é o segundo
ponto mais discreto da tela, vira o corpo mais quente depois do Sol — 737 K,
mais quente que Mercúrio, que está mais perto. É a leitura que a cor revela e a
posição esconde.

## Modo vórtice: as órbitas não são círculos

O Sol não está parado. Ele se move a **~220 km/s** em direção à constelação de
Hércules, e a Via Láctea inteira gira a 230 km/s. Visto de fora do referencial
heliocêntrico, nenhum planeta descreve uma elipse fechada: cada um traça uma
**espiral helicoidal**, e o sistema inteiro é um saca-rolhas atravessando a
galáxia.

![Modo vórtice: os planetas traçando espirais helicoidais atrás do Sol em movimento](docs/imagens/04-vortice.png)

É o modo que menos "explica" alguma coisa e o que mais muda a intuição de quem
olha. As trilhas mostram os últimos dois anos orbitais.

## O que dá pra fazer

| Controle | O quê |
|---|---|
| **Órbita · Topo · 3D** | três pontos de vista da mesma cena |
| **IV** | falsa cor por temperatura, de 50 K a 5800 K |
| **Vórtice** | o movimento heliocêntrico real: espirais, não elipses |
| **Escala** | alterna entre a escala logarítmica e a real |
| **Tempo** | avança e retrocede a simulação |
| **VEL** | de parado a séculos por segundo |
| Clique num corpo | painel com dados, composição e leitura térmica |
| Tema | claro e escuro |

## Stack

`Three.js` (r128, via CDN) · `JavaScript` · `HTML/CSS`

Arquivo único de ~2.500 linhas. A escolha é deliberada: o projeto é para ser
lido de cima a baixo, e um `import` a mais não acrescentaria nada a quem quer
entender como a escala foi resolvida.

---

## O que falta, e está sabido

Registro aqui porque acho pior descobrir depois:

- **Sem navegação por teclado.** Hoje a simulação é inteiramente mouse e toque:
  não há `keydown` no código. Selecionar um corpo, abrir o painel e alternar o
  infravermelho deveriam ter atalho.
- **Sem atributos ARIA.** Os controles são `div` estilizada, não elemento
  semântico com papel declarado. Um leitor de tela não consegue operar isto.
- **O mobile funciona, mas por gambiarra de `matchMedia`**, não por um layout
  pensado. O painel de informação deveria ser um bottom-sheet de verdade.

Os três são o mesmo problema: a interface foi construída com o mouse na mão. É
o próximo trabalho, e é maior que parece — mexer nisso é refazer a camada de
controle, não pendurar atributo.

## Licença

[MIT](LICENSE). O código é livre; se a escala logarítmica ou o mapeamento de
falsa cor te servirem, leve.

---

<sub>Alex Martins · [pixelmartins.com](https://pixelmartins.com/portifolio/) ·
[alexsandermmj@gmail.com](mailto:alexsandermmj@gmail.com)</sub>
