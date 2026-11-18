# robotica-so101

[![GÃªmeo do SO-101](guia/assets/banner.jpg)](https://inematds.github.io/robotica-so101/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

Ã‰ uma cÃ³pia virtual (um "gÃªmeo") do braÃ§o robÃ³tico SO-101, o kit barato de 5 juntas usado com o LeRobot, rodando no simulador de fÃ­sica MuJoCo. Serve para quem vai montar o braÃ§o e quer testar antes: o gÃªmeo pega um cubo, uma bola de tÃªnis e um potinho e pÃµe numa bandeja, grava os movimentos como dados de treino e mostra se um plano funciona. Precisa sÃ³ de um computador com Linux e Python; o braÃ§o de verdade entra nas fases seguintes.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/robotica-so101/guia/**

GÃªmeo de simulaÃ§Ã£o do braÃ§o **SO-101** (kit Hiwonder SO-ARM101, LeRobot) e o caminho atÃ© o braÃ§o real.
Ã‰ a continuaÃ§Ã£o do [robotica-real2sim](https://github.com/inematds/robotica-real2sim), que faz o mesmo
com um Franka Panda simulado: foto da mesa â†’ gÃªmeo MuJoCo â†’ episÃ³dios â†’ plano provado na fÃ­sica. Aqui
o gÃªmeo passa a ser o braÃ§o que vai estar na mesa de verdade.

**Estado (15/10/2026): Fase 0 feita.** O gÃªmeo do SO-101 pega e solta objetos leves na simulaÃ§Ã£o:
cubo de 3 cm, bola de tÃªnis e potinho de 4 cm, cada um 50/50 episÃ³dios na bandeja; os trÃªs juntos
num plano passam na prova. PrÃ³xima: Fase 1 (mesa real medida com fita mÃ©trica, sem ligar motor).

## Por que um projeto separado

O SO-101 Ã© outra classe de braÃ§o: ~40 cm de alcance e 200 g de carga, contra ~85 cm e 3 kg do Panda.
Mudam o modelo, a cinemÃ¡tica (5 juntas em vez de 7), a garra, a mesa e os objetos. Separado, um nÃ£o quebra
o outro.

## O braÃ§o

| Item | Valor |
|---|---|
| Kit | Hiwonder SO-ARM101: braÃ§o lÃ­der + seguidor, 12 servos |
| Servos | Hiwonder HX-30HM e HX-10HM, de barramento, 12 V (lÃ­der em 5 V) |
| Carga | 200 g |
| Alcance | 400 mm (fabricante); ~468 mm no modelo MuJoCo |
| Garra | abre atÃ© ~13 cm no modelo |
| CÃ¢meras | pulso + externa |

## Roteiro

Plano completo em [docs/PLANO.md](docs/PLANO.md):

0. GÃªmeo do SO-101 no simulador (sem o braÃ§o)
1. Mesa real medida com fita mÃ©trica (sem ligar motor)
2. Montar, ligar e calibrar
3. Comparar gÃªmeo e braÃ§o
4. CÃ¢mera dÃ¡ a posiÃ§Ã£o (marcadores ArUco)
5. Primeira prova fÃ­sica
6. Treino com LeRobot (dados reais + simulados)
7. Publicar

## Instalar e rodar

```bash
./instalar.sh                                                   # venv com MuJoCo + modelo do SO-101
python3 testes/rodar.py                                         # testes (~3 min) -> TUDO OK
./r2s.py episodios exemplos/mesa-so101/cena.json /tmp/ep -n 50  # dados de treino -> 50/50
./r2s.py filmar exemplos/mesa-so101/cena.json /tmp/so101.mp4 --cameras geral,cima,pulso
.venv/bin/python ferramentas/matriz_prova.py                    # prova cruzada: medida, Â±15%, pior caso
```

## ExercÃ­cios do estande: descobrir, arrumar, obedecer

TrÃªs atividades para o estande, guiadas por uma cÃ¢mera de cima (detalhes em
[`exercicios/README.md`](exercicios/README.md)); medidas no gÃªmeo em 19/10/2026:

| ExercÃ­cio | O que faz | Medido |
|---|---|---|
| `./r2s.py descobrir` | acha a peÃ§a intrusa (cor ou forma diferente), anuncia, guarda e comemora | 20/20 |
| `./r2s.py arrumar` | ordem de limpeza: tudo que estÃ¡ fora da caixa vai para a caixa, conferindo pela cÃ¢mera | 20/20 mesas limpas |
| `./r2s.py obedecer` | "pega o cubo vermelho", "cadÃª a bola azul?", "arruma a mesa", "dÃ¡ tchau" | 11/11 frases |

VisÃ£o: erro mÃ©dio de 1,1 mm contra a fÃ­sica, cor e forma 70/70. Tudo local (sem API); voz opcional
com Whisper local (`./instalar.sh --voz`) e Piper.

A **lista do que precisamos ter no estande** (braÃ§o, fontes, mesa, caixa, peÃ§as, cÃ¢mera, luz, microfone)
e as **opÃ§Ãµes de configuraÃ§Ã£o** (linha de comando, variÃ¡veis e valores no cÃ³digo) estÃ£o em
[`exercicios/README.md`](exercicios/README.md#lista-do-que-precisamos-ter-no-estande).

## O que o gÃªmeo do SO-101 sabe (Fase 0)

- Garra reto para baixo de 15 a 30 cm da base, atÃ© ~8 cm de altura; mais alto ou mais longe, inclina.
- Pega encostando o objeto no dedo fixo (a garra do SO-101 tem um dedo parado e um que gira).
- Leva o objeto contornando os outros da mesa e passa sÃ³ ~1,5 cm acima da borda da bandeja.
- Objetos que vÃ£o para a mesma bandeja ganham vagas pelo tamanho de cada um.
- Ainda nÃ£o: deitar lata alta em bandeja rasa (existe no Panda).

LicenÃ§a: MIT (cÃ³digo). O modelo do SO-101 vem do MuJoCo Menagerie (Apache-2.0).

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe