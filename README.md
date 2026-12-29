# Nuance

Plataforma de videoentrevistas para recrutadores: transcrição, roteiro por competência, copiloto de perguntas, indícios de emoção (base: Paul Ekman) com consentimento do candidato, e parecer preenchido no modelo da empresa.

> Protótipo em um único arquivo (`index.html`), sem build.

## Como rodar

Abra `index.html` no **Chrome do computador**. Para testar câmera, transcrição e leitura de expressões ao vivo, sirva por HTTP local (o Chrome bloqueia câmera em `file://` em alguns casos):

```bash
python3 -m http.server 8080
# acesse http://localhost:8080
```

- Demonstração: abra a sala de **Ana Souza** e clique em **Iniciar demonstração**.
- Candidato: o link do candidato termina em `#entrar` (ex.: `https://mateuslealpsi.github.io/Nuance/#entrar`) e mostra só a tela do código, o termo e a sala. Teste com o código **NU-7Q4K**.

## Fluxo

1. **Vagas:** crie a vaga com roteiro (Pessoal → Formação → Experiências → Competências → Livre), funções ligadas e modelo de parecer.
2. **Candidatos:** dentro da vaga, cadastre cada candidato (com currículo opcional). Cada um recebe um código e herda a configuração da vaga.

## IA no site

As funções de IA chamam a Edge Function `nuance-ai` do Supabase. Provedores: **Groq** (gratuito, com limites; secret `GROQ_API_KEY`) ou **Anthropic** (pago; secret `ANTHROPIC_API_KEY`). Com as duas chaves, usa a Anthropic, a menos que `NUANCE_PROVIDER=groq`. As chaves ficam só nos secrets do Supabase, nunca no site. A função só aceita pedidos do domínio do site, limita 30 pedidos/min por IP e 1.500/dia, e o modelo pode ser trocado pelo secret `NUANCE_MODEL`.

## Funcionalidades

- **Antes:** roteiro por vaga, leitura do currículo, convite com código.
- **Aceite do candidato:** termo LGPD com opção de entrar sem a análise de expressões; aceite registrado com data, hora e versão.
- **Durante:** transcrição (Web Speech API, pt-BR), painel Ekman (MediaPipe Face Landmarker → 7 emoções), alerta de incongruência, perguntas sugeridas, checklist, marcação rápida, cronômetro por bloco, parecer ao vivo.
- **Depois:** avaliação por competência (Tem / Tem, mas pode melhorar / Não tem) sugerida pela IA, parecer no modelo da empresa, avaliação por pares, devolutiva, comparativo.
- **Modelos de parecer:** importar de .docx/.txt; a IA extrai tópicos e estilo.
- **Painel LGPD:** retenção, exportação e exclusão de dados.

Cada função pode ser ligada ou desligada por entrevista.

## Teste online (dois computadores)

1. Recrutador: abra o site, crie a entrevista (ou abra a sala) e clique em **Chamada online**.
2. Candidato: abra o link `…/Nuance/#entrar` no computador dele, digite o código e aceite o termo.
3. A chamada conecta direto entre os navegadores (WebRTC). A transcrição do candidato é feita no computador dele e enviada ao recrutador.

Backend: Supabase (projeto `nuance`, região São Paulo). A tabela `rooms` guarda só código, vaga, empresa, primeiro nome e o aceite; é acessada apenas por três funções (`nuance_upsert_room`, `nuance_get_room`, `nuance_set_consent`). Salas expiram em 3 dias. Transcrição, indícios e parecer continuam no navegador do recrutador.

Transcrição: feita no servidor (Whisper no Groq, secret `GROQ_API_KEY`), uma voz por vez — o microfone do recrutador e o áudio recebido do candidato são transcritos separadamente, em blocos de 10 s, ignorando silêncio. O navegador do candidato não faz reconhecimento de voz (no celular isso cortava o áudio da chamada).

Gravação em vídeo: com autorização do candidato (opção separada no termo), o vídeo do candidato e o áudio dos dois são gravados no navegador do recrutador e baixados como .webm ao encerrar. Nada é enviado a servidor.

Redes corporativas: configure o TURN da Cloudflare (1.000 GB/mês grátis, sem cartão) ou o Open Relay da Metered (20 GB/mês grátis; secret `METERED_TURN_URL`) com os secrets `CF_TURN_KEY_ID` e `CF_TURN_API_TOKEN` no Supabase. A função `nuance-ai` gera credenciais temporárias para cada chamada. Alternativa: `TURN_URLS`, `TURN_USERNAME`, `TURN_CREDENTIAL`.

Leitura de expressões: calibra o rosto neutro nos primeiros ~12 s, reduz o peso dos movimentos da boca enquanto a pessoa fala e liga cada indício ao trecho que estava sendo dito.

## Limitações do protótipo

- Dados ficam no `localStorage` do navegador.
- Sem login de recrutador: quem souber o código pode sobrescrever a sala. Sem servidor TURN, algumas redes bloqueiam a chamada.
- As funções de IA usam a capacidade de IA do Claude quando aberto como artifact; fora dele, usam respostas padrão. Em produção, trocar por chamada a uma API de LLM no backend.

## Cuidados

Indícios de emoção são hipóteses para orientar perguntas, nunca critério de aprovação. A IA não registra saúde, religião ou outros dados sensíveis, e "Dados Pessoais e Familiares" vem desligado por padrão (Lei 9.029/95, LGPD art. 11).


## Créditos de terceiros
- **EmotiEffLib** (ex-HSEmotion), modelo `enet_b0_8_va_mtl.onnx` em `assets/models/`, licença Apache-2.0 (ver `assets/models/LICENSE-EmotiEffLib.txt`). Usado sem alterações para reforçar a leitura de expressões, valência e ativação no navegador.
- **MediaPipe Tasks Vision** (Google), licença Apache-2.0.
- **ONNX Runtime Web** (Microsoft), licença MIT, carregado via jsDelivr.


## Contas, ADM e dados na nuvem (dez/2026)

- Recrutadores precisam de login (e-mail e senha, Supabase Auth). Quem se cadastra fica "aguardando aprovação"; o ADM aprova na tela **ADM**.
- A primeira conta criada vira ADM automaticamente.
- Na tela ADM: aprovar, bloquear, remover, tornar ADM; ligar/desligar áreas do menu, cada teste e cada recurso da entrevista (vale para todos os recrutadores; o ADM sempre vê tudo); nome da empresa.
- Os dados (vagas, entrevistas, modelos, consentimentos, configurações, perfil cultural) ficam na tabela `registros`, separados por `empresa_id`; todos os aprovados da mesma empresa veem os mesmos dados. Pronto para várias empresas no futuro (tabela `empresas`).
- Testes enviados ficam em `test_invites` (por empresa). O candidato não faz login: usa `nuance_get_test` e `nuance_submit_test`.
- Tabelas novas: `empresas`, `perfis`, `config_empresa`, `registros`, `test_invites` (todas com RLS). Migração `nuance_contas_empresa_testes`.

## Grupos de avaliação com QR code (dez/2026)

- Em Testes → "Grupo com QR code": o recrutador cria um grupo (cargo/turma), escolhe os testes e recebe QR code + link `#grupo/CODIGO` (imprimir cartaz, baixar PNG, copiar link).
- O candidato escaneia, digita o nome, aceita o termo e responde no celular. Cada pessoa vira um convite em `test_invites` com `grupo` preenchido (código = código do grupo + 4 caracteres).
- Tela do grupo: quem entrou/respondeu e uma tabela comparando os resultados. "Encerrar grupo" para de aceitar pessoas novas. Limite de 500 por grupo.
- Banco: tabela `test_groups` (RLS por empresa), coluna `test_invites.grupo`, funções `nuance_get_group` e `nuance_join_group` (anon). Migração `nuance_grupos_qr`.
- Biblioteca de QR: `assets/qrcode.js` (qrcode-generator, MIT).
- Leitura de PDF na grafologia: `assets/pdfjs/` (pdf.js, Apache-2.0); as páginas viram imagens no navegador.

## Análise grafológica (técnica auxiliar, dez/2026)

- Menu "Grafologia": o recrutador envia até 3 fotos/escaneamentos da redação manuscrita; a IA (função `nuance-ai`, agora aceita `images`) devolve visão geral, características da escrita, hipóteses com perguntas comportamentais para confirmar na entrevista, análise do conteúdo e transcrição.
- A imagem não é guardada; só o resultado (tabela `registros`, tipo `grafologia`).
- Usada como técnica auxiliar (sem validação científica): o prompt proíbe inferências sobre saúde, gravidez, idade, gênero, religião, política, etnia e não recomenda aprovar/reprovar.
- Visão: Anthropic (imagem base64) ou Groq (modelos Llama 4 com visão).

## Organização (dez/2026)

- Menu: Início · Vagas · Candidatos · Entrevistas · Testes · Grafologia · Comparar · Modelos · Configurações · Administração. Busca de candidato no topo do menu.
- **Candidatos**: ficha única por pessoa (junta entrevistas, testes e grafologia pelo nome), com cargo, contato, anotações e atalhos (enviar teste, analisar redação, nova entrevista). Registro próprio em `registros` tipo `pessoa`.
- **Cargo padronizado**: Testes, grupos, grafologia e ficha escolhem o cargo da lista de vagas, com "Avulso (sem cargo)" e "+ Criar cargo…" (cria a vaga com roteiro padrão para completar depois).
- Testes em abas (Enviar · Enviados · Grupos). Perfil cultural foi para Configurações; dados da empresa só o ADM edita.
- Relatórios (testes, grafologia, parecer) com "Imprimir / PDF".
