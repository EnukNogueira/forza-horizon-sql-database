# Forza Horizon: catálogo de carros em SQLite

Usei o tema de Forza Horizon para praticar modelagem relacional. Montei um catálogo simulado com **20 marcas e 400 modelos**. Não é a lista oficial de carros do jogo.

## Como modelei

- `marcas`: guarda `id_marca` (chave primária), `nome_marca` e `pais_origem`.
- `carros`: guarda `id_carros` (chave primária autoincrementável), `nome_carro` e `id_marca` (chave estrangeira para `marcas`).

A relação é de **uma marca para vários carros**. Assim, não preciso repetir o nome e o país da fabricante em cada linha de carro.

## Exemplo de consulta

```sql
SELECT
    carros.nome_carro,
    marcas.nome_marca,
    marcas.pais_origem
FROM carros
INNER JOIN marcas
    ON carros.id_marca = marcas.id_marca;
```

Usei esse `JOIN` para listar cada modelo ao lado da marca e do país de origem.

## Como testar

O [script SQL](data_base_forza_horizon.sql) cria as tabelas, insere os dados e roda a consulta. Use um arquivo novo ou de teste: o script recria as tabelas `carros` e `marcas`.

```bash
sqlite3 -cmd "PRAGMA foreign_keys = ON;" forza-teste.db < data_base_forza_horizon.sql
```

Também dá para abrir o script em um editor com suporte a SQLite, como o [SQLite Online](https://sqliteonline.com/).

Enuk Nogueira · [LinkedIn](https://www.linkedin.com/in/enuknogueira/)
