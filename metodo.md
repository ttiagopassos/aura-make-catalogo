# Método de atualização do catálogo de produtos — Aura Make

Este documento descreve o procedimento repetível para manter `/workspace/aura-make-ops/produtos/catalogo.json`. O catálogo é pesquisado **fora do app** e lido como arquivo pronto. Não use Gemini + Google Search ao vivo no app: isso gasta tokens e consultas a cada usuária, atrasa o carregamento e pode devolver link quebrado ou preço inventado.

**Cadência recomendada: semanal**, não diária. Preço e sortimento de maquiagem mudam pouco; o preço no app deve ser tratado como *referência*, não como cotação em tempo real.

Data da coleta inicial: 27 de novembro de 2026 (America/Sao_Paulo).

## 1. Fontes, nesta ordem

1. **Época Cosméticos (preferida para descoberta e verificação em lote)**  
   - API pública VTEX (barata, estável, sem login):  
     `https://www.epocacosmeticos.com.br/api/catalog_system/pub/products/search?ft={query}&_from=0&_to=11`  
   - Usar `curl --compressed` e cabeçalho `Accept: application/json`. HTTP 200 ou 206 são válidos.  
   - Montar a URL pública do PDP como `https://www.epocacosmeticos.com.br/{linkText}/p`.  
   - Preferir ofertas com `sellerName` = "Época Cosméticos", `IsAvailable=true`, `AvailableQuantity>0` e `Price>0`. Marketplace da própria Época (Teruya, Amobeleza, etc.) só entra se o PDP público confirmar o produto e o preço.

2. **Sephora Brasil**  
   - Usar para marcas premium pouco ou nada presentes na Época (em especial Fenty Beauty e NARS).  
   - Não há API VTEX. Reaproveitar as URLs já no `catalogo.json` e, se precisar de item novo, localizar o PDP e baixá-lo.  
   - Preço visível: `data-auto-id="span-sales-price"` ou `itemprop="price"`. Ignorar valores de frete (ex.: R$ 5,00) e pontos (R$ 1,00).

3. **Fontes de reserva (só se 1 e 2 falharem)**  
   Lojas oficiais das marcas, Amazon.com.br ou Beleza na Web, **desde que a página do produto seja baixada nesta rodada e devolva HTTP 200 com o produto visível**.

## 2. Regras (nunca inventar)

- Todo item precisa vir de uma **página de produto baixada nesta execução**. API, resultado de busca ou memória antiga não bastam para preencher `preco_referencia` ou manter a `url`.
- Proibido inventar nome, marca, preço ou URL. Se o preço não aparecer com clareza no PDP, gravar `preco_referencia` como `null` e anotar no relatório.
- A URL precisa devolver **HTTP 200** (aceitar 206 em API) e a página tem de mostrar o produto (título/`og:title`, preço ou bloco de produto). Descartar 404, 403, 410, 503 e páginas de “não encontrado”.
- Produto descontinuado, esgotado em todas as variações ou com “Produto Indisponível” sem SKU em estoque: **substituir**, não manter com preço velho. Se só algumas cores/tonalidades estão em falta, o item pode permanecer; usar o preço de uma oferta disponível.
- Categorias (uma lista cada): primer, base, corretivo, pó, blush, contorno/bronzer, iluminador, sombra (paleta), delineador, máscara de cílios, lápis de boca, batom, esponja de maquiagem, kit de pincéis.
- Em cada categoria: **3 a 5 produtos**, com **pelo menos um** de cada faixa:
  - `famosa`: premium/conhecidas (MAC, Fenty, NARS, Dior, Too Faced, Real Techniques para acessórios).
  - `intermediaria`: Boca Rosa, Bruna Tavares, Mari Maria, Maybelline, L’Oréal, Eudora, O Boticário/Make B, Océane (acessórios).
  - `acessivel`: Vult, Ruby Rose, Dailus, Max Love, Payot, Avon, Belliz, Ruby Kisses (acessórios).
- Preferir produto unitário da etapa (não kit misto, não pincel no lugar de corretivo, não paleta de unhas). Exceção: a categoria `kit de pincéis` e kits de esponja cuja função seja claramente aplicar make.
- Moeda: BRL. `preco_referencia` é o preço **atual exibido** no PDP (preço promocional, se for o que a página mostra). Não estimar média nem “a partir de” inventado; se a página mostrar só “a partir de X”, usar X e deixar isso explícito no relatório da semana.
- `por_que`: uma frase curta em pt-BR, baseada no texto da página (ex.: pele oleosa, alta cobertura, longa duração). Não inventar benefício.
- `verificado_em` e `atualizado_em`: data ISO da rodada (fuso America/Sao_Paulo).

## 3. Procedimento semanal (barato)

Objetivo da semana típica: **atualizar preço e links mortos**, e só então trocar item descontinuado. Não refazer a pesquisa inteira do zero se o catálogo anterior ainda está de pé.

1. Ler `catalogo.json` atual.
2. Baixar cada `url` (mesmo User-Agent de navegador, `curl -L --compressed`, timeout ~25s). Respeitar um pequeno intervalo entre chamadas para não sobrecarregar a loja.
3. Para cada PDP:
   - Se HTTP ≠ 200 ou a página não mostra o produto: marcar o item para substituição.
   - Se HTTP 200: extrair o preço visível.
     - Época: `meta property="product:price:amount"` e, no JSON da página, o primeiro `Price` com `IsAvailable=true` e `AvailableQuantity>0`.
     - Sephora: `span-sales-price` / `itemprop="price"`.
   - Atualizar `preco_referencia` e `verificado_em`.
4. Só para os itens que falharam: buscar substituto **na mesma etapa e na mesma faixa**, começando pela API da Época (`ft="{tipo} {marca}"`). Confirmar o PDP antes de gravar.
5. Se a Época não tiver substituto na faixa `famosa` (comum com Fenty e NARS), ir à Sephora com a URL antiga ou uma busca pontual, e verificar o PDP.
6. Regravar `catalogo.json` com `atualizado_em` da data da rodada. Manter o schema:

```json
{
  "atualizado_em": "YYYY-MM-DD",
  "moeda": "BRL",
  "categorias": [
    {
      "etapa": "...",
      "produtos": [
        {
          "nome": "...",
          "marca": "...",
          "faixa": "famosa|intermediaria|acessivel",
          "preco_referencia": 0.00,
          "loja": "...",
          "url": "https://...",
          "por_que": "...",
          "verificado_em": "YYYY-MM-DD"
        }
      ]
    }
  ]
}
```

7. Checagem final: 14 categorias; 3–5 itens em cada uma; as três faixas presentes; nenhuma URL repetida de forma inconsistente (o mesmo produto não deve aparecer duas vezes na mesma etapa).

## 4. O que não fazer (custo e qualidade)

- Não consultar Gemini + Google Search dentro do app, nem a cada abertura de passo da rotina.
- Não rodar a pesquisa completa todos os dias: o ganho é pequeno e o custo (tempo, bloqueios, tokens) sobe sem necessidade.
- Não usar Beleza na Web como fonte primária enquanto o site bloquear o fetch (na coleta inicial, curl e WebFetch voltaram **403**).
- Não depender de Amazon.com.br como fonte primária (na coleta inicial a busca devolveu **503**).
- Lojas oficiais que bloquearam o fetch nesta coleta e devem ser tentadas só com navegador, se preciso: Vult, MAC, Eudora, O Boticário.
- A API da Época ajuda a **descobrir** candidatos; o preço e a URL só entram no JSON depois do PDP.

## 5. Diagnóstico rápido de bloqueio

| Sintoma | O que fazer |
|---|---|
| HTTP 403/Access Denied | Tentar de novo mais tarde ou outra loja da lista; não inventar o item. Registrar no relatório. |
| HTTP 503 (Amazon) | Pular a Amazon naquela rodada. |
| “Produto Indisponível” na Época, mas há SKU com `IsAvailable=true` | Manter o produto; usar o preço do SKU disponível (variação esgotada não invalida o item). |
| Todas as variações esgotadas ou 404 | Substituir na mesma faixa. |
| Sephora devolve 403 em um PDP pontual | Manter o item só se outra loja verificada o tiver; senão, substituir. |

## 6. Custo da rotina semanal

Na prática, uma semana normal são ~50–55 GETs de PDP (um por item do catálogo) mais uns poucos GETs da API VTEX só para os que quebraram. Isso é barato, não gasta cota do Gemini no app e atualiza preço/link com evidência da página.

## Publicação (último passo de toda atualização)
Repositório público: https://github.com/ttiagopassos/aura-make-catalogo (branch main). O app lê:
https://raw.githubusercontent.com/ttiagopassos/aura-make-catalogo/main/catalogo.json

Publicar via API de conteúdo do GitHub com o token fine-grained em process.env.GH_CATALOGO_TOKEN (acesso só a esse repo, Contents read/write, expira em 25/02/2027):
1. GET https://api.github.com/repos/ttiagopassos/aura-make-catalogo/contents/<arquivo> para pegar o "sha" atual (404 = arquivo novo).
2. PUT no mesmo endpoint com JSON {"message":"Atualiza catálogo AAAA-MM-DD","content":<base64 do arquivo>,"branch":"main","sha":<sha>} e header "Authorization: Bearer $GH_CATALOGO_TOKEN".
3. Conferir com curl que a URL raw responde 200 e o JSON é válido (o cache do raw pode levar até ~5 min).
Nunca imprimir o token. Se der 401/403, avisar o usuário (token expirado ou sem permissão).
