# Relatório geral em PDF — design

Data: 2026-10-28 · Repositórios: `stf-api` (autorizado pelo usuário para esta feature) e `stf-gerenciador-web`.

## Intenção

A professora responsável pela clínica-escola pediu um relatório com o "resultado dos testes ao quantitativo de pacientes atendidos": quantos tiveram déficit de equilíbrio pela pontuação e quantos tiveram comprometimento cognitivo. O relatório dá um retrato agregado do período, sem identificar pacientes, para supervisão e prestação de contas da clínica.

Um modelo com dados fictícios (gerado com o mesmo pdfkit/estilo do relatório individual GW009) foi enviado à professora para validação. O usuário aprovou o modelo e pediu para implementar enquanto ela valida; se ela aprovar, segue-se o modelo como está.

## Objetivos

- Gerar, sob demanda, um PDF agregado para um período escolhido.
- Disponível para **ADMIN e ASSISTANT** no gerenciador.
- Mesmo visual do PDF individual (GW009): cabeçalho com logo CESMAC, paleta neutra, títulos de seção, rodapé.

## Fora de escopo

- Seção de evolução (melhorou/piorou entre 1ª e última avaliação) — guardada para depois, só se a professora pedir.
- Filtros além do período (por aluno, sexo, faixa etária).
- Exportação em CSV/planilha ou dados por paciente.
- Mudar pontos de corte: as classificações seguem exatamente o scoring já existente na API (documentação de cada teste).

## Anti-objetivos

- Qualquer dado identificável de paciente no PDF (nome, ID, data de nascimento).
- Cálculo ou classificação no browser — tudo vem da API.
- Persistir o PDF em disco, localStorage ou IndexedDB.

## Fluxo no gerenciador

Tela existente **Relatórios PDF** (`/reports`, `src/pages/ReportsPage.tsx`) ganha uma seção **Relatório geral**, ao lado do fluxo por paciente:

1. Campos **Data inicial** e **Data final** (padrão: últimos 6 meses até hoje). Validação: final ≥ inicial.
2. Botão **Gerar relatório geral** → `POST /admin/reports/general` → download via blob (mesmo padrão do GW009).
3. Estados: gerando (botão desabilitado + texto), erro genérico, sucesso.
4. Período sem nenhuma avaliação finalizada: mensagem "Nenhuma avaliação finalizada no período" — não baixa PDF.
5. O **histórico de downloads** da tela passa a listar também gerações do relatório geral (período + quem gerou).

## API (stf-api)

`POST /admin/reports/general` com corpo `{ from: 'YYYY-MM-DD', to: 'YYYY-MM-DD' }`.

- Guard: o mesmo das rotas `/admin/*` que já aceitam ADMIN e ASSISTANT.
- Datas interpretadas no fuso de Maceió (America/Maceio), `to` inclusivo até 23:59:59.
- Resposta `application/pdf` com `Content-Disposition` (`relatorio-geral_<from>_a_<to>.pdf`), via `toContentDispositionValue`.
- 422 (ou 404, seguir convenção existente) quando não há avaliação finalizada no período.
- Auditoria: nova ação `DOWNLOAD_GENERAL_REPORT` (migração Prisma no enum `AdminAuditAction`), metadata `{ from, to }` — sem dado clínico.

## Regras de agregação

- Base: avaliações com `status = FINALIZED` e `finalizedAt` dentro do período, com `AssessmentResult`.
- **Uma contagem por paciente por instrumento**: usa a avaliação **mais recente** do período (retrato mais atual).
- **Pacientes atendidos**: pacientes distintos com ao menos uma avaliação finalizada no período.
- **Avaliações realizadas**: total de avaliações finalizadas no período (todas, não só as mais recentes).
- **Alunos avaliadores**: `therapistId` distintos dessas avaliações.
- **Idade**: calculada na data de emissão. Faixas 60–69, 70–79, 80+ (abaixo de 60 entra em "Menos de 60" se existir).
- Percentuais com 1 casa decimal, vírgula decimal.

### Destaques por teste (faixa mais grave)

| Teste | Destaque conta | Origem |
|-------|----------------|--------|
| Berg | `BERG_SEVERE` (0–20) | decisão do usuário: 21–40 não é déficit |
| Tinetti | `TINETTI_HIGH` (< 19) | faixa mais grave |
| TUG | `TUG_HIGH_RISK` (≥ 13,5 s) | faixa mais grave |
| MEEM | `MEEM_BELOW_CUTOFF` (corte Brucki por escolaridade da sessão) | binário |
| Katz | estrato ≥ 1 (1+ atividades "dependente") | "assistência" não conta, igual ao scoring atual |

## Conteúdo do PDF (igual ao modelo, sem quadros amarelos nem aviso de modelo)

Cabeçalho: logo, caixa "Emitido por" (nome do usuário logado), data de emissão, período.

1. **Parâmetros** — período, regra de contagem, frase: classificações seguem os mesmos cortes do app e do relatório individual.
2. **Visão geral** — cards (pacientes atendidos, avaliações, alunos, idade média); tabelas com barras por sexo, faixa etária, escolaridade; pacientes por instrumento (% sobre atendidos).
3. **Berg** — destaque, distribuição das 3 faixas, pontuação média (mín–máx).
4. **Tinetti** — destaque, 3 faixas, média.
5. **TUG** — destaque, 3 faixas, tempo médio.
6. **MEEM** — destaque, acima/abaixo do corte, abaixo do corte por escolaridade (com o valor do corte), média.
7. **Katz** — destaque, distribuição 0–6 atividades dependentes, 3 atividades com mais "dependente".
8. **Cruzamentos** — Berg×MEEM, Berg×TUG, Tinetti×Katz: pacientes alterados nos dois / avaliados nos dois.

Rodapé em todas as páginas: "Sênior Teste Funcional — Centro Universitário CESMAC · Dados agregados, sem identificação de pacientes · Página X de Y".

Teste sem dados no período: seção mantida com "Nenhuma avaliação no período".

## Decisões do usuário

- Tela: dentro de Relatórios PDF; ADMIN e ASSISTANT geram.
- Filtro: só período.
- Avaliação mais recente por paciente/instrumento.
- Déficit de equilíbrio no Berg = 0–20.
- Cortes seguem a documentação de cada teste (scoring existente).
- Cruzamentos incluídos.
- Sem seção de evolução por enquanto.

## Escolhas do designer (podem ser revistas)

- Período padrão de 6 meses; filtro por `finalizedAt`; fuso America/Maceio.
- Nova ação de auditoria em vez de reaproveitar `DOWNLOAD_REPORT` (que exige `assessmentId`).
- Cálculo em um serviço de agregação separado do builder; builder novo `general-report-pdf.builder.ts` reaproveitando constantes/helpers visuais do GW009 (extrair helpers comuns só se necessário).
- Destaques pela faixa mais grave em Tinetti/TUG/Katz.

## Para o construtor decidir

- Consulta: Prisma + agregação em memória é aceitável no volume da clínica-escola.
- Estrutura interna de tipos/mapper e testes (unitários do agregador com fixtures; smoke do builder como no GW009).
- Componentes de UI do date range, desde que sigam tokens STF e `admin-ui-ux`.
