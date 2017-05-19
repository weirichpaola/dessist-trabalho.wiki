| TS01 - Autenticação  |                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       |  Autenticação de Corretor                                                                                                                                                    |
| Caso de Uso testado: |RF011                                                                                                                                 |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema.  Verifica se o usuário cadastrado entra no sistema e o não cadastrado não acessa. |
| Pré-Condições:       | Esta cadastrado no sistema como corretor.  |                                                                                                          | Pós-Condições:       | Corretor acessa tela principal que é apresentada.  |                                                                                                      |
| Resultado:           |     Passou                 |                                                                                                                                    

| Setup de Teste                           | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Usuário   | Usuário na caixa de usuário ao pressionar Tab o campo é trocado para campo de senha. | X |   |
| Digitar Senha e pressionar enter ou clicar no botão "Login" | Página principal do corretor aparece página com segurados.                | X |   |
__________________________________________________________________________________________________________________________

| TS02 - Autenticação  |                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | Autenticação de Segurado|
| Caso de Uso testado: | RF012  |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema.  Verifica se o usuário cadastrado entra no sistema e o não cadastrado não acessa. |
| Pré-Condições:       | Esta cadastrado no sistema como segurado.  |                                                                                                          | Pós-Condições:       | Segurado acessa tela principal que é apresentada.  |                                                                                                      |
| Resultado:           |     Passou                 |                                                                                                                                    

| Setup de Teste                           | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Usuário   | Usuário na caixa de usuário ao pressionar Tab o campo é trocado para campo de senha. | X |   |
| Digitar Senha e pressionar enter ou clicar no botão "Login" | Página principal do segurado (vazia) aparece página com segurados.                | X |   |
__________________________________________________________________________________________________________________________

| TS03 - Criação Segurado|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | RF001                                                                                                                                                    |
| Caso de Uso testado: | Criar Segurado                                                                                                                                 |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema. Criação de um segurado não existente. Cadastro deve ser concluído com sucesso |
| Pré-Condições:       | Não cadastrado no sistema.  |                                                                                                          | Pós-Condições:       | Possuir conta no sistema e aparecer na lista de segurados de um corretor.  |                                                                                                      |
| Resultado:           |                     |                                                                                                                                    

| Setup de Teste                           | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Dados   | Corretor deve preencher nome, email, telefone e bônus do segurado |  |   |
| Cadastrar | Cadastrar segurado e voltar para página principal do sistema| |   |
__________________________________________________________________________________________________________________________