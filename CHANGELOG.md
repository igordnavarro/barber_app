# Histórico de versões — Barber CRM

Cada versão publicada fica marcada no GitHub (aba **Releases**).

## V1 — 1.3.1 (29/12/2026)

- Login com Google ligado em todos os aparelhos (projeto Firebase `barber--crm`). As instruções técnicas do Firebase não aparecem mais para os usuários.

## V1 — 1.3.0 (29/12/2026)

**Login pronto para várias barbearias**
- Um único projeto Firebase para todas as barbearias; cada uma com os dados separados.
- Primeiro acesso: quem é dono toca em “Criar minha barbearia”; quem é da equipe vê como pedir a liberação.
- Dono libera de uma vez todos os barbeiros com e-mail cadastrado.
- Cadastro do barbeiro com e-mail Google.

## V1 — 1.2.0 (29/12/2026)

**Login com Google e dados reais**
- Login com conta Google pelo Firebase: o app só abre para o dono e os e-mails que ele liberar; os dados ficam no Firestore ligados ao e-mail do dono e aparecem em qualquer aparelho.
- Config → Login com Google: colar a configuração do Firebase, liberar e remover acessos, regras de segurança prontas para copiar.
- Restaurar um backup com login ativo envia os dados direto para a nuvem.
- Atendimentos importados sem barbeiro não são mais atribuídos ao primeiro barbeiro.
- Cliente com e-mail no cadastro; a última visita do sistema anterior entra no cálculo de dias sem vir.
- Dados de exemplo não carregam em aparelho com login.

## V1 — 1.1.0 (14/12/2026)

**Clube de assinatura e gestão de comissões**
- Novo menu **👑 Clube**: planos (valor, serviços, limite, dias válidos, bônus de venda), assinantes com controle de pagamento mensal e visão geral com 8 gráficos (assinantes, MRR, churn, assinaturas × avulso, uso e valor da visita, por barbeiro e por dia da semana).
- Comissão por barbeiro em cada plano, com 4 modelos: valor da visita, pote rateado, % da tabela e valor fixo.
- Cadastro do barbeiro com comissão padrão e por serviço; extrato com avulsos, assinaturas, bônus de venda e vales.
- Clientes: filtros de assinantes, não assinantes e candidatos ao clube.
- Faturamento do Painel, Receitas e Relatórios inclui as mensalidades recebidas.
- O app abre com dados de exemplo; o barbeiro destaque produz cerca de R$ 30 mil por mês.
- No celular, Configurações fica no ícone ⚙️ do topo.

## V1 — 1.0.0 (14/12/2026)

**Primeira versão, a partir do Mentha CRM 2.8.1**
- Identidade de barbearia: tema escuro (cinza bem escuro, cinza claro e roxo), logo de barber pole, textos, serviços, despesas fixas e materiais de barbearia.
- Nova aba **Equipe**: cadastro de barbeiros, ranking da semana, desempenho com gráficos, metas semanais por barbeiro, comissões e perfil de cada barbeiro.
- Atendimento com escolha obrigatória do barbeiro e sugestão do barbeiro preferido do cliente.
- Painel com ranking da semana e visão “Minha semana” para cada barbeiro.
- Cliente com barbeiro preferido, corte de sempre e ficha do corte.
- Dados de exemplo para conhecer o app.
- Removidos módulos exclusivos do estúdio de unhas (anamnese, importação da planilha antiga, histórico).
