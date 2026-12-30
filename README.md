# Barber CRM 💈

**Versão 1.1.0** — veja o [histórico de versões](CHANGELOG.md).

CRM e gestão completa de barbearia em um único arquivo (`index.html`), feito para rodar no GitHub Pages. Nasceu do Mentha CRM (estúdio de nail design) e foi adaptado para barbearia, com **gestão de equipe**.

## O que tem

- **Tema escuro** em cinza bem escuro, cinza claro e roxo.
- **Instalável como app** (PWA) no celular e no computador; funciona offline.
- **Equipe** (aba nova 💈):
  - **Barbeiros**: cadastro com função, telefone, cor, % de comissão e meta semanal padrão (R$ e atendimentos). Barbeiro que sai fica *inativo* e o histórico continua.
  - **Ranking da semana**: pódio 🥇🥈🥉 e classificação por faturamento, atendimentos, ticket médio, % da meta ou clientes novos, com subida/descida de posição e botão para compartilhar no grupo do WhatsApp.
  - **Desempenho**: faturado × meta por barbeiro, evolução das últimas 8 semanas, atendimentos por dia da semana, participação no faturamento e comparativo (clientes, novos, fidelização, ticket, comissão, faltas).
  - **Metas semanais**: meta padrão por barbeiro e meta diferente só para uma semana (feriado, férias), com sugestão automática (média das últimas 4 semanas + 10%).
  - **Comissões**: valor a pagar por semana ou mês, extrato pelo WhatsApp e lançamento direto em Despesas.
  - **Perfil do barbeiro**: semana, mês, meta, fidelização, 12 semanas de faturamento, serviços e clientes que mais voltam.
- **Clube de assinatura** (menu 👑 Clube):
  - **Planos e comissões**: valor mensal, serviços incluídos, limite de visitas, dias em que vale (ex.: plano de segunda a quinta), bônus para quem vender e a comissão de cada barbeiro no plano. Quatro modelos: valor da visita (mensalidade ÷ visitas, recomendado), pote do mês rateado pelos atendimentos, % do preço de tabela e valor fixo por visita. Simulador mostra quanto vale cada visita e quanto fica para a barbearia.
  - **Assinantes**: início, dia de cobrança, forma de pagamento, quem vendeu, cancelamento com motivo; controle de pagamento mês a mês (pago, a vencer, atrasado), cobrança pelo WhatsApp e “marcar todos como pagos” para cartão recorrente.
  - **Visão geral**: assinantes ativos, MRR, churn, mensalidades recebidas, ticket, uso do plano, comissões do clube, ponto de equilíbrio e pendências; gráficos de evolução, MRR por plano, assinaturas × avulso, churn mensal, assinantes por plano, uso e valor da visita, visitas por barbeiro e por dia da semana; listas de risco de cancelamento, candidatos a assinar e motivos de cancelamento.
  - No atendimento, o app reconhece o assinante, mostra o uso do mês e zera os serviços do plano.
- **Gestão de comissões**: comissão padrão e por serviço no cadastro do barbeiro, comissão em cada plano, bônus de venda de assinatura, vales/adiantamentos e extrato (avulsos + assinaturas + bônus − vales) com envio pelo WhatsApp e lançamento em Despesas.
- **Clientes**: filtros Assinantes, Não assinantes e Candidatos ao clube; coluna e ficha com o plano e a situação do pagamento.
- **Atendimento por barbeiro**: o barbeiro é o primeiro campo do atendimento (obrigatório); o app sugere o barbeiro preferido do cliente.
- **Painel** com meta do mês, gastos, líquido e o ranking da semana. Escolhendo um barbeiro no filtro, vira “Minha semana”: meta, quanto falta e quanto precisa por dia.
- **Agenda** (dia, 3 dias, semana, mês, lista) com cor por barbeiro, arrastar e soltar, lembretes no WhatsApp e sincronização com o Google Agenda de cada barbeiro.
- **Clientes**: barbeiro preferido, corte de sempre, ficha do corte (máquina/pente, estilo, produtos), histórico com o barbeiro de cada visita, retorno e indicações.
- **Receitas, Despesas, Serviços (com custo de materiais e Preço certo) e Relatórios**.
- **Dados de exemplo**: o app abre com uma barbearia fictícia (4 barbeiros, 6 meses de histórico, clube com 4 planos; o barbeiro destaque produz cerca de R$ 30 mil por mês). Um toque em “Apagar exemplo e começar” deixa o app zerado.

## Publicar no GitHub Pages

1. Em **Settings → Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
2. O app fica em `https://igordnavarro.github.io/barber_app/`.

> ⚠️ Nenhum dado de cliente vai para o repositório. Tudo fica salvo no aparelho e, se configurado, no Firebase ou numa planilha Google da barbearia.

## Login com Google (Firebase) — várias barbearias

Um único projeto Firebase atende todas as barbearias. Cada barbearia é um documento separado no Firestore (`barbearias/{e-mail do dono}`), e as regras de segurança impedem que uma veja os dados da outra.

**Uma vez só, pelo administrador da plataforma**
1. Em [console.firebase.google.com](https://console.firebase.google.com), crie um projeto.
2. **Authentication → Método de login → Google → Ativar.**
3. **Authentication → Configurações → Domínios autorizados**: adicione `igordnavarro.github.io`.
4. **Firestore Database → Criar banco** em `southamerica-east1` (São Paulo), modo de produção.
5. **Firestore → Regras**: cole as regras de **Config → Login com Google → Regras e ajuda** e publique.
6. **Configurações do projeto → Seus apps → Web**: copie o `firebaseConfig` e fixe em `FB_CONFIG` no `index.html`.

**Cada barbearia**
1. O dono entra com a conta Google dele e toca em **Criar minha barbearia**.
2. Em **Config → Login com Google**, libera a equipe (os barbeiros com e-mail cadastrado são liberados com um toque).
3. A equipe só precisa abrir o app e entrar com o Google.

Para fechar novos cadastros, use `FB_CADASTRO=false` no app e troque a regra `allow create` de `barbearias` por `false`.

## Usar em vários aparelhos pela planilha (sem login Firebase)

1. Crie uma planilha Google vazia para a barbearia e compartilhe como **Editor** com os e-mails da equipe.
2. Configure o Client ID do Google (passo a passo em **Config → Google Agenda**) com as APIs **Google Calendar** e **Google Sheets** ativas e a origem `https://igordnavarro.github.io`.
3. Em **Config → Sincronização**, cole o link da planilha e clique em **Sincronizar agora**.
4. Nos outros aparelhos: **Config → Usar em outro aparelho** e escaneie o QR code.

## Backup

Em **Config → Backup** dá para baixar uma cópia `.json` dos dados a qualquer momento.
