# Aula de SQL com Docker + VS Code  
## Instanciação de Banco de Dados MySQL e Criação Estrutural via DDL

Este guia ensina a configurar um ambiente completo de desenvolvimento SQL combinando **Docker** para instanciar o servidor MySQL e **VS Code** para escrever e executar queries. O objetivo é permitir um ambiente padronizado, limpo, replicável e fácil de administrar para aulas e projetos.



# 1. Objetivo da Aula

Nesta aula você irá:

- Preparar um ambiente MySQL usando Docker no Windows  
- Conectar o banco ao VS Code usando a extensão MySQL (Weijan Chen)  
- Criar um banco de dados chamado `minicurso_sql`  
- Entender a linguagem DDL (Data Definition Language)  
- Criar tabelas relacionadas (`marca` e `produtos`)  
- Aplicar boas práticas na construção de queries SQL  



# 2. Vantagens de Trabalhar com SQL usando Docker + VS Code

## Por que Docker?

- **Isolamento total do ambiente**  
- **Reprodutibilidade**  
- **Facilidade de manutenção**  
- **Persistência controlada**

## Por que VS Code?

- Interface moderna  
- Extensão profissional  
- Execução rápida de queries  
- Autocomplete, histórico e organização  



# 3. O que é Docker?

Docker é uma plataforma de containers que executa aplicações em ambientes isolados.

Conceitos básicos:

- **Imagem**: modelo do ambiente (ex: `mysql:latest`)  
- **Container**: instância em execução  
- **Volume**: persistência  
- **Registry**: repositório de imagens  



# 4. Testar instalação do Docker

```bash
docker --version
```

Se aparecer a versão, está funcionando.


# 5. Preparando o Ambiente MySQL com Docker

## 5.1. Baixar imagem do MySQL

```bash
docker pull mysql:latest
```

## 5.2. Criar volume persistente

```bash
docker volume create mini-curso-sql-dados
```

## 5.3. Criar e rodar container MySQL

```bash
docker run -d ^
  --name mini-curso-sql ^
  -e MYSQL_ROOT_PASSWORD=sql ^
  -p 3306:3306 ^
  -v mini-curso-sql-dados:/var/lib/mysql ^
  mysql:latest
```

Ou em uma linha:

```bash
docker run -d --name mini-curso-sql -e MYSQL_ROOT_PASSWORD=sql -p 3306:3306 -v mini-curso-sql-dados:/var/lib/mysql mysql:latest
```

### Explicação das flags

| Flag | Função |
|------|--------|
| -d | Modo background |
| --name | Nome do container |
| -e MYSQL_ROOT_PASSWORD | Senha do root |
| -p | Mapeamento de portas |
| -v | Persistência dos dados |
| mysql:latest | Imagem usada |

## 5.4. Verificar container

```bash
docker ps
```



# 6. A Instância do Banco

O MySQL agora está disponível em:

```
Host: 127.0.0.1
Porta: 3306
Usuário: root
Senha: sql
```



# 7. Configurando o VS Code

## 7.1. Instalar extensão MySQL (Weijan Chen)

1. Abrir VS Code  
2. Ir em Extensões  
3. Buscar por: **MySQL**  
4. Instalar a do autor *Weijan Chen*  



## 7.2. Criar sessão de conexão

| Campo | Valor |
|-------|--------|
| Name | minicurso-sql |
| Host | 127.0.0.1 |
| Port | 3306 |
| User | root |
| Password | sql |
| Database | (vazio) |



# 8. Criando o Banco de Dados

## 8.1. Abrir nova Query

VS Code → botão direito → **New Query**

## 8.2. Criar banco

```sql
CREATE DATABASE minicurso_sql
  DEFAULT CHARACTER SET utf8mb4;
```

Selecionar banco:

```sql
USE minicurso_sql;
```



# 9. Linguagem DDL

A DDL define estruturas no banco.

## Comandos principais

### CREATE  
Cria objetos.

### ALTER  
Modifica tabelas existentes.

### DROP  
Remove objetos.



# 10. Criando as Tabelas

## 10.1. Tabela `marca`

```sql
USE minicurso_sql;

CREATE TABLE marca (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(100) NOT NULL,
  site VARCHAR(255),
  telefone VARCHAR(20)
) ENGINE = InnoDB;
```



## 10.2. Tabela `produtos`

```sql
USE minicurso_sql;

CREATE TABLE produtos (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  fkid_marca INT UNSIGNED NOT NULL,
  nome VARCHAR(100) NOT NULL,
  preco DECIMAL(10, 2) NOT NULL,
  estoque INT NOT NULL DEFAULT 0,
  CONSTRAINT fk_produtos_marca
    FOREIGN KEY (fkid_marca)
    REFERENCES marca(id)
    ON UPDATE CASCADE
    ON DELETE RESTRICT
) ENGINE = InnoDB;
```



# 11. Execução no VS Code

1. Abrir **New Query**
2. Executar:

```sql
USE minicurso_sql;
```

3. Criar tabela `marca`  
4. Atualizar extensão  
5. Criar tabela `produtos`  
6. Atualizar extensão novamente  



# 12. Boas Práticas em SQL

- use nomes minúsculos e sem acentos  
- comandos SQL em MAIÚSCULAS  
- defina PRIMARY KEY sempre  
- utilize FOREIGN KEY  
- comente scripts:

```sql
/* tabela de produtos */
```

- evite DROP sem necessidade  
- crie tabelas uma por vez  
- execute scripts em blocos pequenos  

---

# Conclusão


- MySQL rodando via Docker  
- VS Code conectado ao servidor  
- Banco `minicurso_sql` criado  
- Tabelas `marca` e `produtos` funcionando  
- Base sólida de DDL e boas práticas  



