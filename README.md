# Buraco negro em ASCII

Um buraco negro em 3D feito só com um nome, repetido milhares de vezes. Tudo roda ao vivo no navegador, em um único arquivo HTML, sem biblioteca e sem vídeo.

![Buraco negro formado pelo nome Lucas](imagens/buraco-negro.jpg)

## O que acontece

1. A tela diz "Lucas, não toca na tela."
2. No toque, a frase é engolida e o buraco negro se forma.
3. A câmera mergulha, fica tudo escuro e tudo explode em raios feitos do nome.
4. As letras gigantes batem na tela uma por uma.
5. Depois dá para brincar: arrastar gira, segurar esmaga, soltar explode de novo.

| Explosão | Letras |
|---|---|
| ![Explosão feita de nomes](imagens/explosao.jpg) | ![Letras gigantes](imagens/letras.jpg) |

## Como usar

Baixe o `index.html` e abra no Chrome ou no Edge. Não precisa instalar nada.

## Como trocar o nome

No `index.html`, use "localizar e substituir", diferenciando maiúsculas de minúsculas:

- `Lucas` pelo nome novo, por exemplo `Maria`
- `LUCAS` pelo nome novo em maiúsculas, por exemplo `MARIA`

Foi testado com nomes de 5 letras. As fontes embutidas só têm letras maiúsculas sem acento no nome gigante.

## Como funciona

- **Luz torta:** a página calcula uma vez o caminho da luz perto de um buraco negro sem rotação (`u'' = -u + 1,5 u²`) e guarda em uma tabela. A placa de vídeo usa essa tabela para entortar cada letra.
- **Letras:** cada letra é desenhada pela placa de vídeo com WebGL2, em uma tira dobrável que acompanha a curva.
- **Som:** é todo gerado na hora com Web Audio, sem arquivo de áudio.
- **Aparelho fraco:** se ficar lento, a página diminui a nitidez e depois a quantidade de nomes.

## Fontes

JetBrains Mono e Anton, embutidas no arquivo, as duas com licença SIL Open Font License 1.1.
