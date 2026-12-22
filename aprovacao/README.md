# Aprovação com o cliente

Página única para todos os clientes. O conteúdo fica no Supabase `crm-agencia7`, tabela `public.aprovacoes`, uma linha por envio.
Link: `https://agencia-7.github.io/a7-dashboard/aprovacao/#TOKEN` (coluna `token`). Não coloque tokens neste repositório: ele é público.

## Novo cliente
1. Fotos em `img/<cliente>/` (ou qualquer URL https).
2. Uma linha nova na tabela, com `cliente` e `config`. O `token` é gerado sozinho.

`config`: `titulo`, `intro`, `logo`, `cores` {`topo`, `cor`, `fundo`, `marca`} e `secoes` [{`t`, `sub`, `perguntas`}].

Pergunta: `n` (número único), `t` (título), `sub`, `img`, `inteira` (não corta a foto) e um destes formatos:
- escolha única: `op` com textos ou {`v`, `nota`}
- várias escolhas: `op` + `varios: true`
- campo "Outro" junto das opções: `outro` com a dica do campo
- resposta escrita: `texto: true` (e `dica`)

Seção só de leitura (lista do que mudou): `itens` [{`t`, `sub`, `img`, `antes`, `agora`}] no lugar de `perguntas`.

Título e texto do campo livre no fim da página: `obs` {`t`, `sub`}.

Conferência final com um OK só: seções com `itens` e uma única pergunta com `op` de um texto e `varios: true`. Dá para enviar marcando o OK, escrevendo no campo livre ou os dois.

## Respostas
`respostas` guarda {número: resposta}. `status`: `aberto`, `respondido` ou `concluido` (trava novos envios).
