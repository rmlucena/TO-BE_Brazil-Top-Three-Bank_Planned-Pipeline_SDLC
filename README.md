# TO-BE_Brazil-Top-Three-Bank_Planned-Pipeline_SDLC
BobLucena Team: TO-BE Brazil-Top-Three-Bank DevOps Planned Pipeline Workflow SDLC

Protótipo desenvolvido para o **IBM Code Hackathon**, apresentando o desenho **TO-BE** (estado futuro) do fluxo de SDLC do pipeline de deploy mainframe de um dos três maiores bancos do Brasil, com foco no **Planned Pipeline**.

## 💡 Motivação

O pipeline **AS-IS** (estado atual) é altamente sujeito a erros: depende de mais de 13 transições manuais, múltiplos aprovadores humanos, um ciclo rígido de AUDIT + FREEZE e passos de conflito totalmente manuais — resultando em um processo lento e propenso a falhas.

Este protótipo demonstra como um redesenho **TO-BE**, orientado por automação máxima, qualidade "shift-left" e tratamento de erros orientado por políticas, pode reduzir o ciclo de entrega em cerca de **60%**, com apenas **3 ações humanas** em todo o fluxo.

## 🎯 O que o protótipo resolve

- Elimina promoções manuais de ambiente, automatizando todas as transições de estado via gates de qualidade.
- Substitui o mecanismo manual de AUDIT + FREEZE por um serviço automatizado de immutability lock.
- Automatiza a validação de CHG (TRACK) e a resolução de conflitos não-quebrantes.
- Move a checagem de qualidade (Hexavision) para o início do processo (pre-commit), antes de qualquer pacote entrar no pipeline.
- Registra eventos estruturados de pass/fail no Jira para rastreabilidade e auditoria total.

## 🛠️ Tecnologia utilizada

- **IBM Bob** — IA agêntica usada para gerar, revisar e refinar o protótipo do fluxo TO-BE (arquitetura, documentação e artefatos visuais).

## 🎥 Demonstração

Este repositório contém a **demonstração em vídeo** mostrando como o protótipo foi criado com o IBM Bob, do levantamento do fluxo AS-IS até o desenho final do TO-BE.

> 📹 *[Link para o vídeo será adicionado aqui]*

## 📂 Conteúdo do repositório

- Diagrama do fluxo AS-IS
- Diagrama do fluxo TO-BE (Planned Pipeline)
- Especificação SDLC do TO-BE
- Resumo de novos pacotes de software / integrações necessárias para o TO-BE
- Vídeo de demonstração da criação do protótipo

## 👤 Autor

Roberto — desenvolvedor COBOL/mainframe, projeto individual submetido ao IBM Code Hackathon.

---
*Protótipo criado com o apoio do IBM Bob.*
