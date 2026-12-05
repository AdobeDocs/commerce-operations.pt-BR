---
title: 'Visão geral: [!DNL Quality Patches Tool] (QPT) v1.1.86'
description: Esta subseção fornece uma descrição detalhada dos problemas corrigidos pelos patches disponíveis no [!DNL Quality Patches Tool] (QPT) v1.1.86.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 3d633a3d9e4b54bb03796e3732607abdeaa72304
workflow-type: tm+mt
source-wordcount: '658'
ht-degree: 0%
---
# Visão geral: [!DNL Quality Patches Tool] (QPT) v1.1.86

Esta subseção fornece uma descrição detalhada dos problemas corrigidos pelos patches disponíveis no [!DNL Quality Patches Tool] (QPT) v1.1.86.

O QPT v1.1.86 inclui os seguintes patches:

1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)**: corrige o problema em que atualizar a página ao criar um pedido no Administrador adiciona a mesma SKU várias vezes.
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)**: Corrige o problema em que visualizar ou editar **[!UICONTROL Category Permissions]** para uma categoria com muitas permissões pode fazer com que o navegador pare de responder.
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)**: Corrige o problema em que visualizar ou salvar um RMA no Administrador não exibe o número de RMA no relatório **[!UICONTROL Action Logs]**.
1. **[ACP2E-5057](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5057.md)**: corrige o problema em que [!DNL GraphQL] consultas de produtos de pacotes retornam preços de opções de pacotes globais em vez de preços específicos de sites quando **[!UICONTROL Catalog Price Scope]** está definido como **[!UICONTROL Website]**.
1. **[ACP2E-5094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5094.md)**: corrige o problema em que os carregamentos de página são significativamente mais lentos quando uma variável de ambiente `MAGENTO_DC_*` é definida.
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)**: corrige o problema em que a mensagem de indisponibilidade de estoque nem sempre é exibida na página do produto quando o carrinho do comprador já contém a quantidade total disponível.
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)**: corrige o problema em que uma regra de merchandising de categoria não pode combinar condições AND com uma condição que corresponde a qualquer um dos vários valores.
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)**: corrige o problema em que a remoção de um produto incluído em um pacote do Catálogo Compartilhado de uma empresa deixa o produto do pacote no carrinho de compras e causa um erro no carrinho e durante o check-out.
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)**: corrige o problema em que a visualização do [!DNL Page Builder] não é renderizada quando o cache do **[!UICONTROL Translations]** está desabilitado.
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)**: corrige o problema em que um usuário Administrador restrito a sites específicos não pode excluir clientes quando um cliente em outro site tem a mesma ID que o usuário Administrador.
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)**: corrige o problema em que eventos de comércio eletrônico enviados para o Google Analytics 4 por meio do Google Tag Manager usam o formato Universal Analytics e omitem vários eventos de check-out.
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)**: Corrige o problema em que mover uma categoria na árvore de categorias exibe o erro &quot;Houve um erro de movimentação de categoria&quot; ou demora vários minutos para ser concluído quando o repositório tem muitas regravações de URL.
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)**: corrige o problema em que determinadas solicitações da API REST entram em um loop infinito quando o cache de tipos e atributos de EAV está desabilitado.
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)**: corrige o problema em que a alternância de **[!UICONTROL In-Store Delivery]** para outro método de entrega não limpa o endereço de armazenamento associado do carrinho.
1. **[ACP2E-5254](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5254.md)**: corrige o problema em que os produtos adicionados a uma lista de requisições não aparecem quando um cliente abre a lista até que o cache seja limpo.
1. **[ACP2E-5221](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5221.md)**: corrige o problema em que o indexador **[!UICONTROL Catalog Product Permissions]** demora significativamente mais quando o **[!UICONTROL Quick Order]** é habilitado em instalações com muitas lojas e grupos de clientes.
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)**: Corrige o problema em que os usuários Administradores sem a permissão **[!UICONTROL Edit Product Status]** veem o erro de substituição *null como matriz* ao abrir a página **[!UICONTROL Add Product]** no PHP 8.5.
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)**: corrige o problema em que um cliente recém-registrado que usa o mesmo endereço para remessa e cobrança em seu primeiro pedido vê esse endereço listado duas vezes durante o próximo check-out.
1. **[ACP2E-5268](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5268.md)**: corrige o problema em que a criação de um produto configurável falha quando **[!UICONTROL Enable Frontend Resize]** está definido como **[!UICONTROL No]**.
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)**: corrige o problema em que os clientes encontram um erro ao entrar enquanto o **[!UICONTROL Category Permissions]** está habilitado.
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)**: corrige o problema em que o processamento de importação de produtos gera o erro *Aviso: Chave de matriz indefinida &quot;apply_to&quot;* quando muitas operações de importação de produtos são criadas.
1. **[ACP2E-5295](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5295.md)**: corrige o problema em que a reindexação paralela de preços de produtos falha com o erro `Fail in child process` quando executada após o indexador **[!UICONTROL Inventory]** no mesmo processo.
1. **[ACP2E-5298](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5298.md)**: corrige o problema em que os usuários administradores com acesso somente para visualização às regras de preço do carrinho podem gerar ou excluir códigos de cupom.
1. **[ACP2E-5333](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5333.md)**: Corrige o problema em que a atualização de um segmento de cliente com uma condição **[!UICONTROL Total Number of Orders]** que usa o operador **[!UICONTROL is not]** e um valor de um ou mais falha com o erro *Operador desconhecido especificado*.
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)**: corrige o problema em que os clientes recebem emails de confirmação de pedido duplicados para o mesmo pedido.

Use o menu à esquerda para navegar até uma página de patch específica.
