# Versão do InovaFarma nas lojas

O `atualizador.exe` de cada loja lê o arquivo [`versao.json`](versao.json) a cada 5 minutos
e instala **exatamente essa versão**. Assim todas as lojas ficam na mesma versão.

## Como liberar uma versão nova

1. Abra o [`versao.json`](versao.json) aqui no GitHub e clique no lápis (Edit).
2. Troque **só o número da primeira linha**, por exemplo `"versao": "1.82.40"`.
   Use o número de uma versão **estável** de
   <https://github.com/precisaosistemas/inovafarma/releases> (sem `-preview`).
3. Clique em **Commit changes**.

Em até uns 10 minutos cada loja baixa a versão em segundo plano:

- InovaFarma **fechado**: instala sozinho.
- InovaFarma **aberto**: mostra um aviso com **Atualizar agora** e **Adiar 1 hora**.

## Regras

- O atualizador **só sobe** de versão. Se você colocar uma versão menor que a de uma loja,
  aquela loja fica como está (voltar a versão no servidor pode dar problema com o banco de dados).
- Se o arquivo estiver errado ou o GitHub não responder, as lojas **não fazem nada**.
- **Não mexa no bloco `"atualizador"`.** Ele diz qual versão do próprio `atualizador.exe` as lojas
  devem rodar (veja abaixo).

## Bloco "atualizador" (atualização do próprio atualizador.exe)

Quando `atualizador.versao` for maior que a versão que está rodando na loja, o atualizador baixa
`atualizador.exe` da release `atualizador-v<versao>` deste repositório, confere o `sha256`,
troca o arquivo e reinicia sozinho. Se a versão nova não ficar de pé em 20 segundos, ele volta
para a anterior.

Para publicar um atualizador novo:

1. Aumente `VERSAO_ATUALIZADOR` no `atualizador.py` e gere o exe (`pyinstaller atualizador.spec`).
2. Crie a release `atualizador-v<versao>` com o arquivo `atualizador.exe`.
3. Coloque a versão e o SHA-256 do exe (`certutil -hashfile atualizador.exe SHA256`) no bloco
   `"atualizador"` do `versao.json`. Sem o `sha256` correto, as lojas recusam a atualização.

A primeira instalação do atualizador 3.0.0 em cada loja é manual: baixe o exe em
[Releases](https://github.com/clecio100/versao-inovafarma/releases/tag/atualizador-v3.0.0)
e coloque em `C:\InovaFarma\atualizador.exe`.
