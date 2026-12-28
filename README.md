# SERAFIM PEDIDOS — projeto web com banco de dados

Projeto-base funcional de gestão para restaurantes, pizzarias, lanchonetes, hamburguerias e delivery. Interface responsiva e backend Node.js/Express com banco SQLite persistente.

## Incluído
- Login administrativo com senha criptografada (bcrypt) e token JWT.
- Banco SQLite criado automaticamente.
- Dashboard com vendas do dia, pedidos ativos, clientes, produtos, saldo e alertas de estoque.
- Cadastro e consulta de produtos, clientes, fornecedores e funcionários.
- Pedidos com itens, quantidade, taxa de entrega, desconto e formas de pagamento.
- Status de pedido: Recebido, Em preparação, Pronto, Saiu para entrega, Concluído e Cancelado.
- Baixa automática do estoque ao criar pedido e estorno de estoque ao cancelar.
- Movimentações de estoque.
- Receitas e despesas; ao concluir pedido, registra receita automaticamente.
- Entregas, controle básico de mesas e relatórios resumidos.
- Configurações do estabelecimento, alteração de senha e exportação JSON de backup.

**Não possui painel de mensalidades, planos, assinatura ou cobrança recorrente.** O financeiro é somente do estabelecimento.

## Como iniciar
1. Instale Node.js 20 ou superior no computador/servidor.
2. Extraia o ZIP.
3. Abra o terminal na pasta do projeto e execute `npm install`.
4. Copie `.env.example` para `.env` e substitua `JWT_SECRET` por uma chave aleatória longa.
5. Execute `npm start`.
6. Acesse `http://localhost:3000`.

Primeiro acesso: `admin@serafimpedidos.local` / `Serafim@123`. Altere a senha em Configurações imediatamente. Nunca publique com a senha e a chave de exemplo.

O banco é criado em `data/serafim.sqlite`. Faça cópias de segurança regulares.

## Usar celular e Windows com a mesma conta
O projeto precisa ficar hospedado em um servidor Node.js com armazenamento persistente e HTTPS. Todos os dispositivos acessam o mesmo endereço online e usam o mesmo banco. Abrir o HTML diretamente no Android não ativa o backend nem sincroniza dados.

## Importante antes de operação comercial
Esta é uma base funcional inicial, não um produto certificado ou pronto para operação comercial em escala. Antes de vender ou usar em produção, recomenda-se migrar SQLite para PostgreSQL se houver múltiplos acessos concorrentes, implementar isolamento multiempresa, permissões reais por funcionário, edição/exclusão controlada de pedidos, comandas completas e divisão de contas, impressão térmica, testes, backup automático, monitoramento, HTTPS e revisão de segurança. Os funcionários cadastrados ainda não possuem login individual. A autenticação atual é administrativa.
