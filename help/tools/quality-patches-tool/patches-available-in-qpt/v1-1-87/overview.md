---
title: 'Visão geral: [!DNL Quality Patches Tool] (QPT) v1.1.87'
description: Esta subseção fornece uma descrição detalhada dos problemas corrigidos pelos patches disponíveis no [!DNL Quality Patches Tool] (QPT) v1.1.87.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 5623ad9b0cf590284a92b1bdb3a232f33aa37d8b
workflow-type: tm+mt
source-wordcount: '758'
ht-degree: 0%
---
# Visão geral: [!DNL Quality Patches Tool] (QPT) v1.1.87

Esta subseção fornece uma descrição detalhada dos problemas corrigidos pelos patches disponíveis no [!DNL Quality Patches Tool] (QPT) v1.1.87.

O QPT v1.1.87 inclui os seguintes patches:

1. **AC-17867**: corrige o problema em que as configurações de cache herdadas [!DNL Redis], [!DNL Valkey], arquivo e L1/L2 param de funcionar após a atualização para o Adobe Commerce 2.4.9.
1. **ACP2E-5167**: corrige o problema em que o indexador [!DNL Customer Grid] é invalidado durante a implantação, mesmo quando sua configuração não foi alterada, acionando uma reindexação completa desnecessária.
1. **ACP2E-5252**: corrige o problema em que salvar um produto para uma exibição de loja específica como um usuário Administrador com permissões limitadas pode desabilitar o produto, mesmo que seu status esteja configurado no escopo global e não tenha sido alterado.
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**: corrige o problema em que a adição de um produto ao carrinho é lenta para clientes que usam Catálogos Compartilhados, especialmente em lojas com grandes catálogos de produtos ou muitas atribuições de Catálogos Compartilhados.
1. **ACP2E-5278**: corrige o problema em que a exportação de grandes conjuntos de dados para [!DNL Advanced Reporting] falha.
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**: corrige o problema em que a mutação do GraphQL updateCustomerV2 demora mais para responder à medida que a contagem de endereços salvos de um cliente aumenta, mesmo quando a atualização altera apenas um campo de conta.
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**: Corrige o problema em que um erro de descontinuação do PHP 8.5 aparece ao criar ou editar uma alíquota de imposto.
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**: corrige o problema em que uma atualização parcial de conta de cliente por meio da API redefine os atributos do cliente com valores padrão, mesmo quando esses atributos não estão incluídos na solicitação.
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**: corrige um problema em que visitantes convidados correspondentes a um Segmento de Cliente causavam fragmentação desnecessária do Cache de Página Completa.
1. **ACP2E-5375**: corrige o problema em que atualizações simultâneas em assinaturas para a mesma tabela de banco de dados podem falhar com um deadlock do banco de dados ou um *gatilho já existe* erro.
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**: corrige o problema em que a visualização de um modelo de email com variáveis gera um erro.
1. **ACP2E-5390**: corrige problemas com o gerenciamento de URLs de categoria, incluindo caminhos desatualizados de URLs de armazenamento após alterações de chave de URL, atualizações incorretas de caminho de URL ao redefinir chaves de URL para **[!UICONTROL Use Default Value]**, falhas ao mover categorias em armazenamentos com um grande número de substituições de URL e recálculos de caminho de URL ausentes para categorias movidas e suas subcategorias.
1. **ACP2E-5326**: corrige o problema em que a reversão da chave de URL de uma categoria pai para seu valor padrão em uma exibição de repositório deixa caminhos de URL de subcategoria substituídos, mesmo quando correspondem aos valores usados para todas as exibições de repositório, a menos que uma subcategoria tenha sua própria substituição de chave de URL.
1. **ACP2E-5411**: corrige o problema em que os tokens de acesso ativos de um usuário da empresa são revogados inesperadamente quando salvam as informações da conta.
1. **ACP2E-5441**: corrige o problema em que os preços dos produtos GraphQL são retornados sem impostos quando **[!UICONTROL Display Product Prices in Catalog]** e **[!UICONTROL Display Shipping Amount]** são definidos como `Including Tax`.
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**: corrige o problema em que os clientes não podem concluir o check-out de produtos quando o **[!UICONTROL Manage Stock]** está desabilitado durante o processamento de pedido simultâneo.
1. **ACP2E-5477**: corrige o problema em que a atualização de um catálogo compartilhado pode resultar em um tempo limite de espera de bloqueio enquanto as permissões de categoria são processadas simultaneamente.
1. **ACP2E-5496**: corrige o problema em que o check-out exibe a taxa de remessa original em vez do valor de remessa negociado de US$ 0,00 no resumo do pedido de uma cotação negociável.
1. **ACP2E-5498**: corrige o problema em que as solicitações do GraphQL para definir endereços de cobrança ou de remessa em um carrinho são rejeitadas quando o número de telefone é omitido, mesmo quando **[!UICONTROL Show Telephone]** está definido como `Optional`.
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**: Corrige o problema em que a alternância de um indexador de **[!UICONTROL Update on Save]** para **[!UICONTROL Update by Schedule]** falha com um erro de que uma tabela de log de alterações necessária está ausente.
1. **ACP2E-5522**: corrige o problema em que a mutação do GraphQL `updateCustomerV2` não salva os valores de atributos personalizados do cliente para clientes em sites não padrão quando o cabeçalho `X-Adobe-Company` é incluído na solicitação.
1. **ACP2E-5532**: corrige o problema em que as operações do carrinho do GraphQL respondem lentamente em lojas que têm muitos segmentos de clientes e descontos de regra de preço de carrinho com base em segmentos de clientes e não são atualizadas quando os produtos qualificados são adicionados ou removidos do carrinho.
1. **ACP2E-3493**: corrige o problema em que as aspas persistentes expiradas não são apagadas quando o trabalho cron `persistent_clear_expired` é executado.
1. **ACP2E-5547**: Corrige o problema em que uma regra de preço de catálogo reduz o preço de um produto a zero quando um atributo de produto está explicitamente vazio para uma exibição de loja.
1. **ACP2E-5550**: corrige o problema em que as variantes de produtos configuráveis não recebem todos os descontos de regra de preço de catálogo correspondentes quando as regras têm prioridades iguais.
1. **ACP2E-5240**: corrige o problema em que algumas reservas de estoque não são apagadas quando ocorre um erro durante o posicionamento do pedido.
1. **AC-15054**: corrige o problema em que produtos não atribuídos ao site atual ainda podem ser adicionados ao carrinho e comprados.

Use o menu à esquerda para navegar até uma página de patch específica.
