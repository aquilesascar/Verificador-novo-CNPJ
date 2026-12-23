# Validador de CNPJ Alfanumérico em MIPS Assembly

Programa em MIPS Assembly que valida números de CNPJ no novo formato alfanumérico, desenvolvido como trabalho prático da disciplina de Arquitetura e Organização de Computadores.

## Informações gerais

* **Instituição:** Instituto Federal de Minas Gerais (IFMG), Campus Ouro Branco
* **Curso:** Bacharelado em Sistemas de Informação
* **Disciplina:** Arquitetura e Organização de Computadores
* **Professor:** Saulo Henrique Cabral Silva
* **Projeto:** Trabalho Prático 3
* **Autores:** Aquiles Ascar e Estella Moreira

## Descrição

O programa resolve um problema proposto no enunciado: o empresário "Seu José" precisa de um método confiável para verificar o CNPJ de clientes no momento do cadastro, evitando fraudes e inadimplência.

Ele implementa o algoritmo de validação do **novo formato de CNPJ alfanumérico**, conforme as regras do Anexo da Instrução Normativa da Receita Federal: cálculo dos dois dígitos verificadores (DVs) com pesos e Módulo 11. Cada caractere é convertido para valor numérico subtraindo 48 do seu código ASCII, o que permite tratar tanto dígitos quanto letras.

## Funcionalidades

* **Validação de CNPJ:** valida um CNPJ de 14 caracteres (12 primeiros alfanuméricos e 2 DVs numéricos).
* **Entrada pelo console:** solicita que o usuário digite o CNPJ.
* **Sistema de tentativas:** permite até **três tentativas** para inserir um CNPJ válido.
* **Retorno ao usuário:**
    * `"Este e um CNPJ valido"` em caso de sucesso.
    * `"Este e um CNPJ invalido, tente outra vez"` a cada tentativa incorreta.
    * Após três falhas, `"Compra bloqueada por inserção de informação incorreta"` e o programa encerra.

## Tecnologias

* MIPS Assembly
* Simulador MARS 4.5

## Como executar

1. Abra o simulador MARS 4.5.
2. Em `File > Open...`, selecione o arquivo `cnpj.asm`.
3. Monte o código em `Run > Assemble` (ou tecla `F3`).
4. Execute em `Run > Go` (ou tecla `F5`).
5. Use a janela **"Run I/O"** para ver as mensagens e digitar o CNPJ quando solicitado.

## Estrutura do código

* **`.data`**: strings de interação com o usuário, buffers do CNPJ e arrays de pesos para o cálculo dos DVs.
* **`main` / `tentativas`**: ponto de entrada; controla o fluxo principal e o limite de 3 tentativas.
* **`copia`**: cria uma cópia do CNPJ digitado, preservando a entrada original para a comparação final.
* **`somaDv1` / `somaDv2`**: calculam o primeiro e o segundo dígito verificador (soma ponderada e Módulo 11).
* **`compararCNPJ`**: compara, caractere a caractere, o CNPJ digitado com a cópia que contém os DVs calculados.
* **`igual` / `diferente` / `bloqueado`**: direcionam para a saída correta (sucesso, nova tentativa ou bloqueio).
* **`fim`**: ponto de saída único que encerra o programa.
