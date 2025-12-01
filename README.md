# S206 - Lista de Testes de API

Projeto de testes automatizados de API REST utilizando Postman e Newman.

## Sobre o Projeto

Este projeto contém uma coleção de testes automatizados para validar operações CRUD (Create, Read, Update, Delete) na API JSONPlaceholder. Os testes cobrem diferentes cenários, incluindo casos de sucesso e falha.

## Testes Implementados

### GET - Operações de Leitura
- **Localiza Post**: Testa a busca de um post específico (ID 1)
  - Valida status code 200
  - Verifica se o título retornado corresponde ao esperado
  
- **Localiza Post Errado**: Testa a busca de um post com ID inválido
  - Valida status code 404 para recurso não encontrado

### POST - Criação de Recursos
- **Faz um Post**: Testa a criação de um novo post
  - Valida status code 201 (Created)
  - Envia dados: título, corpo e userId

### PUT - Atualização de Recursos
- **Atualizando Post**: Testa a atualização de um post existente
  - Valida status code 200
  - Verifica se o título foi alterado corretamente
  
- **Tenta Atualizar Endpoint Errado**: Testa atualização em endpoint inválido
  - Valida status code 404 para endpoint não encontrado

### DELETE - Exclusão de Recursos
- **Deletando Post**: Testa a exclusão de um post
  - Valida status code 200 para exclusão bem-sucedida

## Como Executar os Testes

### Opção 1: Usando Postman (Interface Gráfica)

1. Abra o Postman
2. Clique em **Import**
3. Selecione o arquivo `S206-Lista.postman_collection.json`
4. Execute a coleção completa ou testes individuais

### Opção 2: Usando Newman (Linha de Comando)

#### Pré-requisitos
- Node.js instalado
- NPM instalado

#### Passos para Execução

1. **Instalar as dependências:**
```powershell
npm i
```

2. **Executar os testes:**
```powershell
newman run .\S206-Lista.postman_collection.json -r htmlextra
```

3. **Visualizar os resultados:**
   - Os relatórios HTML são gerados automaticamente na pasta `newman/`
   - Abra o arquivo HTML mais recente para ver o relatório detalhado dos testes


---
**Exercicio 2: Perguntas:**

_1. Quantas suítes de testes você desenvolveu?_

Foram desenvolvidas 4 suítes de testes, cada uma representada por um grupo na coleção GET, PUT, DEL, POST.

_2. Os testes desenvolvidos são manuais ou automatizados?_

Os testes são automatizados, porque estão sendo executados via Newman com o reporter htmlextra.

_3. Onde os testes se localizam na pirâmide de testes?_

Eles se localizam no nível de Testes de API / Testes de Serviço, que fica no meio da pirâmide de testes.

_4. Os testes desenvolvidos são funcionais ou não-funcionais?_

Os testes são funcionais, porque validam status codes (200, 201, 404), retorno correto de dados.

_5. Alguns dos testes desenvolvidos são testes Fim-a-Fim (End-to-End)?_

Não, nenhum deles é E2E.

_O que se deve fazer para que os testes desenvolvidos funcionem em modo regressão?_

- Garantir que os testes rodem repetidamente sem intervenção humana
- Incluir os testes num pipeline de CI/CD

---
