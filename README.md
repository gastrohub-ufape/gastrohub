# GastroHub

Plataforma Colaborativa de Receitas Culinárias — Projeto de Engenharia de Software I (UFAPE 2026.2).

## Sobre o Projeto

O **GastroHub** é uma plataforma colaborativa de receitas culinárias que permite aos usuários compartilhar receitas, organizar suas experiências na cozinha e descobrir novas possibilidades de preparo de alimentos.

## Funcionalidades Previstas

- Cadastro e gerenciamento de usuários;
- Publicação de receitas com ingredientes, quantidades, modo de preparo e imagens;
- Classificação de receitas por categorias e restrições alimentares;
- Pesquisa de receitas por ingredientes disponíveis;
- Ajuste automático das quantidades dos ingredientes conforme o rendimento da receita (ex.: padrão, metade ou 1/3);
- Criação de coleções pessoais de receitas;
- Avaliações e comentários em receitas;
- Planejamento de cardápios semanais;
- Geração de listas de compras a partir das receitas selecionadas.

## Tecnologias

O sistema segue arquitetura cliente-servidor com comunicação via **API REST**.

### Frontend (`/frontend`)
- Angular 19
- TypeScript
- Node.js e npm

### Backend (`/backend`)
- Java 21
- Spring Boot 4.2
- Maven

### Ferramentas e Gerência
- Git e GitHub (fluxo com *forks* e *pull requests*)
- GitHub Projects (Quadro Scrum)

## Estrutura do Repositório

```text
gastrohub/
├── frontend/
│   ├── src/
│   ├── angular.json
│   └── package.json
│
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── mvnw
│
└── README.md
```

## Como Executar o Projeto

### Frontend — Angular

**Pré-requisitos:** Node.js (LTS) e npm.

Entre no diretório do frontend:
```bash
cd frontend
```

Instale as dependências:
```bash
npm install
```

Execute a aplicação:
```bash
npx ng serve
```

Acesse no navegador: `http://localhost:4200/`

### Backend — Spring Boot

**Pré-requisito:** Java JDK 21+.

Entre no diretório do backend:
```bash
cd backend
```

No Linux ou macOS, execute:
```bash
./mvnw spring-boot:run
```

No Windows, execute:
```powershell
.\mvnw.cmd spring-boot:run
```

*(Alternativamente, execute o método `main()` da classe `BackendApplication` diretamente pela sua IDE.)*

## Equipe

| Integrante | GitHub |
| :--- | :--- |
| Erik Nascimento da Silva | [@1ErikNS](https://github.com/1ErikNS) |
| Ícaro de Souza Alves | [@Biroeto](https://github.com/Biroeto) |
| Katheleen Eduarda dos Santos Cruz | [@KATHeleen268](https://github.com/KATHeleen268) |
| Kauã Vinicius dos Santos Barbosa | [@KauaVDSB](https://github.com/KauaVDSB) |
| Pedro Vitor Casé Cavalcante | [@pedrocase-code](https://github.com/pedrocase-code) |

## Gerenciamento do Projeto

O desenvolvimento é organizado em um **Quadro Scrum** no GitHub Projects, utilizando o template *Iterative Development*:

- **Quadro Scrum:** https://github.com/orgs/gastrohub-ufape/projects/1

## Fluxo de Contribuição

Nenhuma alteração deve ser enviada diretamente para a branch `main` do Repositório Principal (RP):
1. Sincronize a `main` do seu *fork* com o repositório principal (`upstream`);
2. Crie uma *branch* dedicada no seu *fork* (ex.: `feat/nome-da-tarefa`, `docs/readme`);
3. Faça *commits* atômicos e descritivos seguindo *Conventional Commits* e envie (`git push`) ao seu *fork*;
4. Abra um **Pull Request** para `gastrohub-ufape/gastrohub:main` e aguarde pelo menos **1 revisão aprovada** antes do *merge*.

## Informações Acadêmicas

- **Instituição:** Universidade Federal do Agreste de Pernambuco (UFAPE)
- **Curso:** Bacharelado em Ciência da Computação (BCC)
- **Disciplina:** Engenharia de Software I (`2026.2`)
- **Docente / Product Owner:** Profa. Thaís Alves Burity Rocha ([@taburity](https://github.com/taburity))
- **Monitoria:** Ellen Maria ([@ellenmariadev](https://github.com/ellenmariadev)), Heloisa Montebelo ([@Heloisamsk](https://github.com/Heloisamsk)), Jonathan Braga ([@jonathanbraga47](https://github.com/jonathanbraga47)) e Matheus Leal ([@josematheusleal](https://github.com/josematheusleal))
- **Avaliação:** Segunda VA
