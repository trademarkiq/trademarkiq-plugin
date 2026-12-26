# TrademarkIQ Plugin

**Inteligência de marcas no seu agente de IA, do Brasil para o mundo e do mundo para o Brasil.**
**Trademark intelligence for companies and IP firms working across Brazil and global markets.**

Conector **oficial** do TrademarkIQ, mantido por Ricardo Vinhas, responsável pelo [TrademarkIQ](https://trademarkiq.com.br). / **Official** TrademarkIQ connector, maintained by Ricardo Vinhas, who is responsible for [TrademarkIQ](https://trademarkiq.com.br).

[Português](#português) · [English](#english)

---

## Português

A TrademarkIQ ajuda empresas e escritórios de PI a comparar registros de marcas no Brasil e no exterior. Consulte pedidos no INPI e publicações da RPI para clientes estrangeiros ou pesquise nomes em outros mercados para empresas brasileiras. A cobertura e a atualização variam por fonte. O conector MCP leva esses dados ao seu agente de IA.

### Por que é diferente

- **Relatórios prontos, não dados soltos**: as análises voltam como relatório TrademarkIQ, com conclusão, tabelas, figuras das marcas e dos desenhos, link para abrir no navegador e PDF, no idioma da sua conta (português, inglês ou espanhol).
- **Base completa do INPI**, com busca fonética e atualização a cada RPI.
- **Base internacional**: Américas, Europa e os registros de Madri, com marcas parecidas, mercado de cada país, mês a mês, e a data até a qual os dados de cada país estão atualizados.
- **Brasil e exterior conectados**: pedidos de estrangeiros no INPI por país de origem e por via de depósito, e quais escritórios brasileiros trabalham com quais escritórios estrangeiros.
- **Risco e viabilidade**: colidência classe a classe, classificação de Nice a partir da descrição do negócio e diagnóstico de viabilidade de registro. Fora do Brasil, cada marca anterior em vigor recebe uma nota de conflito de 0 a 100, por país e no geral.
- **Contencioso em todo o Judiciário**: processos de marcas nos 6 TRFs e nos TJs de praticamente todos os estados, além dos tribunais superiores, com estatísticas por tribunal, e a jurisprudência (acórdãos) do STJ e do STF.
- **Patentes e desenhos industriais**: busca, ficha completa, reivindicações e a carteira de qualquer titular, no Brasil e no exterior.
- **Sua carteira, inteira**: na conta de Empresa ou de escritório, representantes, clientes, histórico, financeiro, desenhos, contratos, software, conflitos, ameaças, cobertura internacional e processos judiciais, cada um com a sua franquia por plano. Cada conta vê só o que lhe está atribuído.
- **Registro guiado no TradeLink**: conduz o pedido de marca de um cliente etapa por etapa (dados, classes, anterioridade, viabilidade e relatório) e devolve o link do portal, o PIN, o link de verificação e o QR; o caso fica gravado no seu TradeLink.
- 76 ferramentas, 71 de leitura. Cinco ferramentas podem gravar a seu pedido. O TradeLink salva casos de registro guiado e pode enviar e-mail ao cliente se solicitado. O envio de feedback abre um chamado. Três ferramentas do CRM registram atividades, atualizam negócios ou criam propostas após confirmação da prévia.
- **Fale com a equipe sem sair da conversa**: dúvida, problema, sugestão ou interesse em um plano para escritório ou empresa; a equipe responde por e-mail.

### O que dá para perguntar

- "O nome Aurora Café já está registrado no INPI para cafeteria?"
- "Quais classes de Nice preciso para abrir uma loja online de cosméticos naturais?"
- "Qual o risco de colidência da marca Vertice na classe 35?"
- "Existem marcas parecidas com Vertice na Europa e nos Estados Unidos?"
- "Quais países mais depositam marcas no Brasil?"
- "Que desenhos industriais a Ambev depositou em 2025 e em que classes de Locarno?"
- "Quais patentes de baterias de lítio foram concedidas no Brasil e quem as depositou?"
- "Faça um resumo da carteira da minha empresa: marcas, desenhos, software e contratos."
- "Quais clientes do meu escritório têm marcas vencendo nos próximos 90 dias?"
- "Como o TRF2 e o TJSP tratam ações de nulidade de registro de marca?"

### Ferramentas

- **Sua conta:** `my_account` (plano, ferramentas disponíveis e consultas restantes hoje, no seu idioma)
- **Logotipo para relatórios:** `trademarkiq_logo` (logotipo oficial do TrademarkIQ, versões para fundo claro, fundo escuro e ícone)
- **Guia de relatório:** `report_guide` (como montar o diagnóstico de marca para cliente ou o estudo de mercado: perguntas, ferramentas, formato e regras)
- **Registro guiado (TradeLink):** `tradelink_guided_filing` (abre e conduz o caso no seu TradeLink; requer TradeLink no plano)
- **Fale com a equipe:** `send_feedback` (envia o seu recado à equipe do TrademarkIQ e devolve o número do chamado; em qualquer plano, sem gastar franquia)
- **Busca e registro:** `search_trademarks`, `trademark_details`, `get_trademark_logo`, `classify_activity`, `nice_classes`, `digital_presence`, `manual_and_law`
- **Desenhos industriais:** `search_designs`, `design_details`, `designs_by_holder`
- **Patentes:** `search_patents`, `patent_details`, `patent_text`, `company_patents`, `search_patents_international`, `patent_international` (internacionais no plano Enterprise)
- **Risco e viabilidade:** `analyze_collision`, `viability_diagnosis`, `screen_names` (triagem de vários nomes em vários países de uma vez)
- **Titulares:** `holder_trademarks` (relatório das marcas de uma empresa)
- **Enquadramento jurídico:** `legal_brief` (o assistente escreve a análise e o TrademarkIQ monta o documento com os dados dos processos)
- **Internacional:** `international_analysis`, `market_by_country`, `data_freshness_by_country`, `brazil_filing_origin`, `attorney_ranking`, `firm_profile`, `international_relations`
- **Mercado e índice TIQ:** `query_tiq_index`, `dimension_values`, `tiq_ranking`, `market_report`
- **RPI:** `rpi_issues`, `rpi_summary`, `rpi_dispatches`
- **Judicial e jurisprudência:** `search_ip_cases`, `ip_case`, `case_law_statistics`, `ip_case_law`
- **Carteira de Empresa e escritório (a carteira inteira):** `account_representatives`, `account_clients`, `account_history`, `account_financials`, `account_designs`, `account_contracts`, `account_software`, `account_conflicts`, `account_threats`, `account_international`, `account_litigation`
- **Negócio do escritório (CRM ligado à conta):** `crm_summary`, `crm_funnel`, `crm_services`, `crm_team`, `crm_opportunities`, `crm_find_deals`, `crm_deal`, `crm_deals_at_risk`, `crm_meeting_prep`, `crm_followup_context`, `crm_weekly_report`, `crm_log_activity`, `crm_update_deal`, `crm_build_proposal`
- **Carteira da conta conectada:** `my_portfolio`, `portfolio_summary`, `portfolio_events`, `portfolio_critical`, `portfolio_deadlines`, `latest_rpi_collisions`, `portfolio_disputes`

### Aviso

As análises são de risco, com base em dados públicos, e não constituem parecer jurídico nem garantia de registro ou de indeferimento.

---

## English

TrademarkIQ helps companies and IP firms compare trademark records in Brazil and abroad. Check Brazilian INPI filings and weekly gazette updates for foreign clients, or screen names in overseas markets for Brazilian businesses. Coverage and update dates vary by source. The MCP connector brings these records into your AI agent.

### Why it is different

- **Finished reports, not loose data**: the analyses come back as a TrademarkIQ report, with a conclusion, tables, the images of the marks and designs, a link to open in the browser and a PDF, in the language of your account (English, Portuguese or Spanish).
- **The complete INPI database**, with phonetic search, refreshed with every gazette issue.
- **An international database**: the Americas, Europe and the Madrid System registers, with similar marks, each country's market month by month, and the date up to which each country's data is current.
- **Brazil and abroad, connected**: foreign filings at INPI by country of origin and filing route, and which Brazilian firms work with which foreign firms.
- **Risk and viability**: class-by-class conflict analysis, Nice classification from a business description and a registration viability diagnosis. Outside Brazil, each prior trademark in force gets a conflict score from 0 to 100, per country and overall.
- **Litigation across the whole judiciary**: trademark lawsuits from all six federal regional courts (TRFs) and the state courts of justice (TJs) of practically every state, plus the superior courts, with statistics by court, and the case law (rulings) of the STJ and STF.
- **Patents and industrial designs**: search, full record, claims and the portfolio of any holder, in Brazil and abroad.
- **Your whole portfolio**: on a Company or firm account, representatives, clients, history, financial, designs, contracts, software, conflicts, threats, international coverage and court cases, each with its own daily allowance per plan. Each account sees only what is assigned to it.
- **Guided filing in TradeLink**: runs a client's trademark filing step by step (applicant data, classes, prior trademarks, viability and report) and returns the client portal link, the PIN, the verification link and the QR code; the case is saved in your TradeLink.
- 76 tools, 71 read-only. Five tools can write at your request. TradeLink saves guided filing cases and can email the client on request. Feedback opens a support ticket. Three CRM tools log activities, update deals or create proposals after you confirm a preview.
- **Talk to the team without leaving the conversation**: a question, a problem, a suggestion or interest in a plan for a firm or a company; the team replies by e-mail.

### What you can ask

- "Is the name Aurora Café already registered at INPI for a coffee shop?"
- "Which Nice classes do I need to open an online store for natural cosmetics?"
- "What is the conflict risk of the mark Vertice in class 35?"
- "Are there marks similar to Vertice in Europe and the United States?"
- "Which countries file the most trademarks in Brazil?"
- "Which industrial designs did Ambev file in 2025, and in which Locarno classes?"
- "Which lithium battery patents have been granted in Brazil, and who filed them?"
- "Summarise my company's portfolio: trademarks, designs, software and contracts."
- "Which of my firm's clients have marks expiring in the next 90 days?"
- "How do the TRF2 and the TJSP treat lawsuits to annul a trademark registration?"

### Tools

- **Your account:** `my_account` (plan, available tools and calls left today, in your language)
- **Logo for reports:** `trademarkiq_logo` (official TrademarkIQ logo, light-background, dark-background and icon versions)
- **Report guide:** `report_guide` (how to build the trademark diagnosis for a client or the market study: questions, tools, layout and rules)
- **Guided filing (TradeLink):** `tradelink_guided_filing` (opens and runs the case in your TradeLink; requires TradeLink in the plan)
- **Talk to the team:** `send_feedback` (sends your message to the TrademarkIQ team and returns the ticket number; on any plan, without using your allowance)
- **Search and registration:** `search_trademarks`, `trademark_details`, `get_trademark_logo`, `classify_activity`, `nice_classes`, `digital_presence`, `manual_and_law`
- **Industrial designs:** `search_designs`, `design_details`, `designs_by_holder`
- **Patents:** `search_patents`, `patent_details`, `patent_text`, `company_patents`, `search_patents_international`, `patent_international` (international ones on the Enterprise plan)
- **Risk and viability:** `analyze_collision`, `viability_diagnosis`, `screen_names` (several names across several countries at once)
- **Owners:** `holder_trademarks` (report of the trademarks of a company)
- **Legal brief:** `legal_brief` (the assistant writes the analysis and TrademarkIQ assembles the document with the data of the cases)
- **International:** `international_analysis`, `market_by_country`, `data_freshness_by_country`, `brazil_filing_origin`, `attorney_ranking`, `firm_profile`, `international_relations`
- **Market and TIQ index:** `query_tiq_index`, `dimension_values`, `tiq_ranking`, `market_report`
- **Gazette (RPI):** `rpi_issues`, `rpi_summary`, `rpi_dispatches`
- **Court cases and case law:** `search_ip_cases`, `ip_case`, `case_law_statistics`, `ip_case_law`
- **Company and firm portfolio (the whole portfolio):** `account_representatives`, `account_clients`, `account_history`, `account_financials`, `account_designs`, `account_contracts`, `account_software`, `account_conflicts`, `account_threats`, `account_international`, `account_litigation`
- **Firm business (CRM linked to the account):** `crm_summary`, `crm_funnel`, `crm_services`, `crm_team`, `crm_opportunities`, `crm_find_deals`, `crm_deal`, `crm_deals_at_risk`, `crm_meeting_prep`, `crm_followup_context`, `crm_weekly_report`, `crm_log_activity`, `crm_update_deal`, `crm_build_proposal`
- **Connected account's portfolio:** `my_portfolio`, `portfolio_summary`, `portfolio_events`, `portfolio_critical`, `portfolio_deadlines`, `latest_rpi_collisions`, `portfolio_disputes`

Tool names are in Portuguese; the assistant answers in your language.

### Disclaimer

Analyses are risk assessments based on public data. They are not legal advice nor a guarantee that a mark will be registered or refused.

---

## MCP server / Servidor MCP

- URL: `https://mcp.trademarkiq.com.br`
- Transport / Transporte: streamable HTTP
- Auth / Autenticação: OAuth with a TrademarkIQ account (dynamic client registration accepted)

```json
{
  "mcpServers": {
    "trademarkiq": {
      "type": "streamable-http",
      "url": "https://mcp.trademarkiq.com.br"
    }
  }
}
```

The manifest is in [`plugin.json`](plugin.json) and the server config in [`mcp.json`](mcp.json).

## Licença / License

Os arquivos deste repositório (manifestos, configuração e documentação) são distribuídos sob a [licença MIT](LICENSE). A licença **não** se estende ao serviço TrademarkIQ, às bases de dados nem ao acesso à API, que seguem os próprios termos e exigem autenticação com uma conta TrademarkIQ.

The files in this repository (manifests, configuration and documentation) are distributed under the [MIT license](LICENSE). The license does **not** extend to the TrademarkIQ service, its databases or API access, which are governed by their own terms and require authentication with a TrademarkIQ account.

## Links

- Website: https://trademarkiq.com.br
- Support / Suporte: https://trademarkiq.com.br/contato
- Privacy / Privacidade: https://trademarkiq.com.br/politica-de-privacidade
- Terms / Termos de uso: https://trademarkiq.com.br/termos-de-uso

## Skills de relatório / Report skills

A pasta `skills/` traz onze skills prontas, com o logotipo oficial em `assets/`:

- `trademarkiq-propriedade-intelectual`: a skill geral. Faz o assistente consultar o TrademarkIQ sempre que a conversa tocar em marcas, patentes, desenhos industriais, registro, nome de empresa ou produto, concorrentes ou entrada em outro país, e indica a ferramenta certa para cada pergunta.
- `trademarkiq-diagnostico-de-marca`: relatório de diagnóstico de viabilidade de uma marca para cliente, no Brasil ou noutro país (PDF de 3 páginas).
- `trademarkiq-estudo-de-mercado`: estudo de mercado de marcas em uma página (país, setor, classe, América Latina, escritórios).
- `trademarkiq-relatorio-de-carteira`: relatório periódico de uma carteira (situação, prazos, despachos recentes, conflitos, contencioso, exterior).
- `trademarkiq-boletim-da-rpi`: boletim de uma edição da RPI, com o que tocou na carteira e os prazos que começaram a correr.
- `trademarkiq-dossie-de-titular`: dossiê de propriedade intelectual de uma empresa ou pessoa (marcas, patentes, desenhos, procuradores, litígios, exterior).
- `trademarkiq-parecer-de-colidencia`: análise comparativa entre duas marcas, com fundamentos para oposição, recurso, nulidade ou convivência.
- `trademarkiq-painel-do-escritorio`: painel de gestão do escritório (negócio no CRM e carteira no INPI).
- `trademarkiq-relatorio-de-patentes`: relatório de patentes de uma empresa ou de uma tecnologia.
- `trademarkiq-orientacao-de-processo`: onde o processo está, o que o despacho significa, o prazo e os caminhos, com base no Manual de Marcas do INPI e na Lei 9.279/1996.
- `trademarkiq-registro-guiado`: conduz o registro guiado de marca no TradeLink, etapa por etapa, até o relatório, e entrega o link do portal do cliente, o PIN e o QR para compartilhar.

Em assistentes que aceitam skills (por exemplo o Claude), instale a pasta da skill ou o respectivo ZIP. Nos demais, o conector entrega o mesmo conteúdo pela ferramenta `report_guide` e o logotipo por `trademarkiq_logo`.

The `skills/` folder ships eleven ready-made skills, with the official logo in `assets/`: a general intellectual property skill (the assistant consults TrademarkIQ whenever the conversation touches trademarks, patents, designs, registration, naming, competitors or entering another country), guided trademark filing in TradeLink, trademark viability diagnosis, market study, portfolio report, RPI bulletin, holder dossier, comparative analysis of two trademarks, IP firm dashboard, patent report, and case guidance grounded in the INPI Trademark Manual and Lei 9.279/1996. In assistants that support skills (Claude, for example), install the skill folder or its ZIP. Elsewhere, the connector serves the same content through the `report_guide` tool and the logo through `trademarkiq_logo`.
