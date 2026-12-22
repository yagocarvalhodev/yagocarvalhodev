<img src="banner.svg" alt="Yago Carvalho, estudante de Ciência da Computação" width="100%">

Curso Ciência da Computação no UNIPÊ, em João Pessoa, e trabalho com e-commerce. Também coordeno os coroinhas da minha paróquia, e foi daí que nasceu o meu projeto principal.

## Servus

Montar a escala de coroinhas à mão é um quebra-cabeça: cada pessoa pode em dias diferentes, cada missa pede funções diferentes, e a divisão precisa ser justa. O Servus sugere a escala do mês inteiro e explica cada escolha. Quem revisa e publica é sempre a coordenação.

| | O que o sistema faz |
|---|---|
| **Escala** | Gera o mês respeitando as regras e depois troca pessoas para deixar a divisão mais justa |
| **Calendário** | Traz nome, grau e cor litúrgica de cada missa |
| **Regras** | A coordenação edita na tela, sem mexer no código |
| **Acólitos** | Entram com o Google e informam a disponibilidade do mês |
| **Coordenação** | Faz a chamada, tira relatórios em planilha e PDF e envia avisos por e-mail |

### Decisões do projeto

- **Regra é dado, não `if`.** Cada paróquia tem as suas regras no banco.
- **O motor é separado do resto.** Ele não depende do banco nem das telas, por isso dá para testá-lo sozinho.
- **Cada paróquia só vê os próprios dados.** Toda consulta filtra pela paróquia.

**Feito com** TypeScript, React, Fastify, Prisma, PostgreSQL e Vitest.

O código é privado. Posso mostrar o sistema funcionando com dados fictícios: é só me chamar.

## Como eu trabalho

Vejo a IA como um facilitador: ela acelera o que é repetitivo e me ajuda a chegar mais rápido a uma primeira versão. Quem responde pelo código sou eu. Por isso escrevo os requisitos e as regras antes, reviso o que ela gera, corrijo os erros e procuro entender cada parte.

É assim que vou aprendendo. Hoje meu foco de estudo é banco de dados e segurança.

**Contato:** [LinkedIn](https://www.linkedin.com/in/yago-carvalho-7814742b6/)
