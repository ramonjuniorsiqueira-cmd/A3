# Recomendador de Módulos SAP SuccessFactors

Sistema de apoio à decisão em **Java (CLI)** desenvolvido para auxiliar equipes de RH e consultores a identificar quais módulos do **SAP SuccessFactors** devem ser priorizados com base nas dores operacionais e na estratégia da empresa.

## Sobre o Projeto

Criado a partir de um estudo de caso de transformação digital em RH (cenário de uma organização com 2.500 colaboradores e operações descentralizadas), o algoritmo traduz regras reais de arquitetura SAP para a prática:

-> **Diagnóstico Interativo:** Avalia 7 dores operacionais ligadas à jornada *Hire-to-Retire* (dados em planilhas, recrutamento lento, admissão manual, ponto, folha de pagamento, desempenho e capacitação).
-> **Ponderação Estratégica:** Ajusta a pontuação dos módulos conforme o foco principal da diretoria no momento.
-> **Regra de Arquitetura em Dois Níveis (Employee Central):**
  -> *Obrigatório:* Inclui automaticamente o **Employee Central** na Fase 1 quando módulos dependentes (como *Onboarding*, *Time Tracking* ou *Payroll*) são selecionados.
  -> *Recomendado:* Sugere a inclusão opcional quando apenas módulos independentes (*Recruiting*, *Performance & Goals* ou *Learning*) vão ser escolhidos.
- **Roadmap Faseado:** Ordena as recomendações por relevância e separa a entrega em **Fase 1 (Base da Solução)** e **Fase 2 (Módulos de Negócio)**.

## Tecnologias Utilizadas

- **Java** (Programação Orientada a Objetos, `ArrayList`, tratamento de exceções e `Scanner`)
- **Conceitos SAP HCM / SuccessFactors** (Arquitetura Cloud, *Core HR* e jornada *Hire-to-Retire*)
