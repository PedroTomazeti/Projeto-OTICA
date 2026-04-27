# 👓 Sistema Cognitivo de Vendas & Visão Computacional para Óticas

Este projeto consiste em um sistema de e-commerce conversacional autônomo, desenvolvido para transformar o WhatsApp em um canal de vendas completo para o setor óptico. [cite_start]A solução automatiza desde o atendimento inicial e processamento de receitas médicas até o faturamento e geração de cobranças.

### 🛠 Tecnologias Utilizadas
* **Orquestração de Processos:** n8n.
* **Inteligência Artificial & Visão:** Google Gemini (Análise de prescrições e validação de fotos de medição).
* **Gestão de Estado & Cache:** Redis (Persistência de carrinho e status de atendimento).
* **Interface de Comunicação:** Evolution API via WhatsApp.
* **ERP & Gestão Fiscal:** Bling API (Integração de pedidos e estoque).
* **Gateway de Pagamentos:** Asaas API (Geração de links de pagamento e PIX).

### 🚀 Diferenciais Técnicos
* **Arquitetura Cognitiva:** O sistema utiliza IA multimodal para realizar o OCR de receitas oftalmológicas, identificando automaticamente dados técnicos como OD (Olho Direito), OE (Olho Esquerdo), DNP e Adição.
* **Persistência de Sessão:** Implementação de camadas de memória no Redis para garantir que o cliente possa retomar o atendimento exatamente de onde parou, mantendo os itens no carrinho por tempo determinado.
* **Validação de Parâmetros Físicos:** O bot orienta o cliente a enviar fotos de medição e utiliza visão computacional para verificar se os parâmetros necessários para a confecção das lentes estão corretos.
* **Fluxo Financeiro Integrado:** Automatização completa da criação de propostas comerciais no Bling e emissão imediata de cobranças via Asaas, reduzindo o ciclo de venda manual.

### 🏗 Estrutura do Workflow
1. **Trigger:** Recebimento de mensagens (texto/áudio/imagem) via Webhook da Evolution API.
2. **Processamento de Voz:** Transcrição de áudios em tempo real para processamento pelo agente de IA.
3. **Lógica de Negócio:** Agente Gemini processa a intenção do usuário com base no catálogo oficial de armações e lentes.
4. **Ações de ERP:** Consulta de estoque, cadastro de clientes e registro de orçamentos diretamente no Bling.
5. **Fechamento:** Cálculo de frete dinâmico e geração de link de pagamento seguro.

### 📄 Como Utilizar
> **Nota:** Este repositório contém a estrutura lógica do workflow em formato JSON para importação no n8n.
1. Importe o arquivo `OTICA.json` em sua instância do n8n.
2. Configure as credenciais para Redis, Bling, Asaas e Evolution API.
3. Certifique-se de configurar as variáveis de ambiente para os modelos do Google Gemini.

---
*Projeto desenvolvido por Pedro Lucas Tomazeti Fernandes como solução freelance para otimização de vendas digitais no setor de saúde visual.*
