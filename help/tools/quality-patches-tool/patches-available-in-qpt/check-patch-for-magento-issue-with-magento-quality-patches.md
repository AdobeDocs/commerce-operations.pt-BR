---
title: Verifique o problema do Adobe Commerce com a Ferramenta de correções de qualidade
description: Este artigo fornece uma visão geral da Ferramenta de correções de qualidade (QPT) e links para recursos que explicam como usá-la.
feature: Tools and External Services
role: Admin
exl-id: 4d651c3c-95ad-4b53-bf77-92758acb795d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: 618ab558-d6ad-5352-99d6-d5702c6fdf80
    internal-label: Tools and External Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: a3013213045d429e3534415b035c1967d5f57d72
workflow-type: tm+mt
source-wordcount: '456'
ht-degree: 0%
---
# Verifique o problema do Adobe Commerce com a Ferramenta de correções de qualidade

Este artigo fornece uma visão geral da Ferramenta de correções de qualidade (QPT) e links para recursos que explicam como usá-la.

## Produtos e versões afetados

* Adobe Commerce local, todas as [versões com suporte](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)
* Adobe Commerce na infraestrutura em nuvem, todas as [versões com suporte](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)

## O que é a Ferramenta de correções de qualidade

A [Ferramenta de Patches de Qualidade](https://github.com/magento/quality-patches) (QPT) são patches individuais desenvolvidos pela Adobe e pela comunidade da Magento Open Source.

Ele permite:

* aplicar patches de qualidade incluídos no pacote
* reverter patches aplicados anteriormente
* veja as informações gerais sobre patches de qualidade disponíveis para a versão instalada do Adobe Commerce.

Este é um exemplo da tabela de status que você pode obter para visualizar os patches disponíveis:

![Tabela de status da Ferramenta de Patches de Qualidade mostrando os patches disponíveis e seu status de instalação](/help/assets/tools/status_table.png)

A ferramenta tem como objetivo permitir que você faça o autoatendimento com patches para problemas que possam ocorrer com o Adobe Commerce ou aplique facilmente patches sugeridos pelo suporte da Adobe Commerce.

>[!NOTE]
>
>O QPT é apenas para correções de qualidade. Os patches de segurança estão disponíveis na [Central de Segurança da Magento](/help/release/release-notes/overview.md).

## Patches disponíveis na Ferramenta de patches de qualidade

Consulte a [Ferramenta de Patches de Qualidade](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=pt-BR) em nossa documentação do desenvolvedor para obter a lista de patches disponíveis.

## Como instalar e usar a Ferramenta de correções de qualidade

Os comandos de instalação e uso são diferentes para o Adobe Commerce no local e o Adobe Commerce na infraestrutura em nuvem, porque para a nuvem o pacote QPT está incluído no pacote ece-tools.

### Como instalar e usar o QPT para Adobe Commerce no local

Consulte o [Guia de Atualização de Software > Patches](/help/tools/quality-patches-tool/usage.md) em nossa documentação do desenvolvedor para obter detalhes sobre como instalar e usar o QPT para aplicar e reverter patches.

### Como instalar e usar o QPT para Adobe Commerce na infraestrutura em nuvem

Consulte [Nuvem para Adobe Commerce > Aplicar patches](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) em nossa documentação do desenvolvedor para obter detalhes sobre como instalar e usar o QPT para aplicar e reverter patches no Adobe Commerce na infraestrutura em nuvem.

## Leitura relacionada

* Notas de versão da Ferramenta de correções de qualidade {#quality-patches-tool-release-notes}
  * [Notas de versão da Ferramenta de correções de qualidade v1.0.3-1.0.26](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-0-x.md)
  * [Notas de versão da Ferramenta de correções de qualidade v1.1.0-1.1.X](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-1-x.md)
* [Como aplicar os patches do compositor fornecidos pelo Adobe](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/how-to-apply-a-composer-patch-provided-by-magento) no _Guia de Ferramentas e Suporte da Adobe_.
