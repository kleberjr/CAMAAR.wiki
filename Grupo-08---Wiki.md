## Informações gerais

Este grupo ficou responsável por trabalhar na epic #33 - Cadastrar usuários no sistema. Os integrantes são:

- Kleber Rodrigues da Costa Júnior | 200053680
- Ruan Alves Petrus Leite | 211010459
- Robert Santos Vieira | 180077911
- Filipe de Sousa Fernandes | 202065879

## Papéis
- **Product Owner**: Caio
- **Scrum Master**: Kleber

## Funcionalidades a serem desenvolvidas
### Redefinição de senha e cadastro
- **Regras de negócio**: 
	- O link para redefinição de senha deve ser enviado automaticamente ao usuário.
	- O usuário só será cadastrado de fato após ter clicado no link e redefinido a senha.
	- O link deve ser válido por apenas um período.
	- O usuário deve receber confirmações visuais na interface indicando que sua senha foi redefinida. 
- **Responsáveis**: Kleber e Ruan
### Login e autenticação
- **Regras de negócio**:
	- O usuário não pode logar caso não tenha suas credenciais corretas.
	- O usuário deve receber avisos na interface caso suas credenciais estejam incorretas.
	- A autenticação deve gerar um JWT válido, que será armazenado no browser e enviado nas requests subsequentes
- **Responsáveis**: Robert e Filipe

**OBS**: Os responsáveis podem mudar de features conforme as necessidades de adaptação ao longo do projeto. Todos ajudam um pouco em cada parte.

## Política de branching utilizada
Utilizaremos um branch model semelhante ao Git Flow: a branch 'sprint-1' será a branch principal. A partir dela criaremos novas branchs conforme a necessidade. No final, tudo será mergeado na branch 'sprint-1', que será mandada junto com o Pull Request ao repositório original.

Para correção de bugs, a nomeação será: `bug/<nome_do_bug>`

Para implementação de features ou algo novo: `feat/<nome_da_feature>`
