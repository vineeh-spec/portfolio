# Portfólio QA – Vinicius Nascimento

Portfólio de testes de software em construção. GitHub: [@vineeh-spec](https://github.com/vineeh-spec)

## Projeto 1: Teste manual do Sauce Demo

**Objetivo:** garantir que login, listagem de produtos, ordenação, carrinho e checkout funcionam corretamente.

| | |
|---|---|
| **Site testado** | [saucedemo.com](https://www.saucedemo.com/) |
| **Tipo de teste** | Manual |
| **Escopo** | Login, lista de produtos, ordenação, página do produto, carrinho e checkout |
| **Usuários** | `problem_user` (com defeitos) e `standard_user` (referência) |
| **Ambiente** | Navegador web (Chrome), 09/12/2026 |
| **Resultado** | 9 defeitos: **3 de gravidade alta**, **5 média** e **1 baixa** |

Cada defeito foi documentado em **Passo, Esperado e Aconteceu**. Os bugs 04 e 05 foram retestados e reescritos para descrever somente o que se reproduz.

### Defeitos encontrados

| ID | Título | Gravidade |
|----|--------|-----------|
| 01 | Página do produto abre outro item | Média |
| 02 | Produto inexistente | Média |
| 03 | Add to cart não funciona em alguns produtos | Alta |
| 04 | Contador do carrinho não bate com os itens | Média |
| 05 | Remove não funciona na lista nem na página do produto | Média |
| 06 | Imagens dos produtos todas iguais | Baixa |
| 07 | Ordenação não funciona | Média |
| 08 | Campos do checkout apagam o que é digitado | Alta |
| 09 | Checkout não avança | Alta |

### Evidências

Lista de produtos com `problem_user`:

![Lista de produtos](evidencias/02_produtos.png)

Clicar em "Sauce Labs Fleece Jacket" abre a página "ITEM NOT FOUND" (defeitos 01 e 02):

![Página do produto abre ITEM NOT FOUND](evidencias/05_detalhe_fleece.png)

Add to cart nessa página faz o contador mostrar 1 com o carrinho vazio (defeito 04):

![Contador do carrinho sem itens no carrinho](evidencias/06_carrinho_fantasma.png)

Todos os prints anotados estão na pasta [`evidencias/`](evidencias/). A numeração dentro dos prints segue a ordem do vídeo; os IDs do relatório são os da tabela acima.

### Arquivos

- [Relatório de teste completo (PDF, 1 página)](Relatorio_Teste_QA_Sauce_Demo_Vinicius.pdf)
- [Vídeo do fluxo testado (MP4)](sauce-demo-tour.mp4)

### Casos de teste

Escrevi e executei 21 casos de teste no Sauce Demo, cobrindo login, lista de produtos, ordenação, página do produto, carrinho, checkout e logout. **14 passaram e 7 falharam**. As 7 falhas foram todas com o `problem_user` (CT-07, CT-10, CT-12, CT-15, CT-16, CT-17 e CT-20) e estão ligadas aos bugs 01 a 09 já documentados acima. Nenhum bug novo foi encontrado.

- [Planilha de casos de teste (Excel)](casos-de-teste/Casos_de_Teste_Sauce_Demo.xlsx)
- [Pasta com a planilha, o LEIA-ME e os prints das falhas](casos-de-teste/)

## Próximos passos

Escrever casos de teste para login, carrinho e checkout e fazer novo reteste dos defeitos após as correções.
