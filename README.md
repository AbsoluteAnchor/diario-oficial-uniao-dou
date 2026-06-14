[Diario Oficial Uniao Dou](https://apify.com/jenko_systems/diario-oficial-uniao-dou?fpr=data)

A API mais simples e completa para acessar o Diário Oficial da União. Pesquise publicações por palavra-chave, órgão ou data — sem precisar ler centenas de páginas manualmente.

## O que você recebe

- **Todas as publicações do dia** em tempo real — Seções 1, 2 e 3
- **Busca por palavra-chave** com filtros de data e seção
- **Filtro por órgão** — ANVISA, Ministério da Fazenda, ANATEL, qualquer entidade
- **Monitoramento automático** — configure uma lista de termos e receba só o que importa

## Seções do DOU

| Seção | Conteúdo |
| --- | --- |
| **Seção 1** | Portarias, decretos, resoluções, atos normativos |
| **Seção 2** | Nomeações, exonerações, aposentadorias, atos pessoais |
| **Seção 3** | Contratos, licitações, editais, avisos, extratos |

## Modos de consulta

### `hoje` — Todas as publicações do dia

```
{
  "mode": "hoje",
  "secao": "do3",
  "max_resultados": 100
}
```

Retorna todas as publicações da Seção 3 do dia atual. Para uma data específica:

```
{
  "mode": "hoje",
  "data": "2026-04-24",
  "secao": "do3"
}
```

### `busca` — Pesquisa por palavra-chave

```
{
  "mode": "busca",
  "termo": "ANVISA",
  "secao": "do1",
  "data_inicio": "2026-04-01",
  "data_fim": "2026-04-30",
  "max_resultados": 50
}
```

Busca todas as publicações que contêm o termo no período. Use aspas para busca exata: `"Vale S.A."`.

### `orgao` — Publicações de um órgão

```
{
  "mode": "orgao",
  "orgao": "Ministério da Fazenda",
  "secao": "todos",
  "dias": 7
}
```

### `monitorar` — Alertas automáticos (ideal para schedulers)

```
{
  "mode": "monitorar",
  "termos": ["VALE S.A.", "Petrobras", "licitação cancelada"],
  "secao": "todos",
  "dias": 1
}
```

Configure este modo no **scheduler da Apify** para rodar diariamente — você recebe automaticamente qualquer publicação nova que mencione os termos monitorados.

## Casos de uso

- **Escritórios de advocacia**: monitorar clientes e processos no DOU
- **Compliance e auditoria**: rastrear publicações de empresas no DOU
- **Jornalismo investigativo**: alertas automáticos por palavras-chave
- **Licitações**: monitorar avisos, editais e contratos por setor
- **RH e concursos**: acompanhar nomeações e exonerações (Seção 2)
- **Gestão pública**: acompanhar atos normativos por órgão

## Dados por artigo

Cada publicação retorna:

```
{
  "url_title": "aviso-de-licitacao-701225077",
  "secao": "do3",
  "tipo": "Aviso de Licitação-Pregão",
  "titulo": "AVISO DE LICITAÇÃO",
  "orgao": "Prefeitura Municipal de Rio Verde",
  "orgao_path": "Prefeituras/Estado de Goiás/Prefeitura Municipal de Rio Verde",
  "ementa": "PREGÃO ELETRÔNICO nº 90025/2026...",
  "texto": "Texto completo da publicação...",
  "data": "24/04/2026",
  "edicao": "76",
  "pagina": "259",
  "url": "https://www.in.gov.br/en/web/dou/-/aviso-de-licitacao-701225077"
}
```

## Volume de publicações

| Seção | Publicações por dia (média) |
| --- | --- |
| Seção 1 | 300–600 |
| Seção 2 | 1.000–3.000 |
| Seção 3 | 1.500–4.000 |

## Fonte dos dados

Dados coletados diretamente do portal oficial da Imprensa Nacional ([in.gov.br](https://www.in.gov.br)) — publicações oficiais do governo federal brasileiro. Atualizados diariamente em dias úteis.