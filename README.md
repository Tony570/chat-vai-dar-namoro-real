# Chat Vai Dar Namoro Real

Plataforma internacional para adultos (18+) conhecerem pessoas, fazerem amizades e criarem relações.

## Separação de projetos
Este repositório é independente de `angola-life-3d`. Não partilha código nem configuração de publicação com o jogo.

## Stack
- HTML, CSS e JavaScript
- Supabase Auth, PostgreSQL, Storage e Realtime
- GitHub Pages (publicação estática)

## Supabase ligado
- Project ref: `rnhtcndxhkwhkonvpbra`
- Região: `eu-west-1`
- URL: `https://rnhtcndxhkwhkonvpbra.supabase.co`
- O frontend usa apenas a chave publishable. Nunca colocar service_role ou secret keys no repositório.

## Estrutura de dados verificada
Migrações registadas no projeto:
- initial_dating_platform_schema
- matching_and_private_chat_workflows
- privacy_and_function_permissions
- chat_access_hardening_and_profile_media
- enforce_blocks_in_private_chat
- move_chat_rls_helper_to_private_schema

Tabelas existentes: profiles, user_private_details, likes, matches, conversations, conversation_members, messages, blocks e reports. RLS está ativo nas tabelas verificadas.

## Configuração ainda necessária
1. Em Supabase Auth > URL Configuration, definir Site URL e Redirect URLs para o endereço público final.
2. Configurar o provider Google no Supabase. Redirect URI OAuth: `https://rnhtcndxhkwhkonvpbra.supabase.co/auth/v1/callback`.
3. Rever o aviso de segurança do advisor relativo a `public.create_match_conversation(other_user uuid)` antes de abrir registos ao público.
4. Confirmar que o bucket `profile-photos` é público apenas para leitura de imagens públicas e mantém regras de upload limitadas ao utilizador autenticado.
5. Publicar por GitHub Pages e testar registo, confirmação de email, login, perfil, gostos, match, chat, bloqueio e denúncia com duas contas de teste.

## Publicação
O workflow em `.github/workflows/pages.yml` publica o conteúdo da branch `main` em GitHub Pages. É necessário ativar GitHub Pages com origem **GitHub Actions** nas definições do repositório, se ainda não estiver ativa.

## Limitações conhecidas desta primeira versão
- Chamadas de áudio/vídeo, notificações push e moderação administrativa ainda não estão implementadas.
- O login Google só funciona depois de configurar credenciais OAuth no Supabase.
- A plataforma não deve ser considerada pronta para lançamento público até concluir a revisão de segurança e os testes ponta a ponta.
