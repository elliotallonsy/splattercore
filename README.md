# Splattercore

FPS no navegador, feito em JavaScript com [Three.js](https://threejs.org/). Robôs invadiram o galpão: sobreviva ao maior número de ondas que conseguir. Cada robô eliminado explode em tinta rosa.

**Jogar:** abra `index.html` em um servidor local ou acesse a versão publicada no GitHub Pages.

## Controles

| Tecla | Ação |
|---|---|
| W A S D | andar |
| Espaço | pular (2x para pulo duplo) |
| Shift | dash |
| Mouse | mirar |
| Botão esquerdo / direito | submetralhadora esquerda / direita |
| Q | habilidade (espingarda, carrega com eliminações) |
| R | recarregar |
| Esc ou P | pausar |

## Rodar localmente

O jogo carrega os sons da pasta `sons/`, então precisa de um servidor (abrir o arquivo direto pode bloquear os sons):

```bash
npx serve .
# ou
python3 -m http.server
```

## Estrutura

- `index.html`: o jogo inteiro (HTML, CSS e JavaScript)
- `sons/`: efeitos sonoros em MP3
