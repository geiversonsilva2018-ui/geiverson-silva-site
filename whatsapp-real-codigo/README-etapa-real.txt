# WhatsApp interno PsicoEscala — etapa real mínima

Canal: número de teste gratuito da Meta **+1 555-651-9306**, nome pedido
por Geiverson: **PsicoEscala** (troca do nome de exibição é na Meta, pelo
navegador; este pacote não declara o nome trocado).
Sem cartão, sem conectar o número profissional como canal, sem PIN, sem
horário de silêncio. Canal único futuro para colegas, isolado por telefone
→ e-mail do profissional → resumo/comandos só dele.

## O que esta etapa torna real (após aplicar SQL + Edge Function + v159)

- `menu`, `agenda hoje`, `agenda amanhã`: agenda real do resumo
  sincronizado pelo painel logado, só primeiro nome, hora, modo e status.
- `pendências`: contadores reais, sem escore e sem nome.
- `pagamentos`: quantidade e total reais do mês.
- `backup`: versão e último backup na nuvem.
- `criar sessão com Nome amanhã 14h online` e
  `cadastrar paciente Nome telefone`: confirmação **1/2, 5 minutos**;
  confirmado vira comando pendente e o painel aplica ao sincronizar
  (honesto na resposta: entra quando abrir o PsicoEscala logado).
- `pausar tudo` e `revogar colegas` (admin, com confirmação): valem no
  servidor. Reativar é no painel.
- Estranho: silêncio, nenhuma informação. Duplicada: não repete.
- Registro mínimo: hash do telefone, tipo e resultado. Sem texto, sem
  nome de paciente, sem conteúdo clínico.
- Resumo velho (mais de 24 h) ou ausente: o robô pede sincronizar e
  **não mostra fictício**.

## O que continua fora / fictício

- Prova local da v158 na página continua fictícia e rotulada como prova.
- Documento/recibo/comprovante: robô orienta o caminho no painel; não
  entrega arquivo nem cria documento. Só pronto e assinado, encaminhado
  por Geiverson pelo número profissional.
- Links de sessão/escala/material: robô orienta onde gerar; não inventa
  link nem manda direto ao paciente.
- Colegas reais: estrutura pronta e isolada, mas nenhum colega real foi
  liberado nem recebeu nada. Liberar colega real exige telefone + e-mail
  dele e prova no aparelho dele.
- Nome de exibição PsicoEscala no WhatsApp: pendente na Meta.
- Número de teste é temporário/limitado; permanente segue decisão dele
  (chip pré-pago DDD 73 cerca de R$ 60–90/ano).

## Nunca pelo WhatsApp

Evolução, diagnóstico, escore, gravação, transcrição, laudo criado pelo
robô, lista de pacientes, senha, chave, arquivo de backup, atendimento
automático a paciente.

## Ordem de aplicação (navegador, contas dele)

1. Supabase `psico-escalas.` > SQL Editor: executar
   `supabase/migrations/20261224_whatsapp_real_minimo.sql` uma vez.
2. Supabase > Edge Functions > `whatsapp-webhook`: substituir pelo
   `supabase/functions/whatsapp-webhook/index.ts` deste pacote, manter
   Verify JWT desligado só nesta função e os secrets já cadastrados
   (valores nunca no chat/código). Publicar.
3. Meta: conferir webhook verificado, campo `messages` assinado e trocar
   o nome de exibição do número de teste para **PsicoEscala**, se a Meta
   permitir no número de teste. Sem cartão, sem número profissional.
4. Publicar PsicoEscala v159 (candidata em `workspace/v159-build/merged/`)
   só depois dos passos 1–2, conferir md5 no ar e catálogos inalterados.
5. Geiverson abre v159 no Chrome logado: Mais > Configurações >
   WhatsApp interno > **Sincronizar WhatsApp interno real agora** e ouve
   a confirmação.
6. No WhatsApp dele, mandar `agenda hoje` para +1 555-651-9306 e conferir
   se bate com a agenda real do painel. Depois `pendências` e
   `pagamentos`. Criar sessão só com paciente fictício primeiro,
   responder 1, abrir o painel, sincronizar e conferir na Agenda.

## Verificação feita neste pacote

- Webhook com banco/Meta simulados: 19 PASS, 0 FAIL
  (`verify/teste-webhook.mjs`): estranho, menu, agenda real, isolamento
  de colega, pendências, pagamentos, backup, ética, documento sem
  inventar, confirmação 1/2, duplicada, resumo velho, revogar, pausar,
  registro sem clínico.
- Painel v159: 7 PASS, 0 FAIL (`workspace/v159-build/verify/teste-painel.mjs`):
  resumo só primeiro nome, totais, contadores, aplicar sessão/cadastro
  sem duplicar.
- Sintaxe do script da candidata v159 conferida. Simulação não prova
  Jieshuo, aparelho real, Supabase real nem Meta real.
