z# DDL, DML, DQL e Procedures - SQL

## DDL

### Tabelas

```sql
-- Excluir tabela caso ela exista
DROP TABLE IF EXISTS produtos;
DROP TABLE IF EXISTS categorias;

-- Criar nova tabela
CREATE TABLE produtos (
    codigo INT PRIMARY KEY,
    descricao VARCHAR(255) NOT NULL,
    preco DECIMAL(16, 2) NOT NULL,
    ativo BOOLEAN NOT NULL,
    data_cadastro TIMESTAMP NOT NULL
);
```

O `DROP TABLE IF EXISTS` remove a tabela informada caso ela já exista no banco, evitando erro quando ela ainda não foi criada. O `CREATE TABLE` cria a estrutura `produtos`, definindo `codigo` como chave primária, `descricao` como texto obrigatório, `preco` como valor decimal com até 16 dígitos e 2 casas decimais, `ativo` como campo booleano e `data_cadastro` como data/hora, ambos também obrigatórios (`NOT NULL`).

### Alteração de Tabelas

```sql
-- Adicionar uma nova coluna
ALTER TABLE produtos ADD COLUMN categoria VARCHAR(100);

-- Excluir uma coluna
ALTER TABLE produtos DROP COLUMN categoria;

-- Adicionar código da categoria
ALTER TABLE produtos ADD COLUMN categoria_codigo INT;
```

O `ALTER TABLE ... ADD COLUMN` adiciona uma nova coluna a uma tabela já existente, como `categoria` e, mais adiante, `categoria_codigo`. Já o `ALTER TABLE ... DROP COLUMN` remove uma coluna da tabela — nesse caso, a coluna `categoria` é removida antes de ser substituída pela abordagem com `categoria_codigo`.

### Criar tabela de categorias

```sql
CREATE TABLE categorias (
    codigo INT PRIMARY KEY,
    descricao VARCHAR(100) NOT NULL
);
```

Cria a tabela `categorias`, com `codigo` como chave primária e `descricao` como campo de texto obrigatório, que será usada posteriormente para relacionar produtos às suas categorias.

**Comandos utilizados em DDL**

| Comando | Descrição |
|---|---|
| DROP TABLE IF EXISTS | Remove uma tabela, caso ela exista, sem gerar erro se ela não existir |
| CREATE TABLE | Cria uma nova tabela, definindo colunas e tipos de dados |
| ALTER TABLE ... ADD COLUMN | Adiciona uma nova coluna a uma tabela já existente |
| ALTER TABLE ... DROP COLUMN | Remove uma coluna existente de uma tabela |
| PRIMARY KEY | Define a chave primária da tabela (identificador único) |
| NOT NULL | Torna o preenchimento do campo obrigatório |

---

## DML

### Insert

```sql
-- Inserir um registro
INSERT INTO produtos (codigo, descricao, preco, ativo, data_cadastro)
VALUES (10, 'placa ovo', 18.99, TRUE, CURRENT_TIMESTAMP);

-- Inserir outro registro
INSERT INTO produtos (codigo, descricao, preco, ativo, data_cadastro)
VALUES (20, 'peito de frango kg', 27.99, TRUE, CURRENT_TIMESTAMP);

-- Inserir outro registro
INSERT INTO produtos (codigo, descricao, preco, ativo, data_cadastro)
VALUES (30, 'peito de frango kg', 23.99, TRUE, CURRENT_TIMESTAMP);
```

O `INSERT INTO ... VALUES` adiciona um novo registro à tabela `produtos`, informando o valor de cada coluna listada. O campo `data_cadastro` recebe `CURRENT_TIMESTAMP`, que preenche automaticamente com a data e hora atuais do momento da inserção.

```sql
-- Inserir categorias
INSERT INTO categorias (codigo, descricao)
VALUES (1, 'Alimentos'), (2, 'Bebidas'), (3, 'Higiene');
```

Aqui vários registros são inseridos em uma única instrução, listando conjuntos de valores separados por vírgula — de forma equivalente a um `insertMany()` no MongoDB.

**Comandos utilizados em Insert**

| Comando | Descrição |
|---|---|
| INSERT INTO ... VALUES | Insere um novo registro (linha) em uma tabela |
| INSERT INTO ... VALUES (...), (...), (...) | Insere vários registros de uma só vez em uma única instrução |

### Update

```sql
-- Atualizar o preço de um produto
UPDATE produtos SET preco = 16.25 WHERE codigo = 10;

-- Associar produtos às categorias
UPDATE produtos SET categoria_codigo = 1 WHERE codigo IN (10, 30);
```

O `UPDATE ... SET ... WHERE` localiza o(s) registro(s) que atendem à condição do `WHERE` e altera o valor da coluna indicada — no primeiro caso, o preço do produto de código 10. No segundo exemplo, a cláusula `IN` permite aplicar a mesma atualização a vários registros de uma vez, verificando se o `codigo` está presente na lista informada (10 ou 30).

**Comandos utilizados em Update**

| Comando | Descrição |
|---|---|
| UPDATE ... SET ... WHERE | Atualiza o valor de uma ou mais colunas nos registros que atendem à condição |
| IN | Verifica se o valor de uma coluna está presente em uma lista de valores |

### Delete

```sql
-- Excluir um produto
DELETE FROM produtos WHERE codigo = 20;
```

O `DELETE FROM ... WHERE` remove o(s) registro(s) que atendem à condição informada — nesse caso, o produto de código 20. Sem o `WHERE`, o comando removeria todos os registros da tabela.

**Comandos utilizados em Delete**

| Comando | Descrição |
|---|---|
| DELETE FROM ... WHERE | Remove os registros que atendem à condição informada |

---

## DQL

### Select

```sql
-- Mostrar todos os registros
SELECT * FROM produtos;

-- Mostrar registros com código diferente de 0
SELECT * FROM produtos WHERE codigo != 0;

-- Mostrar registros ordenados pela descrição em ordem decrescente
SELECT * FROM produtos WHERE codigo != 0 ORDER BY descricao DESC;
```

O `SELECT *` sem filtro retorna todos os registros e colunas da tabela `produtos`. Adicionando `WHERE codigo != 0`, apenas os registros cujo código é diferente de 0 são retornados. Combinando com `ORDER BY descricao DESC`, o resultado é ordenado pela coluna `descricao` em ordem decrescente.

### Distinct

```sql
SELECT DISTINCT descricao FROM produtos p;
```

O `DISTINCT` elimina valores repetidos do resultado, retornando cada `descricao` apenas uma vez, mesmo que existam produtos diferentes com a mesma descrição.

### Order By + Limit

```sql
SELECT * FROM produtos p ORDER BY codigo DESC LIMIT 2;
```

Combina `ORDER BY codigo DESC` para ordenar os produtos do maior para o menor código com `LIMIT 2`, que restringe o resultado às duas primeiras linhas retornadas — ou seja, os dois produtos de maior código.

### Alias

```sql
-- Utilizar um apelido para a tabela
SELECT prod.codigo, prod.descricao, prod.preco FROM produtos prod;

-- Utilizar apelidos para as colunas
SELECT prod.codigo AS cod, prod.descricao AS descr, prod.preco AS prec FROM produtos prod;
```

No primeiro exemplo, `prod` é um apelido (alias) para a tabela `produtos`, usado para referenciar as colunas de forma mais curta. No segundo, o `AS` cria apelidos para as próprias colunas retornadas (`cod`, `descr`, `prec`), alterando apenas o nome de exibição do resultado, sem alterar os dados.

### Inner Join

```sql
SELECT p.codigo, p.descricao AS produto, p.preco, c.descricao AS categoria
FROM produtos p
INNER JOIN categorias c ON p.categoria_codigo = c.codigo;
```

O `INNER JOIN` combina registros das tabelas `produtos` e `categorias`, relacionando-os pela condição `p.categoria_codigo = c.codigo`. Assim, o resultado traz cada produto junto com a descrição de sua categoria correspondente, retornando apenas os produtos que possuem uma categoria associada.

**Comandos e cláusulas utilizados em DQL**

| Comando/Cláusula | Descrição |
|---|---|
| SELECT | Consulta e retorna dados de uma ou mais tabelas |
| WHERE | Filtra os registros retornados de acordo com uma condição |
| != | Operador de diferença — retorna registros diferentes do valor informado |
| ORDER BY | Ordena os resultados por uma coluna, em ordem crescente (padrão) ou decrescente (`DESC`) |
| DISTINCT | Remove valores repetidos, retornando apenas ocorrências únicas |
| LIMIT | Limita a quantidade de registros retornados pela consulta |
| AS | Cria um apelido (alias) para tabela ou coluna |
| INNER JOIN ... ON | Combina registros de duas tabelas com base em uma condição de relacionamento |

---

## Procedures

### Procedure CRUD de clientes

```sql
-- Excluir a procedure
-- DROP PROCEDURE public.crud_cliente();

-- Criar (ou substituir) a procedure
CREATE OR REPLACE PROCEDURE public.crud_cliente(
    p_acao VARCHAR,
    p_id INT,
    p_nome VARCHAR,
    p_cidade VARCHAR)
    LANGUAGE plpgsql
AS $procedure$
DECLARE
    vv_nome VARCHAR;
    vv_cidade VARCHAR;
BEGIN
    IF (p_acao = 'C') THEN
        INSERT INTO clientes (id, nome, cidade)
        VALUES (p_id, p_nome, p_cidade);
    ELSEIF (p_acao = 'R') THEN
        FOR vv_nome, vv_cidade IN
            SELECT nome, cidade FROM clientes
            WHERE id = p_id
        LOOP
            RAISE NOTICE 'Nome % Cidade %', vv_nome, vv_cidade;
        END LOOP;
    ELSEIF (p_acao = 'U') THEN
        RAISE NOTICE 'ATUALIZAR';
    ELSEIF (p_acao = 'D') THEN
        RAISE NOTICE 'EXCLUIR';
    END IF;
END;
$procedure$;
```

Uma **procedure** é um bloco de código guardado no próprio banco, que pode ser executado depois com um único comando. O `CREATE OR REPLACE PROCEDURE` cria a procedure `crud_cliente` ou, se ela já existir, a substitui pela nova versão. Ela recebe quatro parâmetros: `p_acao`, que diz qual operação executar, e `p_id`, `p_nome` e `p_cidade`, que trazem os dados do cliente. O `LANGUAGE plpgsql` indica que o corpo foi escrito na linguagem procedural do PostgreSQL, e o trecho entre `$procedure$` e `$procedure$` delimita esse corpo.

No `DECLARE` são criadas as variáveis `vv_nome` e `vv_cidade`, que guardam os valores lidos na consulta. Entre o `BEGIN` e o `END`, o `IF / ELSEIF` escolhe o que fazer de acordo com `p_acao`, seguindo o mesmo CRUD dos outros estudos:

- `'C'` (Create): insere um registro na tabela `clientes` com os valores recebidos.
- `'R'` (Read): percorre com `FOR ... LOOP` as linhas retornadas pela consulta (o cliente do `p_id` informado) e mostra cada uma com `RAISE NOTICE`, onde cada `%` é substituído, na ordem, pelos valores indicados.
- `'U'` (Update) e `'D'` (Delete): por enquanto apenas exibem uma mensagem, já que a atualização e a exclusão ainda não foram implementadas.

A procedure usa a tabela `clientes`, com as colunas `id`, `nome` e `cidade`.

### Chamar a procedure

```sql
-- Create: inserir um cliente
CALL crud_cliente('C', 100, 'jefté', 'fsa');

-- Read: consultar o cliente pelo id
CALL crud_cliente('R', 100, '', '');

-- Update: por enquanto apenas exibe uma mensagem
CALL crud_cliente('U', 100, 'jefté', 'fsa');

-- Delete: por enquanto apenas exibe uma mensagem
CALL crud_cliente('D', 100, '', '');
```

O `CALL` executa a procedure, passando os argumentos na mesma ordem dos parâmetros. O primeiro argumento (`'C'`, `'R'`, `'U'` ou `'D'`) define a ação. No Read, o nome e a cidade são enviados vazios porque só o `id` é usado na consulta. As mensagens do `RAISE NOTICE` aparecem na área de mensagens do cliente SQL, e não na tabela de resultados.

**Comandos utilizados em Procedures**

| Comando | Descrição |
|---|---|
| CREATE OR REPLACE PROCEDURE | Cria uma procedure ou substitui a que já existe com o mesmo nome |
| DROP PROCEDURE | Exclui uma procedure |
| LANGUAGE plpgsql | Define a linguagem procedural do PostgreSQL usada no corpo |
| DECLARE | Declara as variáveis usadas dentro da procedure |
| BEGIN ... END | Delimita o bloco de código executado pela procedure |
| IF ... ELSEIF ... END IF | Executa um trecho diferente conforme a condição verdadeira |
| FOR ... IN ... LOOP | Percorre, linha a linha, o resultado de uma consulta |
| RAISE NOTICE | Exibe uma mensagem, substituindo cada `%` pelos valores informados |
| CALL | Executa uma procedure |
