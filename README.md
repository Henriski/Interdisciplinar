# Sistema de Gestão para Clínica Odontológica

Aplicação web para gestão de uma clínica odontológica: pacientes, agenda de consultas, tratamentos em etapas, orçamentos, pagamentos e relatórios. Projeto de extensão da Fatec São José do Rio Preto.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | Java 17, Spring Boot 3.2.3, Spring Web, Spring Security, Spring Data JPA (Hibernate), Bean Validation, Actuator |
| Banco de dados | SQL Server (JDBC `mssql-jdbc`) |
| Front-end | Página única em HTML/CSS/JS (`src/main/resources/static/index.html`) |
| PDF | Apache PDFBox 2.0.30 |
| Build | Maven |

## Funcionalidades

- Cadastro de pacientes, profissionais, secretárias, procedimentos e usuários, com controle de acesso por papel (ADMIN, SECRETARIA, PROFISSIONAL).
- Agendamento, realização e cancelamento de consultas, com registro de quem agendou.
- Tratamentos divididos em etapas ordenáveis, que podem ser concluídas, reabertas, pausadas e retomadas.
- Orçamentos com vários procedimentos (relação N x N), aprovação e pagamentos parciais.
- Anexos (arquivos de até 10 MB) vinculados às entidades.
- Geração de PDFs.
- Relatórios com cartões de resumo, filtro, exportação em CSV e impressão.
- Auditoria das consultas feita por trigger no banco.

## Pré-requisitos

- JDK 17 ou superior
- Maven 3.8+
- SQL Server (a edição Express serve), com login SQL e TCP/IP habilitados na porta 1433

## Como executar

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   cd <pasta-do-projeto>
   ```
2. Crie o banco executando `database/00_criar_banco.sql` no SSMS (ou `CREATE DATABASE clinica_db;`).
3. Configure o acesso ao SQL Server. Por padrão a aplicação usa `sa` / `dba`. Para mudar, defina as variáveis de ambiente `DB_USER` e `DB_PASSWORD` ou edite `src/main/resources/application.properties`.
4. Inicie a aplicação:
   ```bash
   mvn spring-boot:run
   ```
5. Acesse <http://localhost:8080>.

Na inicialização, nesta ordem:

1. O Hibernate cria ou atualiza as tabelas (`ddl-auto=update`).
2. O `DbObjetosInstaller` executa `src/main/resources/db/objetos_banco.sql` e instala procedures, views, triggers e functions. O script é idempotente.
3. O `DataInitializer` cria os status, os procedimentos básicos e o usuário administrador.

Para carregar dados de teste, execute `database/02_dados_teste.sql` depois da primeira inicialização.

### Configuração

| Propriedade / variável | Padrão | Descrição |
|---|---|---|
| `DB_USER` | `sa` | Usuário do SQL Server |
| `DB_PASSWORD` | `dba` | Senha do SQL Server |
| `spring.datasource.url` | `jdbc:sqlserver://localhost:1433;databaseName=clinica_db;...` | String de conexão |
| `app.validacao.cpf-ativa` | `true` | Ativa a validação de CPF |

O `.vscode/launch.json` lê variáveis de um arquivo `.env` na raiz do projeto, que não deve ser versionado.

## Usuários e permissões

| Login | Senha | Papel | Origem |
|---|---|---|---|
| `admin` | `admin123` | ADMIN | Criado pela aplicação |
| `secretaria` | `secretaria123` | SECRETARIA | `02_dados_teste.sql` |
| `dentista` | `dentista123` | PROFISSIONAL | `02_dados_teste.sql` |

Essas credenciais são para desenvolvimento. Troque as senhas antes de usar em qualquer ambiente real.

| Recurso | ADMIN | SECRETARIA | PROFISSIONAL |
|---|:-:|:-:|:-:|
| Equipe (usuários e cadastro da secretária), procedimentos, profissionais (cadastro) | ✔ | — | — |
| Pacientes (cadastro e edição) | ✔ | ✔ | consulta |
| Agendar, finalizar, cancelar, próximos passos | ✔ | ✔ | ✔ |
| Editar ou excluir agendamento | ✔ | ✔ | — |
| Orçamentos (criar, editar, aprovar, cancelar) | ✔ | ✔ | ✔ |
| Lançar e remover pagamentos | ✔ | ✔ | — |
| Relatórios: agenda e histórico dos pacientes | ✔ | ✔ | ✔ |
| Relatório de inadimplência | ✔ | ✔ | — |
| Faturamento, procedimentos orçados, auditoria | ✔ | — | — |

Na tela de login:

- **Cadastre-se** cria um usuário inativo com papel SECRETARIA. Um administrador ativa o usuário na tela Equipe e completa CPF, e-mail e cargo.
- **Esqueci minha senha** mostra a dica de senha cadastrada.

Qualquer usuário altera o próprio nome, dica e senha em **Meu perfil**.

## Equipe, usuários e secretárias

O cadastro da equipe é feito na tela **Equipe** (menu Administração). Cada membro tem um acesso (login, senha e papel):

- **Profissional:** o acesso é ligado a um profissional já cadastrado na tela Profissionais.
- **Secretária:** ao salvar, o sistema cria o cadastro da pessoa (CPF, e-mail, telefone, cargo) e o liga ao acesso (`usuario.secretaria_id`). A consulta agendada guarda quem agendou (`consulta.secretaria_id`).
- **Administrador:** apenas o acesso.

## Relatórios

Menu Gestão → Relatórios. Os dados vêm de views e functions do banco.

| Relatório | Quem acessa |
|---|---|
| Agenda do profissional, histórico dos pacientes | Todos |
| Inadimplência | ADMIN, SECRETARIA |
| Faturamento, procedimentos orçados, auditoria | ADMIN |

## Banco de dados

**Tabelas:** `pessoa`, `paciente`, `profissional`, `secretaria`, `usuario`, `status`, `procedimento`, `procedimento_etapa_padrao`, `consulta`, `tratamento`, `etapa`, `orcamento`, `orcamento_procedimento`, `pagamento`, `anexo` e `log_consulta` (esta última criada por `objetos_banco.sql`).

**Relacionamento N x N:** `orcamento` ↔ `procedimento`, pela tabela associativa `orcamento_procedimento` (quantidade e valor unitário).

**Procedures** (chamadas pelo Java em `BancoService`):

- `sp_AgendarConsulta`
- `sp_AprovarOrcamento`
- `sp_RegistrarPagamento`

**Views** (usadas nos relatórios):

- `vw_FaturamentoProfissional`
- `vw_Inadimplencia`
- `vw_HistoricoPaciente`
- `vw_ProcedimentosOrcados`

**Functions:**

- `fn_SaldoOrcamento` (escalar)
- `fn_AgendaProfissional` (tabela inline)
- `fn_ResumoFinanceiroPaciente` (tabela com várias instruções)

**Triggers:**

- `trg_pagamento_sincroniza_orcamento`
- `trg_consulta_auditoria` (grava em `log_consulta`)
- `trg_orcamento_procedimento_total`

### Scripts em `database/`

| Arquivo | Finalidade |
|---|---|
| `00_criar_banco.sql` | Cria o banco `clinica_db` |
| `01_criar_tabelas.sql` | Cria as tabelas manualmente (opcional; o Hibernate já cria). Útil para gerar o diagrama no SSMS ou recriar a estrutura em outro servidor |
| `objetos_banco.sql` | Procedures, views, triggers e functions. É a mesma cópia de `src/main/resources/db/objetos_banco.sql`, que é a instalada pela aplicação |
| `02_dados_teste.sql` | Dados de teste |
| `03_backup_restore.sql` | Backup, verificação e restauração (ajuste o caminho do arquivo `.bak` e execute cada bloco separadamente) |
| `04_demonstracao.sql` | Consultas que demonstram views, functions, procedures e triggers |

## API

A API REST fica sob `/api`. Autenticação por sessão (form login em `/api/auth/login`). Grupos de rotas:

| Prefixo | Conteúdo |
|---|---|
| `/api/auth` | Login, logout, cadastro, lembrete de senha, perfil |
| `/api/usuarios`, `/api/secretarias` | Equipe (ADMIN) |
| `/api/pacientes`, `/api/profissionais`, `/api/procedimentos` | Cadastros |
| `/api/consultas` | Agenda |
| `/api/tratamentos` | Tratamentos e etapas |
| `/api/orcamentos` | Orçamentos e pagamentos |
| `/api/anexos` | Upload e download de arquivos |
| `/api/relatorios`, `/api/banco` | Relatórios e consultas às views/functions |
| `/api/config` | Configuração do front-end |

## Estrutura do projeto

```
database/                  scripts SQL
src/main/java/com/odontologia/reishtatter
  config/                  segurança, usuário e inicialização de dados
  controllers/             API REST
  database/                BancoService (procedures, views, functions) e instalador do script SQL
  entities/                entidades JPA
  repositories/            Spring Data JPA
  pdf/                     geração de PDFs
src/main/resources
  db/objetos_banco.sql     procedures, views, triggers e functions
  static/index.html        front-end
  application.properties   configuração
```
