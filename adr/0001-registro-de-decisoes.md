# ADR-0001: Registrar decisões arquiteturais em ADRs

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

O time é pequeno (4 integrantes), com rodízio de foco entre backend, web e mobile. Decisões importantes ficavam em conversas e o documento de arquitetura chegou a citar tecnologias que não foram adotadas (Next.js, PostgreSQL).

## Decisão

Toda decisão que afete mais de um repositório, a escolha de tecnologia ou um contrato entre camadas é registrada como ADR neste diretório, no formato de Michael Nygard (Contexto, Decisão, Consequências), numerada em sequência. ADRs não são editadas depois de aceitas: uma decisão nova substitui a anterior e marca o status como "Substituída por ADR-XXXX".

## Consequências

- Histórico das decisões fica versionado junto da documentação.
- O `arquitetura.md` passa a resumir e linkar os ADRs, em vez de repetir argumentos.
- Custo: alguns minutos por decisão; revisão no mesmo PR da mudança.
