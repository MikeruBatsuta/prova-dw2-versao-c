# Respostas — Prova Prática Individual de DW2 — Versão C

Nome: Michel Batista da Silva
RA:

## R1 (Item 10)

Status da página  /  : 302 (redirecionamento para /login)

Status da API  /api/oficinas  : 401

 A página inicial é do tipo "página": o Blueprint de páginas, sem login, redireciona o navegador para a tela de entrada, que um humano consegue usar. A API responde "dados", e quem a consome não consegue seguir uma tela de login, então ela recusa com 401 e um JSON de erro.
 

## R2 (Item 11)

Status observado: 405

 Estando logado, a autenticação passou, mas a rota /api/oficinas só aceita GET, o método PUT não é permitido nela, então o servidor responde 405.
