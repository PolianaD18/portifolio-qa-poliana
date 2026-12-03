# Relatórios de Bugs — Cadastro de Usuários

**Projeto:** Sistema de Cadastro de Usuários  
**Responsável:** Poliana Duran  
**Versão:** 1.0

## BUG-001 — Cadastro permitido com senha inferior a 8 caracteres

**Descrição:** O sistema permite cadastrar usuários utilizando senhas com apenas 5 caracteres.

**Pré-condição:** Acessar a tela de cadastro.

**Passos para reprodução:**
1. Acessar a tela de cadastro.
2. Preencher os campos obrigatórios com dados válidos.
3. Informar uma senha com apenas 5 caracteres.
4. Confirmar a senha.
5. Clicar em cadastrar.

**Resultado esperado:** O sistema deve impedir o cadastro e informar que a senha deve possuir no mínimo 8 caracteres.

**Resultado obtido:** O sistema permite realizar o cadastro com uma senha inferior ao mínimo estabelecido.

**Classificação:** Bug confirmado.

**Severidade:** Alta.

**Status inicial:** Aberto.

**Reteste:** Após a correção, o cenário foi executado novamente e apresentou o comportamento esperado.

**Status final:** Fechado.

---

## BUG-002 — Validação de e-mail inválido

**Descrição:** O sistema permite prosseguir com o cadastro utilizando um endereço de e-mail em formato inválido.

**Pré-condição:** Acessar a tela de cadastro.

**Passos para reprodução:**
1. Preencher o nome com dados válidos.
2. Informar um e-mail inválido.
3. Preencher a senha corretamente.
4. Confirmar a senha.
5. Clicar em cadastrar.

**Resultado esperado:** O sistema deve impedir o cadastro e apresentar uma mensagem informando que o e-mail é inválido.

**Resultado obtido:** O sistema permite prosseguir com o cadastro utilizando um e-mail inválido.

**Classificação:** Bug confirmado.

**Severidade:** Alta (a confirmar conforme o impacto e as regras do sistema).

**Status:** Aberto — aguardando correção e reteste.

---

## Observações

Os defeitos documentados representam cenários utilizados para demonstrar a elaboração de relatórios de bugs em um projeto de portfólio.

Os resultados e status devem ser atualizados conforme a execução dos testes e a validação das correções.
