# Braco Robotico de Coleta de Amostras

Projeto desenvolvido para a atividade **Project-Based Maker Lab (PBML)**, com foco em manipulacao de carga em ambientes de microgravidade, simulando operacoes de docking e retrieval na industria espacial.

## Integrantes

| Integrante | RM |
| --- | --- |
| Bryan Willian Messias Barbosa | 551305 |
| Felipe Terra | 99405 |
| Gabriel Doms | 98630 |
| Lucas Vassao | 98607 |
| Pedro Bicas | 99534 |

## Objetivo

Desenvolver um braco robotico de coleta de amostras, controlado por comandos via teclado atraves do Monitor Serial do Arduino. O sistema permite movimentar articulacoes simuladas e operar uma garra mecanica para captura de objetos.

O projeto integra:

- Arduino Uno
- 2 servomotores 9g
- LED indicador de status
- Modelagem 3D do braco robotico
- Simulacao eletronica no Tinkercad
- Desenhos tecnicos no AutoCAD

## Estrutura do Projeto

```text
GlobalSolutionMakerLab-main/
+-- Arduino/
|   +-- Braco_Robotico.ino
|   +-- simulacao_tinkercad.pdf
+-- AutoCAD/
|   +-- Braco1.dwg
|   +-- Braco2.dwg
|   +-- Braco3.dwg
|   +-- Braco4.dwg
|   +-- Braco5.dwg
|   +-- Prancha Tecnica.pdf
+-- Modelo 3D/
|   +-- Imagens do Modelo.pdf
|   +-- LinkModelo3D.txt
+-- STL/
|   +-- LinkSTL
|   +-- README.md
+-- README.md
```

> Observacao: no repositorio original algumas pastas e arquivos usam acentos nos nomes, como a pasta do Arduino e alguns arquivos DWG/PDF.

## Acesso ao Simulador

O circuito esta disponivel publicamente no Tinkercad:

[Abrir simulacao no Tinkercad](https://www.tinkercad.com/things/0RLTugPc6tA/editel?returnTo=%2Fdashboard%2Fdesigns%2Fall&sharecode=4GPgsbquE3DytRTGYA2ILFQIVmDEd295tTgyMwm7H1k)

## Como Operar

O braco robotico e controlado pelo Monitor Serial do Arduino IDE.

1. Execute o circuito no simulador.
2. Abra o Monitor Serial.
3. Digite um dos comandos disponiveis.
4. Pressione Enter para executar a acao.

## Comandos

| Comando | Funcao |
| --- | --- |
| `U` ou `u` | Move o braco para cima |
| `D` ou `d` | Move o braco para baixo |
| `O` ou `o` | Abre a garra |
| `C` ou `c` | Fecha a garra |

## Tecnologias Utilizadas

### Hardware

- Arduino Uno
- 2 servomotores 9g
- LED indicador de status
- Fonte de alimentacao configurada em 5V

### Software

- Arduino IDE para programacao do microcontrolador
- Tinkercad para simulacao eletronica
- Blender para modelagem 3D do braco robotico
- AutoCAD para desenho tecnico e vistas ortograficas

## Especificacoes Tecnicas

### Alimentacao

- Tensao utilizada: 5V

### Pinagem do Arduino

| Componente | Pino |
| --- | --- |
| Servo motor do braco | D9 |
| Servo motor da garra | D10 |
| LED de status | D13 |

## Funcionamento do Codigo

O arquivo principal do Arduino esta em [`Arduino/Braco_Robotico.ino`](Ardu%C3%ADno/Braco_Robotico.ino).

O codigo inicializa dois servomotores e um LED de status. Quando um comando valido e recebido pelo Monitor Serial, o Arduino movimenta o servo correspondente e acende o LED por 1 segundo para indicar que a acao foi executada.

Angulos utilizados:

| Acao | Angulo |
| --- | --- |
| Braco para cima | 45 graus |
| Braco para baixo | 130 graus |
| Garra aberta | 20 graus |
| Garra fechada | 90 graus |

## Modelagem 3D

O modelo 3D foi desenvolvido considerando:

- Estrutura funcional do braco robotico
- Proporcoes mecanicas realistas
- Compatibilidade com servomotores de 9g
- Geometria adequada para movimentacao das articulacoes
- Exportacao em formato STL

Links relacionados:

- [Modelo 3D no Google Drive](https://drive.google.com/drive/folders/1ByHwCBGPHG-55aeem2W0U136DeODDb1S)
- [Arquivos STL no Google Drive](https://drive.google.com/drive/folders/1SQ3thoFCtsyDKeBUpRs_LVaXvpHJKfhs)

## Entregaveis

- Codigo Arduino: [`Arduino/Braco_Robotico.ino`](Ardu%C3%ADno/Braco_Robotico.ino)
- Simulacao Tinkercad: [`Arduino/simulacao_tinkercad.pdf`](Ardu%C3%ADno/simula%C3%A7%C3%A3o_tinkercad.pdf)
- Desenhos AutoCAD: [`AutoCAD/`](AutoCAD/)
- Prancha tecnica: [`AutoCAD/Prancha Tecnica.pdf`](AutoCAD/Prancha%20T%C3%A9cnica.pdf)
- Imagens do modelo: [`Modelo 3D/Imagens do Modelo.pdf`](Modelo%203D/Imagens%20do%20Modelo.pdf)
- Arquivos STL: [`STL/`](STL/)

## Resultado Final

O projeto apresenta uma solucao funcional de manipulacao robotica simulada para ambientes de microgravidade, integrando eletronica, programacao e modelagem 3D conforme os requisitos da atividade PBML.

Projeto desenvolvido para o **Global Solution / MakerLab - FIAP**.
