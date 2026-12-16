# calculadora web
# Calculadora Web

Uma calculadora web responsiva construída com **HTML5**, **CSS3** e **JavaScript** puro, com suporte a cliques na tela e digitação pelo teclado físico.

## Funcionalidades

* **Operações básicas:** adição (`+`), subtração (`-`), multiplicação (`×`), divisão (`÷`) e porcentagem (`%`).
* **Controle de visor e edição:** botão `C` para limpar tudo, `⌫` para apagar o último dígito e suporte a números decimais (`.`).
* **Prevenção de erros básicos:** bloqueio de divisão por zero com aviso ao usuário e ajuste de precisão decimal para evitar dízimas de ponto flutuante (como `0.1 + 0.2`).
* **Suporte ao teclado físico:**
  * Números `0`–`9` para digitar.
  * `+`, `-`, `*`, `/`, `%` para selecionar operações.
  * `.` ou `,` para ponto decimal.
  * `Enter` ou `=` para calcular o resultado.
  * `Backspace` para apagar o último caractere.
  * `Esc` para limpar o visor.

## Como executar

1. Salve o código da calculadora em um arquivo chamado `index.html`.
2. Dê dois cliques no arquivo `index.html` para abri-lo diretamente no seu navegador (ou abra via extensão *Live Server* no VS Code).

## Estrutura do projeto

O projeto é composto por um único arquivo autocontido (`index.html`), dividido em:

* **Estrutura (`HTML`):** visor e grade de botões.
* **Estilo (`CSS`):** layout centralizado em tema escuro com *Grid Layout* e feedback visual ao passar ou clicar nos botões.
* **Lógica (`JavaScript`):** gerenciamento de estado da calculadora, cálculo das operações e ouvinte de eventos de teclado (`keydown`).

## Possíveis melhorias futuras

* Adicionar um painel com o histórico das últimas contas feitas.
* Expandir para modo científico (potência, raiz quadrada, parênteses).
*
