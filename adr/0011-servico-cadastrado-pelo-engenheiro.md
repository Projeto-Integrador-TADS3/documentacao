# ADR-0011: Serviço cadastrado pelo Engenheiro, com selo Anatel vindo do equipamento

- **Status:** Aceita
- **Data:** 2026-12-02
- **Issue:** #

## Contexto

O serviço era um texto livre ("descrição") com classificação NATEL própria, e as horas ficavam em uma "análise crítica" separada, ligada ao equipamento. Isso gerava descrições inconsistentes, mistura de selos e um cadastro a mais para o Engenheiro manter. O Comercial também editava partes do catálogo que são responsabilidade da engenharia.

## Decisão

- O **Engenheiro** (e o Admin) cadastra o serviço: equipamento, tecnologia, prazo, horas de engenheiro e de técnico, e tipo (Interno ou Externo; Externo só o Engenheiro cria).
- O **Comercial** apenas visualiza o catálogo e edita toda a seção de preço do serviço (preço financeiro, preço comercial, peso e valor-hora).
- Um serviço é a combinação **equipamento + tecnologia + tipo**. A identificação é gerada: "Ensaio (ou Calibração) de {tecnologia} — {equipamento}".
- Todo equipamento é de **Ensaio** ou de **Calibração** e pode ser **acreditado**. O selo é o **Selo Anatel**, incluído automaticamente nos entregáveis quando a proposta tem algum equipamento acreditado. Não há selo Inmetro nem classificação no serviço.
- Tecnologias vêm de um **catálogo** (`Technologies`); cada equipamento guarda o escopo de cada tecnologia. Modelos ficam por fabricante (`ManufacturerModels`) e são sugeridos no cadastro.
- Alterar o equipamento dentro do formulário do serviço cria uma **nova instância** do equipamento (`SourceEquipmentId` aponta a original, fotos são copiadas). O equipamento original e os outros serviços não mudam.
- A **análise crítica** foi extinta. A migração copiou as horas da análise para os serviços do equipamento. Propostas antigas mantêm o snapshot.
- Fabricantes, organismos e laboratórios passam a ser mantidos por Engenheiro e Admin.

## Consequências

- Identificação dos serviços padronizada e filtro da proposta por tecnologia direto.
- Menos cadastros: horas ficam no próprio serviço.
- Equipamentos podem se multiplicar por causa das instâncias criadas no serviço; o campo de origem permite rastrear e consolidar depois.
- Propostas com mistura de acreditado e não acreditado são permitidas; o selo vale quando há pelo menos um equipamento acreditado.
