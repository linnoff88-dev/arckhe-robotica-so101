ï»¿# robotica-so101

[![GêÂªmeo do SO-101](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

êâ° uma cêÂ³pia virtual (um "gêÂªmeo") do braêÂ§o robêÂ³tico SO-101, o kit barato de 5 juntas usado com o LeRobot, rodando no simulador de fêÂ­sica MuJoCo. Serve para quem vai montar o braêÂ§o e quer testar antes: o gêÂªmeo pega um cubo, uma bola de têÂªnis e um potinho e pêÂµe numa bandeja, grava os movimentos como dados de treino e mostra se um plano funciona. Precisa sêÂ³ de um computador com Linux e Python; o braêÂ§o de verdade entra nas fases seguintes.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

GêÂªmeo de simulaêÂ§êÂ£o do braêÂ§o **SO-101** (kit Hiwonder SO-ARM101, LeRobot) e o caminho atêÂ© o braêÂ§o real.
êâ° a continuaêÂ§êÂ£o do [robotica-real2sim](https://github.com/linnoff88-dev/robotica-real2sim), que faz o mesmo
com um Franka Panda simulado: foto da mesa ê¢â â gêÂªmeo MuJoCo ê¢â â episêÂ³dios ê¢â â plano provado na fêÂ­sica. Aqui
o gêÂªmeo passa a ser o braêÂ§o que vai estar na mesa de verdade.

**Estado (15/10/2026): Fase 0 feita.** O gêÂªmeo do SO-101 pega e solta objetos leves na simulaêÂ§êÂ£o:
cubo de 3 cm, bola de têÂªnis e potinho de 4 cm, cada um 50/50 episêÂ³dios na bandeja; os trêÂªs juntos
num plano passam na prova. PrêÂ³xima: Fase 1 (mesa real medida com fita mêÂ©trica, sem ligar motor).

## Por que um projeto separado

O SO-101 êÂ© outra classe de braêÂ§o: ~40 cm de alcance e 200 g de carga, contra ~85 cm e 3 kg do Panda.
Mudam o modelo, a cinemêÂ¡tica (5 juntas em vez de 7), a garra, a mesa e os objetos. Separado, um nêÂ£o quebra
o outro.

## O braêÂ§o

| Item | Valor |
|---|---|
| Kit | Hiwonder SO-ARM101: braêÂ§o lêÂ­der + seguidor, 12 servos |
| Servos | Hiwonder HX-30HM e HX-10HM, de barramento, 12 V (lêÂ­der em 5 V) |
| Carga | 200 g |
| Alcance | 400 mm (fabricante); ~468 mm no modelo MuJoCo |
| Garra | abre atêÂ© ~13 cm no modelo |
| CêÂ¢meras | pulso + externa |

## Roteiro

Plano completo em [docs/PLANO.md](docs/PLANO.md):

0. GêÂªmeo do SO-101 no simulador (sem o braêÂ§o)
1. Mesa real medida com fita mêÂ©trica (sem ligar motor)
2. Montar, ligar e calibrar
3. Comparar gêÂªmeo e braêÂ§o
4. CêÂ¢mera dêÂ¡ a posiêÂ§êÂ£o (marcadores ArUco)
5. Primeira prova fêÂ­sica
6. Treino com LeRobot (dados reais + simulados)
7. Publicar

## Instalar e rodar

```bash
./instalar.sh                                                   # venv com MuJoCo + modelo do SO-101
python3 testes/rodar.py                                         # testes (~3 min) -> TUDO OK
./r2s.py episodios exemplos/mesa-so101/cena.json /tmp/ep -n 50  # dados de treino -> 50/50
./r2s.py filmar exemplos/mesa-so101/cena.json /tmp/so101.mp4 --cameras geral,cima,pulso
.venv/bin/python ferramentas/matriz_prova.py                    # prova cruzada: medida, êÂ±15%, pior caso
```

## ExercêÂ­cios do estande: descobrir, arrumar, obedecer

TrêÂªs atividades para o estande, guiadas por uma cêÂ¢mera de cima (detalhes em
[`exercicios/README.md`](exercicios/README.md)); medidas no gêÂªmeo em 19/10/2026:

| ExercêÂ­cio | O que faz | Medido |
|---|---|---|
| `./r2s.py descobrir` | acha a peêÂ§a intrusa (cor ou forma diferente), anuncia, guarda e comemora | 20/20 |
| `./r2s.py arrumar` | ordem de limpeza: tudo que estêÂ¡ fora da caixa vai para a caixa, conferindo pela cêÂ¢mera | 20/20 mesas limpas |
| `./r2s.py obedecer` | "pega o cubo vermelho", "cadêÂª a bola azul?", "arruma a mesa", "dêÂ¡ tchau" | 11/11 frases |

VisêÂ£o: erro mêÂ©dio de 1,1 mm contra a fêÂ­sica, cor e forma 70/70. Tudo local (sem API); voz opcional
com Whisper local (`./instalar.sh --voz`) e Piper.

A **lista do que precisamos ter no estande** (braêÂ§o, fontes, mesa, caixa, peêÂ§as, cêÂ¢mera, luz, microfone)
e as **opêÂ§êÂµes de configuraêÂ§êÂ£o** (linha de comando, variêÂ¡veis e valores no cêÂ³digo) estêÂ£o em
[`exercicios/README.md`](exercicios/README.md#lista-do-que-precisamos-ter-no-estande).

## O que o gêÂªmeo do SO-101 sabe (Fase 0)

- Garra reto para baixo de 15 a 30 cm da base, atêÂ© ~8 cm de altura; mais alto ou mais longe, inclina.
- Pega encostando o objeto no dedo fixo (a garra do SO-101 tem um dedo parado e um que gira).
- Leva o objeto contornando os outros da mesa e passa sêÂ³ ~1,5 cm acima da borda da bandeja.
- Objetos que vêÂ£o para a mesma bandeja ganham vagas pelo tamanho de cada um.
- Ainda nêÂ£o: deitar lata alta em bandeja rasa (existe no Panda).

LicenêÂ§a: MIT (cêÂ³digo). O modelo do SO-101 vem do MuJoCo Menagerie (Apache-2.0).

---

Projeto  - ARCKHÉe