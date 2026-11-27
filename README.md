# Catálogo de produtos — Aura Make

Arquivo público de produtos reais, com preço de referência, para o app Aura Make ler remotamente. O catálogo é pesquisado **fora do app** e atualizado de forma centralizada; o app só baixa este JSON, sem consultar busca ao vivo nem gastar tokens por usuária.

## Arquivos

- [`catalogo.json`](./catalogo.json) — fonte que o app deve ler
- [`metodo.md`](./metodo.md) — como o catálogo é pesquisado e atualizado

URL bruta (após o repositório existir):

```
https://raw.githubusercontent.com/ttiagopassos/aura-make-catalogo/main/catalogo.json
```

## Preços são referência

Os valores em `preco_referencia` são o preço visível no site da loja no dia da verificação, em reais (BRL). Não são cotação em tempo real. Em datas promocionais (por exemplo Black Friday) o número pode ficar abaixo do preço habitual. Confira o link da loja antes de comprar.

## Atualização

Cadência recomendada: **semanal**. Produto de maquiagem muda pouco; não é necessário pesquisar todos os dias. A rotina revisa links, atualiza preços e substitui item descontinuado ou com URL quebrada. O campo `atualizado_em` (raiz) e `verificado_em` (em cada produto) usam a data da rodada no fuso America/Sao_Paulo.

Há 14 etapas, com 3 a 5 produtos em cada uma, cobrindo as faixas `famosa`, `intermediaria` e `acessivel`. Lojas preferidas: Época Cosméticos e Sephora Brasil.

## Schema

```json
{
  "atualizado_em": "YYYY-MM-DD",
  "moeda": "BRL",
  "categorias": [
    {
      "etapa": "base",
      "produtos": [
        {
          "nome": "Nome do produto",
          "marca": "Marca",
          "faixa": "famosa|intermediaria|acessivel",
          "preco_referencia": 0.00,
          "loja": "Época Cosméticos",
          "url": "https://...",
          "por_que": "Frase curta em pt-BR, baseada na página do produto.",
          "verificado_em": "YYYY-MM-DD"
        }
      ]
    }
  ]
}
```

Etapas atuais: primer, base, corretivo, pó, blush, contorno/bronzer, iluminador, sombra (paleta), delineador, máscara de cílios, lápis de boca, batom, esponja de maquiagem, kit de pincéis.

`preco_referencia` pode ser `null` quando o preço não estiver claro na página no dia da verificação.
