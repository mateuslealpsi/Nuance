# Nuance — guia para o Claude

Plataforma de videoentrevistas para recrutadores (transcrição, roteiro por competência, copiloto, indícios de emoção com
consentimento, parecer no modelo da empresa). Protótipo em um arquivo (`index.html`), sem build, publicado no GitHub Pages
(`mateuslealpsi.github.io/Nuance/`).

**Leia o `README.md`**: fluxo, funcionalidades, IA (função `nuance-ai`), chamada online, LGPD.

- Supabase: projeto `nuance` (São Paulo). Chaves de IA só nos segredos do Supabase.
- LGPD é central: consentimento do candidato, análise de expressões opcional, retenção e exclusão de dados. Não enfraqueça isso.
- GitHub: usuário mudou de `mateusdesleal-ops` para `mateuslealpsi` (dez/2026); repositório `mateuslealpsi/Nuance`.
- Login obrigatório para recrutadores; tela ADM (só o Mateus) aprova contas e escolhe o que fica liberado para todos. Dados por empresa no Supabase (ver README).
- ADM: conta do Mateus (criada em 28/12/2026). Site URL do Supabase Auth já aponta para o site.
- Testes: envio individual (código) ou grupo com QR code (todos do mesmo cargo na mesma lista). Ver README.
- Grafologia: o Mateus quer como técnica auxiliar (sabe que não é reconhecida). Sem caixa de consentimento nem avisos na tela (pedido dele); a imagem não é guardada.
- Nome com N maiúsculo em tudo, inclusive no logo do site (“Nuance”), por decisão do Mateus (29/12/2026).
- Organização decidida em 29/12/2026: ficha do candidato, cargo sempre escolhido da lista de vagas (ou Avulso), Testes em abas, perfil cultural em Configurações. LGPD (exclusão/retenção unificada) ficou de fora por decisão do Mateus.
- Plano futuro: vender para várias empresas, cada recrutador vê só os candidatos da própria empresa.
- Demonstração: sala de Ana Souza; código de teste do candidato NU-7Q4K.

## Sobre o Mateus e o jeito de trabalhar

- O dono é o Mateus. Fale sempre em português do Brasil, com respostas curtas e diretas. Ele não programa: entregue
  pronto, testado e publicado, e diga em uma linha o que mudou e onde ver.
- Teste antes de entregar: sirva a pasta com `python3 -m http.server` e use Playwright headless (largura de celular e
  computador, olhe as capturas, confira erros no console). Não use o Chrome do Mateus para conferir.
- **Nunca peça para o Mateus mandar senha, chave ou segredo no chat.** Ele mesmo cadastra no painel (Supabase, Vercel…).
  Nenhuma chave secreta vai para o repositório.
- Antes de qualquer mudança em banco de dados (migração), diga exatamente o que será criado, alterado ou apagado,
  garanta que nenhum dado se perca, faça backup e espere o ok.
- Nada que envie mensagem, e-mail ou publicação para outras pessoas sem mostrar antes ao Mateus.

## Memória compartilhada (mais de uma conta do Claude)

O Mateus usa mais de uma conta do Claude. As conversas não passam de uma conta para a outra; o que passa é este arquivo.
- Quando ele der uma regra nova, preferência ou decisão, ou quando algo novo for criado, **registre aqui** (uma linha,
  na seção certa) e faça commit + push no mesmo turno.
- Antes de começar, `git pull`: a outra conta pode ter mudado algo.
- Pendências em andamento: anote em "Pendências" e apague quando terminar.

## Pendências

- (nenhuma registrada)
