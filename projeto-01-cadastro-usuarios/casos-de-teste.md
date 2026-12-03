# Casos de Teste — Cadastro de Usuários

**Projeto:** Sistema de Cadastro de Usuários  
**Responsável:** Poliana Duran  
**Versão:** 1.0

## Objetivo

Documentar os cenários de teste utilizados para validar a funcionalidade de cadastro de usuários.

## CT001 — Cadastro com dados válidos

**Objetivo:** Verificar se o cadastro é realizado corretamente.

**Pré-condição:** Acessar a tela de cadastro.

**Passos:**
1. Informar um nome válido.
2. Informar um e-mail válido.
3. Informar uma senha com pelo menos 8 caracteres.
4. Confirmar a senha.
5. Clicar em cadastrar.

**Resultado esperado:** Cadastro realizado com sucesso e mensagem de confirmação exibida.

## CT002 — E-mail inválido

**Objetivo:** Verificar a validação do formato do e-mail.

**Passos:**
1. Preencher o nome.
2. Informar um e-mail inválido.
3. Preencher a senha corretamente.
4. Confirmar a senha.
5. Clicar em cadastrar.

**Resultado esperado:** Sistema impede o cadastro e apresenta mensagem de e-mail inválido.

## CT003 — Senha com 7 caracteres

**Objetivo:** Verificar o tamanho mínimo da senha.

**Passos:**
1. Preencher todos os campos corretamente.
2. Informar uma senha com 7 caracteres.
3. Confirmar a senha.
4. Clicar em cadastrar.

**Resultado esperado:** Sistema impede o cadastro e informa que a senha deve possuir pelo menos 8 caracteres.

## CT004 — Senhas diferentes

**Objetivo:** Verificar a confirmação de senha.

**Passos:**
1. Preencher nome e e-mail válidos.
2. Informar uma senha válida.
3. Informar uma confirmação diferente da senha.
4. Clicar em cadastrar.

**Resultado esperado:** Sistema impede o cadastro e informa que as senhas não coincidem.

## CT005 — Nome não preenchido

**Objetivo:** Verificar se o nome é obrigatório.

**Passos:**
1. Deixar o campo nome vazio.
2. Preencher os demais campos corretamente.
3. Clicar em cadastrar.

**Resultado esperado:** Sistema impede o cadastro e informa que o nome é obrigatório.

## CT006 — Senha com exatamente 8 caracteres

**Objetivo:** Verificar o limite mínimo permitido.

**Passos:**
1. Preencher todos os campos corretamente.
2. Informar uma senha com exatamente 8 caracteres.
3. Confirmar a senha.
4. Clicar em cadastrar.

**Resultado esperado:** Sistema aceita a senha e permite concluir o cadastro.

## CT007 — Senha com 9 caracteres

**Objetivo:** Verificar a aceitação de senha acima do limite mínimo.

**Passos:**
1. Preencher todos os campos corretamente.
2. Informar uma senha com 9 caracteres.
3. Confirmar a senha.
4. Clicar em cadastrar.

**Resultado esperado:** Sistema aceita a senha e permite concluir o cadastro.

## CT008 — E-mail não preenchido

**Objetivo:** Verificar se o e-mail é obrigatório.

**Passos:**
1. Preencher o nome.
2. Deixar o campo e-mail vazio.
3. Preencher senha e confirmação corretamente.
4. Clicar em cadastrar.

**Resultado esperado:** Sistema impede o cadastro e informa que o e-mail é obrigatório.

## CT009 — Confirmação de senha não preenchida

**Objetivo:** Verificar se a confirmação de senha é obrigatória.

**Passos:**
1. Preencher nome e e-mail válidos.
2. Informar uma senha válida.
3. Deixar a confirmação de senha vazia.
4. Clicar em cadastrar.

**Resultado esperado:** Sistema impede o cadastro e informa que a confirmação de senha é obrigatória.

## CT010 — Todos os campos vazios

**Objetivo:** Verificar a obrigatoriedade de todos os campos.

**Passos:**
1. Acessar a tela de cadastro.
2. Não preencher nenhum campo.
3. Clicar em cadastrar.

**Resultado esperado:** Sistema impede o cadastro e apresenta mensagens indicando os campos obrigatórios.

---

## Observação

Os casos de teste devem ser executados e seus resultados registrados após a disponibilização da aplicação no ambiente de testes.
