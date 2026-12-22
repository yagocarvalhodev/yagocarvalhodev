<img src="banner.svg" alt="Yago Carvalho. Desenvolvimento web para problemas que eu conheço de perto. Ao lado, o calendário de dezembro de 2026 nas cores litúrgicas." width="100%">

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

### Decisões de que mais gosto

- **Regra é dado, não `if`.** Cada paróquia tem as suas regras no banco.
- **O motor é separado do resto.** Ele não depende do banco nem das telas, por isso dá para testá-lo sozinho.
- **Cada paróquia só vê os próprios dados.** Toda consulta filtra pela paróquia.

**Feito com** TypeScript, React, Fastify, Prisma, PostgreSQL e Vitest.

O código é privado. Posso mostrar o sistema funcionando com dados fictícios: é só me chamar.

## Como eu trabalho

Escrevo os requisitos e as regras antes do código. Uso IA para programar, e a minha parte é entender o problema, decidir as regras, testar e revisar. Estudo para depender menos dela, com foco em banco de dados e segurança.

**Contato:** [LinkedIn](https://www.linkedin.com/in/yago-carvalho-7814742b6/)
