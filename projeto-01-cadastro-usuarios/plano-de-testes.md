# Plano de Testes — Cadastro de Usuários

**Projeto:** Sistema de Cadastro de Usuários  
**Documento:** Plano de Testes  
**Versão:** 1.0  
**Responsável:** Poliana Duran  
**Status:** Em elaboração

## 1. Objetivo

Definir a estratégia de testes para validar a funcionalidade de cadastro de usuários, garantindo que os campos obrigatórios, as validações de dados e as regras de negócio funcionem conforme os requisitos estabelecidos.

## 2. Escopo dos testes

Serão testados:

- Preenchimento correto dos campos.
- Validação de campos obrigatórios.
- Validação do formato do e-mail.
- Validação do tamanho mínimo da senha.
- Comparação entre senha e confirmação de senha.
- Cadastro realizado com sucesso.
- Exibição da mensagem de confirmação.

## 3. Fora do escopo

- Testes de desempenho e carga.
- Testes de segurança aprofundados.
- Testes de integração com serviços externos.
- Testes de recuperação de senha.
- Testes de login e autenticação.

## 4. Estratégia de testes

- Testes funcionais.
- Testes negativos.
- Testes de validação.
- Testes de regressão.

## 5. Requisitos contemplados

- RF001 — Nome obrigatório.
- RF002 — E-mail com formato válido.
- RF003 — Senha com mínimo de 8 caracteres.
- RF004 — Confirmação de senha igual à senha.
- RF005 — Todos os campos obrigatórios.
- RF006 — Mensagem de confirmação após cadastro.

## 6. Ambiente de testes

- Ambiente: Homologação (previsto).
- Aplicação: Sistema de Cadastro de Usuários.
- Dispositivo: Computador.
- Navegador: Google Chrome.
- Dados: Dados fictícios.

## 7. Critérios de entrada

- Funcionalidade disponível para testes.
- Requisitos documentados.
- Ambiente acessível.
- Dados de teste preparados.

## 8. Critérios de saída

- Todos os casos de teste executados.
- Resultados documentados.
- Bugs registrados.
- Defeitos relevantes corrigidos e retestados ou formalmente avaliados.
- Resultados finais documentados.

## 9. Casos de teste

- CT001 — Cadastro com dados válidos.
- CT002 — E-mail inválido.
- CT003 — Senha com 7 caracteres.
- CT004 — Senhas diferentes.
- CT005 — Nome não preenchido.
- CT006 — Senha com exatamente 8 caracteres.
- CT007 — Senha com 9 caracteres.
- CT008 — E-mail não preenchido.
- CT009 — Confirmação de senha não preenchida.
- CT010 — Todos os campos vazios.

## 10. Riscos identificados

- Falhas nas validações dos campos.
- Permissão de cadastro com dados inválidos.
- Ausência de mensagens de erro.
- Falha no cadastro com dados válidos.
- Problemas após alterações na funcionalidade.

## 11. Entregáveis

- Plano de testes.
- Casos de teste.
- Relatórios de bugs.
- Evidências dos testes.
- Relatório de resultados.

## 12. Considerações finais

Este plano tem como finalidade verificar a qualidade da funcionalidade de cadastro de usuários, identificando falhas e garantindo que os requisitos estabelecidos sejam atendidos.
