# Versão do InovaFarma nas lojas

O `atualizador.exe` de cada loja lê o arquivo [`versao.json`](versao.json) a cada 5 minutos
e instala **exatamente essa versão**. Assim todas as lojas ficam na mesma versão.

## Como liberar uma versão nova

1. Abra o [`versao.json`](versao.json) aqui no GitHub e clique no lápis (Edit).
2. Troque o número, por exemplo `"versao": "1.82.40"`.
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
