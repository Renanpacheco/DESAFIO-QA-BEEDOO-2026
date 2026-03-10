# DESAFIO-QA-BEEDOO-2026

## Sobre o desafio

Este repositório contém a documentação e os resultados do desafio técnico de QA proposto no processo seletivo da **Beedoo**.



Aplicação testada:

https://creative-sherbet-a51eac.netlify.app/


## Objetivo da aplicação

A aplicação analisada neste desafio é um sistema simples de **cadastro e listagem de cursos** e tem como objetivo permitir:

- Cadastro de cursos
- Visualização dos cursos cadastrados em uma listagem


##  Principais fluxos identificados

Durante a exploração da aplicação, foram identificados os seguintes fluxos principais:

1. Cadastro de curso
2. Listagem de cursos cadastrados
3. Exibição das informações do curso na interface
4. Validação de campos durante o cadastro


## Pontos críticos para teste

Alguns pontos foram considerados mais críticos durante a análise:

- Validação de campos no cadastro
- Comportamento da aplicação ao salvar dados inválidos
- Consistência das informações exibidas na listagem
- Manipulação de entradas inesperadas
- Integridade dos dados exibidos na interface
- Forma de apresentação dos cursos para o usuário
- Erros demonstrados durante as operações



## Decisões tomadas para criação dos testes

Durante a modelagem dos testes foram considerados:

- Cenários positivos (fluxos esperados)
- Cenários negativos (dados inválidos)
- Validações de campos
- Possíveis comportamentos inesperados
- Testes de consistência na listagem de cursos



# 📋 Cenários e casos de teste

Os cenários e casos de teste foram documentados em uma planilha do Google Sheets.

A planilha contém:

- O número do Caso de teste
- Cenários de teste
- Nome do caso de teste
- Casos de teste detalhados no formato Gherkin
- Dado
- Quando
- Então
- Dados de teste
- Status da execução
- ID Bug
- Título bug

Também foi marcada nas cores e significados:

- Verde: Teste executado e marcado como Concluído
- Vermelho: Teste executado e marcado com falha de severidade Alta
- Laranja: Teste executado e marcado com falha de severidade Média
- Azul: Teste executado e marcado com falha de severidade Baixa

# Link da planilha de testes:

**[https://docs.google.com/spreadsheets/d/1RodsWoK8ep4D8O6oyww9hJnOylkBuKV4pwRRRfLTkyc/edit?usp=sharing]**


# Link da pasta com evidências

**[https://drive.google.com/drive/folders/1fTlG3qtftGwtovf4g8dtcGBotG5adpSk?usp=sharing]**

# Estrutura das pastas

## Casos de testes
- Cenários
    - Nomes cenários
        - CT xx
            - Documento CT
            - Evidências

## Bugs
    - nome do bug
        - Documento bug
        - Evidências
        - Resultado esperado
 
