# Documento de Visão
## Posicionamento

### Problema
Atualmente, grande parte dos sistemas de gerenciamento de corretoras de seguro, são sistemas locais que podem se acessados somente dentro do escritório em uma máquina com o software de gerenciamento instalado. Assim, o sistema não possui possibilidade de acesso via internet, além disso, os dados podem ser perdidos em caso de problemas técnicos na máquina.

**Afetados**: Empresas que atuam como corretoras de seguro
Impacto: O principal impacto é a necessidade do corretor de seguros de ir até o escritório em horários não comercias quando os clientes necessitam saber informações sobre seu seguros, por exemplo em caso de sinistro. Outro impacto é perda de todos os dados da empresa no caso problemas no equipamento.

**Possível Solução**: A criação de um serviço Web que exponha APIs as quais permitam que os dados serem acessados de aplicações Web ou móveis de forma rápida e segura. Esse sistema também proporciona interação com o cliente podendo ser requisitadas cotações e acompanhamento do seu seguro. 

### Posicionamento do Produto

**Para**: Corretoras de Seguros

**Que**: Necessitam de agilidade e segurança na consulta e gerenciamento de suas informação. E que desejam um novo método de interação com o cliente.

**Categoria**: Software de produtividade

**Diferente**: SAFE gerenciamento

**Nosso produto**: Permite o acesso via navegador de internet aos dados, segurança na persistência dos dados e interação com o cliente.

## Descrições dos _Stakeholders_

### Resumo dos _Stakeholders_
1. Corretor de Seguros
* Acessar e gerenciar os dados cadastrais e de seguros dos clientes
* Acessar as requisições de cotação de seguro enviadas por atuais ou novos clientes
* Consultar dados de faturamento relacionados as comissões dos seguros

2. Cliente
* Criar e enviar requisições de cotação
* Consultar situação dos seguros vigentes e cotações

### Ambiente do Usuário

O acesso ao sistema ocorrerá inicialmente somente através de navegadores de internet em computadores ou dispositivos móveis. No futuro pode ser desenvolvidos aplicativos específicos para plataformas.

Corretores de seguro normalmente irão utilizar o sistema em desktops para realizar a manutenção dos dados dos clientes. Esporadicamente corretores podem precisar acessar o site pelo celular com o objetivo de obter informações rapidamente.

## Descrição do Produto

### Necessidades e Funcionalidades
|Código| Necessidade                | Prioridade | Funcionalidade | Entrega |
|---|----------------------------|:----------:|-----------------|--------:|
|001| Gerenciar clientes         | Alta       | CRUD de clientes | marco 2 |
|002| Gerenciar seguros          | Alta       | CRUD de seguros por cliente | marco 2 |
|003| Alerta vencimento          | Média      | Alerta para o corretor sobre vencimento de seguros e CNHs| marco 3 |
|004| Autenticação de corretores | Alta       | Autenticar como corretor em página de login única | marco 2         |
|005| Autenticação de clientes  | Alta       | Autenticar como cliente em página de login única | marco 2 |
|006| Envio de cotação          | Média      | Formulário para envio de cotação | marco 3 |
|007| Acompanhamento de seguros vigentes      | Alta       |  Tela para visualização de seguros do segurado | marco 3 |
|008| Acompanhamento de cotações em progresso | Alta       | Tela para visualização de cotações em progresso | marco 3 |
|009| Emails automaticos         | Baixa      | Envio automatico de emails sobre vencimentos de seguro e CNH | após marco 3 |
|010| Email de contato | Média| Formulário para contato via email | marco 3 |
|011| Chat de contato            | Baixa | Chat na página para contato direto com a empresa | após marco 3 |

## Outros Requisitos
|Código| Requisito                                | Prioridade | Entrega |
|------|------------------------------------------|:----------:|--------:|
|001   | Sistema Web                              | Alta       | marco 2 |
|002   | Deployment em servidores da Heroku       | Alta       | marco 2 |
|003   | APIs JSON REST para acesso aos recursos  | Alta       | marco 3 |