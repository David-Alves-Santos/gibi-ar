# Gibi dos Dados em realidade aumentada (protótipo)

O aluno aponta o celular para a folha impressa do **Gibi dos Dados #1**. Os
personagens saltam da página, um quadrinho por vez, com um balão que resume a
ideia daquele quadrinho. A legenda também aparece grande na barra de baixo.
Os botões ◀ ▶ trocam de quadrinho, e a troca também acontece sozinha a cada 6 s.

Funciona no navegador do celular, sem instalar app. Funciona também com a folha
impressa em preto e branco.

## O que tem na pasta

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página de AR. O roteiro está na lista `PASSOS` (quadrinho, pose, posição e fala) |
| `alvos/pagina_ep01.png` | A imagem da folha que o celular reconhece (gerada do PDF do aluno) |
| `alvos/pagina_ep01.mind` | O "alvo" compilado a partir dessa imagem |
| `img/*.png` | As poses com o fundo branco removido |
| `compilar_alvo.html` | Ferramenta para gerar o `.mind` de um episódio novo |
| `lib/` | MindAR 1.2.5 e Three.js 0.160, copiados para cá (a página não depende de outros sites) |

## Regra importante: precisa de HTTPS

O celular só libera a câmera se a página abrir com `https://`. Abrir o arquivo
direto, ou pelo servidor da rede local em `http://`, **não funciona**. A página
avisa quando isso acontece.

Caminho mais simples: **GitHub Pages**, que é grátis e já vem com HTTPS.

1. Crie um repositório público no GitHub (ex.: `gibi-ar`).
2. Envie o **conteúdo** desta pasta para ele (o `index.html` precisa ficar na raiz).
3. No repositório, abra Settings → Pages → Branch `main` → pasta `/ (root)` → Save.
4. Em um ou dois minutos o endereço fica pronto: `https://SEU-USUARIO.github.io/gibi-ar/`
5. Gere um QR code desse endereço e cole no canto da folha.

## Como testar

- Imprima a folha (`gibi_dos_dados_01_aluno.pdf`) ou abra o PDF numa tela grande.
- Abra o endereço no celular → Começar → permita a câmera.
- Enquadre a **folha inteira**, com boa luz. O reconhecimento leva de 1 a 3 segundos.

## Episódio novo

1. Gere a imagem da folha nova, do PDF do aluno, em ~110 dpi (PNG).
2. Abra `compilar_alvo.html` (também pelo endereço https) e escolha a imagem. O `.mind` é baixado.
3. Coloque o `.png` e o `.mind` em `alvos/`, ajuste `imageTargetSrc`, `QUADRINHOS` e `PASSOS` no `index.html`.

Se o layout da folha mudar, as caixas em `QUADRINHOS` (em pixels da imagem) precisam ser medidas de novo.

## Como foi testado

No Chrome, com uma câmera simulada: um vídeo da folha sobre uma mesa, com
perspectiva, movimento e impressão em tons de cinza. O alvo foi reconhecido
em 2 a 4 s e ficou firme em 10 de 10 checagens. O teste num celular de
verdade ainda falta.
