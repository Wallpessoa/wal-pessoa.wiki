
# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionado ao projeto Controle de chaves, desenvolvido nas disciplinas de Aps no instituo federal do piauí campus angical.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e Controle de chaves.

# 2. Visão dos Casos de Uso


![Diagrama de caso de uso drawio](https://github.com/Wallpessoa/Montagem/assets/136482188/43f9243f-2a1f-450f-8a7b-67af9a830bae)


# 2.1 Atores de Casos de Uso
| Ator	       | Descrição                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------|
|Usuário       |Alunos e terceirizados                                                                         |
|Servidor      |Docente e técnicos administrativos                                                             |
|vigilante     |O responsável por consultar a posse das chaves                                                 |
#  2.2 Descrições de Casos de Uso
|Caso de Uso                         |Descrição                                                                                      |
|------------------------------------|-----------------------------------------------------------------------------------------------|
|UC01 - Cadastrar posse das chaves   |Cadastrar novo usuário.                                                                        |
|UC02 - Consultar posse das chaves   |Consultar o histórico de usuário.                                                              |
|UC03 - Transferir posse das chaves  |Transferir a chave de usuário.                                                                 |
|UC04 - Solicitar autorização        |Usuário solicita autorização para ter posse das chaves.                                        |          
|UC05 - Autorizar posse das chaves   |Solicitar a posse das chaves.                                                                  |
|UC06 - Retirar posse das chaves     |Realizar a devolução das chaves.                                                               |
|UC07 - Mover chave                  |Informar,editar,atualizar a posse das chaves.                                                  |          
# 3.Visão logica
## 3.1 Classes      
![Diagrama de caso de uso-Página-1-Página-1 drawio](https://github.com/user-attachments/assets/a495ad5f-f06e-4b2b-8aec-8786965e1645)
## 3.2 Colaboração entre classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar dentro do sistema.
### 3.2.1 Cartão CRC 

           
![foto](https://github.com/user-attachments/assets/ba88c432-d63d-43e4-8d89-61e265faa63c)

###  3.2.2 Lógica de responsabilidade

**Classe**: Posse
**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
- Verificar se o usuário existe.
- Criar objeto usuário.
- Verificar se a chave(código) existe.
- Criar objeto chave.
- Verificar se a chave esta disponível.
- Verificar se o usuário te autorização.
- validar usuário com senha.
- Add data de entrega da chave
- Mudar a chave para indisponível.

**Responsabilidade&**: retirar() - retirar posse de uma chave para um usuário.
- Verificar se a chave(código) existe.
- Add data de devolução da chave
- Mudar a chave para disponível.

**Responsabilidade&**: pesquisar() - pesquisar a posse da chave de um usuário.
- Se a chave for informada, Verificar se a chave existe.
- Exibir os dados de Usuário que está com a chave.
- Caso contrario, se um usuário for informado, verificar se esse usuário existe.
- Exibir os dados da Chave que está de posse de usuário.

**Responsabilidade&**: emAberto() - Listar todas as chaves não devolvidas.
- Filtrar as posses que não tem data de devolução registrada.
- Retorna as posses que estão em aberto.


**Responsabilidade&**: notificar() - Gerar notificação para todos usuários que não devolveram as chaves .
- Verificar a posse das chaves em aberto.
- Verificar data de devolução
- Notificar os usuários das posse que esta próximo ou que já venceu a data limite de entrega.


**Responsabilidade&**: transferir() - Transferir a posse de uma chave para outro usuário.
- Exibir lista de posses das chaves .
- Informar data de entrega.
- Mudar posse da chave do antigo usuário para o novo usuário.
- informa novo usuário.

