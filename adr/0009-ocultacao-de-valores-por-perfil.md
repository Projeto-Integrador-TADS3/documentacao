# ADR-0009: Ocultação de valores monetários por perfil na serialização

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

O Engenheiro não pode ver preços, custos nem faturamento. Esconder só na interface não basta: qualquer DTO novo poderia vazar valores pela API.

## Decisão

Todo campo de valor nos DTOs é marcado com **`[Money]`** e omitido na serialização JSON para quem não é Comercial ou Admin (`Utils/MoneySerialization.cs`). A API **não inicia** se algum DTO tiver um campo com nome de valor (`Price`, `Value`, `Revenue`...) sem classificação explícita. Os controllers também anulam esses valores (`PriceRedaction`) como segunda camada. DTOs `[ClientFacing]` do link público mostram ao cliente os valores da própria proposta.

## Consequências

- Proteção por padrão: esquecer a marcação impede a API de subir, em vez de vazar dados.
- Painel de engenharia e eventos SignalR nunca trazem valores.
- Coberto pela bateria e2e `seguranca`.
