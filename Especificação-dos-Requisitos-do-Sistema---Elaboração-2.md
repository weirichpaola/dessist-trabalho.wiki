# Especificação dos Requisitos do Sistema

## Requisitos Funcionais

### RF001 - Criar cliente (Entregue)
O corretor deve ter a possibilidade adicionar um novo cliente no sistema.

### RF002 - Visualizar cliente (Entregue)
O corretor deve ter a possibilidade de visualizar os dados de um cliente.

### RF003 - Buscar cliente
O corretor deve ter a possibilidade buscar um cliente por CPF, CNH e nome.

### RF004 - Remover cliente
O corretor deve ter a possibilidade de remover um cliente.

### RF005 - Atualizar cliente
O corretor deve ter a possibilidade de atualizar os dados cadastrais de um cliente.

### RF006 - Criar seguro (Entregue)
O corretor deve ter a possibilidade adicionar um seguro a um cliente.

### RF007 - Visualizar seguro
O corretor deve ter a possibilidade de visualizar os seguros ativos e inativos de um cliente.

### RF008 - Desativar seguro
O corretor deve ter a possibilidade de desativar o seguro de um cliente.

### RF009 - Atualizar seguros
O corretor deve ter a possibilidade de atualizar os dados de um seguro de um cliente.

### RF010 - Alerta de vencimento
O sistema deve alertar o corretor e o segurado sobre o vencimento do seguro e da CNH.

### RF011 - Autenticação do corretor (Entregue)
O corretor deve fazer login no sistema e ser identificado como tal.

### RF012 - Autenticação do segurado (Entregue)
O segurado deve fazer login no sistema e ser identificado como tal.

### RF013 - Envio de cotação
O cliente pode enviar um pedido de cotação de seguro para a corretora.

### RF014 - Analise cotação
O corretor e o cliente devem visualizar status e dados de um pedido de cotação e responder. 

### RF015 - Visualizar seguros
O segurado pode visualizar os seguros contratados com a corretora.

### RF016 - Email de contato
O cliente pode enviar uma mensagem de contato para a empresa através do site.

### RF017 - Email de automatico
O sistema deve enviar um email para o cliente avisando do vencimento do seguro e da CNH.

### RF018 - Chat para contato
O cliente pode contatar a empresa através do chat disponível na página.

### RF019 - Backup e Restauração do banco de dados
O corretor de seguros deve poder realizar backup dos dados presentes no banco de dados e restaurar esses dados
futuramente

## Requisitos não funcionais

### RNF001 - Sistema web
O sistema deve ser acessível via navegadores de internet.

### RNF002 - Acesso a recursos
O sistema deve disponibilizar o acesso aos recursos através de APIs JSON REST.

### RNF003 - Segurança### RF019 - Backup e Restauração do banco de dados
O corretor de seguros deve poder realizar backup dos dados presentes no banco de dados e restaurar esses dados
futuramente
O sistema deverá possuir níveis de segurança, configurados através de usuários e perfis.

### RNF004 - Arquitetura
O sistema deve ser dividido em camadas para desacoplamento de responsabilidades.

### RNF005 - Implementação
O sistema deve ser desenvolvido em Java e utilizando um banco de dados relacional.

### RNF006 - Qualidade
O sistema deve ser possuir testes unitários cobrindo, no mínimo, os requisitos mais importantes.

## Regras de Negócio
Não foram identificadas regras específicas do negócio

## Restrições do sistema
 - O sistema pode ser acessado somente por clientes que adquirirem o produto
 - O sistema pode ser acessado somente através de navegadores de Internet

## Interface com outros sistema
Não foram identificadas interfaces com outros sistemas