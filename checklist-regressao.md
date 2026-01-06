Checklist de Regressão – Aplicação Web

Objetivo:
Garantir que funcionalidades críticas continuem funcionando após alterações no sistema.

=================================

1. Autenticação
- Login com usuário válido
- Bloqueio de login com credenciais inválidas
- Logout invalida a sessão corretamente

2. Cadastro de Usuário
- Validação de campos obrigatórios
- Cadastro com dados válidos
- Mensagens de erro para dados inválidos

3. Recuperação de Senha
- Envio de solicitação com e-mail válido
- Bloqueio para e-mails não cadastrados
- Redefinição de senha com sucesso

4. Navegação
- Acesso às páginas principais
- Bloqueio de páginas restritas sem login
- Redirecionamentos corretos

5. Regras Críticas
- Dados não devem ser perdidos após atualização
- Sessão do usuário deve permanecer estável
