# Documentação da API de Gerenciamento de Produtos

## Descrição Geral
A API de Gerenciamento de Produtos é uma interface que permite a criação, leitura, atualização e exclusão de produtos em um sistema de gerenciamento de inventário. Desenvolvida para facilitar a integração com diferentes sistemas, ela oferece uma maneira eficiente e segura de gerenciar produtos.

- Facilitar a integração com sistemas de gerenciamento de inventário.
- Prover uma interface simples e eficiente para operações CRUD (Criar, Ler, Atualizar, Excluir) de produtos.
- Simular a execução das operações utilizando um arquivo JSON como armazenamento de dados.
- Garantir a simplicidade do programa, sem autenticação ou complexidades adicionais.
- Facilitar a integração com sistemas de gerenciamento de inventário.
- Prover uma interface simples e eficiente para operações CRUD (Criar, Ler, Atualizar, Excluir) de produtos.
- Garantir a segurança e integridade dos dados dos produtos.

## Funcionalidades
- **Criar Produto**: Permite a criação de novos produtos no sistema.
- **Listar Produtos**: Retorna uma lista de todos os produtos cadastrados.
- **Atualizar Produto**: Permite a atualização das informações de um produto existente.
- **Excluir Produto**: Remove um produto do sistema.

## Tecnologias Utilizadas
- **Linguagem de Programação**: Node.js
- **Framework**: Express.js
- **Banco de Dados**: JSON (arquivo local)
- **Autenticação**: Não implementada
-
- **Documentação**: Swagger

## Exemplos de Requisições e Respostas

### Criar Produto
**Requisição**:

```http
POST /api/produtos
Content-Type: application/json
Authorization: Bearer {token}

{
    "nome": "Produto Exemplo",
    "descricao": "Descrição do produto exemplo",
    "preco": 100.00,
    "estoque": 50
}
```

**Resposta**:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
    "id": "60c72b2f9b1e8a001c8e4d5a",
    "nome": "Produto Exemplo",
    "descricao": "Descrição do produto exemplo",
    "preco": 100.00,
    "estoque": 50,
    "createdAt": "2023-10-01T12:00:00Z",
    "updatedAt": "2023-10-01T12:00:00Z"
}
```

### Listar Produtos
**Requisição**:

```http
GET /api/produtos
Authorization: Bearer {token}
```

**Resposta**:

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
    {
        "id": "60c72b2f9b1e8a001c8e4d5a",
        "nome": "Produto Exemplo",
        "descricao": "Descrição do produto exemplo",
        "preco": 100.00,
        "estoque": 50,
        "createdAt": "2023-10-01T12:00:00Z",
        "updatedAt": "2023-10-01T12:00:00Z"
    }
]
```

### Atualizar Produto
**Requisição**:

```http
PUT /api/produtos/{id}
Content-Type: application/json
Authorization: Bearer {token}

{
    "nome": "Produto Exemplo Atualizado",
    "descricao": "Descrição atualizada do produto exemplo",
    "preco": 120.00,
    "estoque": 40
}
```

**Resposta**:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "id": "60c72b2f9b1e8a001c8e4d5a",
    "nome": "Produto Exemplo Atualizado",
    "descricao": "Descrição atualizada do produto exemplo",
    "preco": 120.00,
    "estoque": 40,
    "createdAt": "2023-10-01T12:00:00Z",
    "updatedAt": "2023-10-01T12:30:00Z"
}
```

### Excluir Produto
**Requisição**:

```http
DELETE /api/produtos/{id}
Authorization: Bearer {token}
```

**Resposta**:

```http
HTTP/1.1 204 No Content
```

## Instruções de Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/nome-do-repositorio.git
   ```

2. Navegue até o diretório do projeto:
   ```bash
   cd nome-do-repositorio
   ```

3. Instale as dependências:
   ```bash
   npm install
   ```

4. Configure as variáveis de ambiente no arquivo `.env`:
   ```env
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/nome-do-banco
   JWT_SECRET=sua_chave_secreta
   ```

5. Inicie o servidor:
   ```bash
   npm start
   ```

A API estará disponível em [http://localhost:3000](http://localhost:3000).