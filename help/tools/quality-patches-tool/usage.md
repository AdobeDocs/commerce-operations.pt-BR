---
title: Instalação e uso
description: Saiba como usar a Ferramenta de correções de qualidade para revisar, aplicar, reverter e gerenciar correções de qualidade para o Adobe Commerce.
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# Instalação e uso

O [[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) (QPT) fornece uma coleção com curadoria de correções de qualidade desenvolvidas pela Adobe e pela comunidade Magento Open Source. Use o QPT para revisar, aplicar, reverter e gerenciar patches para sua instalação do Adobe Commerce ou Magento Open Source.

A QPT complementa o ciclo regular de lançamento do Adobe Commerce distribuindo um conjunto focado de correções selecionadas para um amplo impacto na base de comerciantes, fora das versões programadas dos produtos. Correções de erros individuais podem não estar disponíveis por meio do QPT, e a disponibilidade de patches varia de acordo com a versão do Adobe Commerce. Se um patch não estiver disponível, ele não indicará necessariamente que o problema é incompatível.

O QPT é destinado à resolução de problemas direcionados, não à manutenção contínua. Para obter uma estratégia de correção de qualidade a longo prazo, atualize para a versão mais recente compatível do Adobe Commerce. Os patches QPT tratam de problemas de qualidade e não substituem as atualizações de segurança necessárias. Antes de aplicar um patch, mantenha sua instalação atualizada com a versão de patch de segurança aplicável e siga a [política de patch de segurança da Adobe Commerce](/help/release/security-patching-policy.md).

A QPT não substitui atualizações do Adobe Commerce, procedimentos de atualização de segurança ou desenvolvimento personalizado.

Assista ao [vídeo técnico](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=pt-BR) para saber como usar a Ferramenta de correção de qualidade.

>[!INFO]
>
>Consulte [Aplicar patches individuais](#apply-individual-patches) para obter instruções sobre como aplicar patches aos seus projetos do Adobe Commerce.
>Consulte [[!DNL Quality Patches Tool]: Pesquise por patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=pt-BR) para exibir patches lançados e suas versões do Adobe Commerce com suporte.

>[!WARNING]
>
>A aplicação de um grande número de patches pode aumentar a complexidade da base de código e dificultar atualizações futuras. Quando possível, atualize para uma versão compatível do Adobe Commerce em vez de depender de vários patches individuais.

## Instalar

Para o Adobe Commerce na infraestrutura em nuvem, o pacote `magento/quality-patches` está incluído no pacote ECE-Tools. Para implantações locais e Magento Open Source, adicione o pacote ao seu projeto.

Antes de instalar o pacote em uma implantação local ou em um projeto do Magento Open Source, instale o [[!DNL Git]](https://github.com/git-guides/install-git) ou o [Patch](https://man7.org/linux/man-pages/man1/patch.1.html). Em seguida, adicione o pacote do Composer `magento/quality-patches` a `composer.json`:

```shell
composer require magento/quality-patches
```

## Exibir patches individuais

Para exibir os patches disponíveis para a sua versão do Adobe Commerce:

```shell
./vendor/bin/magento-patches status
```

Exemplo de saída:

| ID | Título | Tipo | Status | Detalhes |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | O FPC está sendo desabilitado durante implantações | Opcional | Não aplicado | Componentes afetados:<br> - magento/module-page-cache |
| MCLOUD-5650 | Reter a configuração de implantação após a leitura do arquivo | Opcional | Não aplicado | Componentes afetados:<br> - magento/framework |
| MCLOUD-5684 | A paginação não está funcionando - product_list_limit=all | Opcional | Não aplicado | Componentes afetados: - magento/module-elasticsearch |
| MCLOUD-5837 | Corrigir problema do balanceador de carga | Obsoleto | Aplicado | Substituição recomendada: MC-1 <br> Componentes afetados: - magento/framework |
| PACOTE-2554 | Definir erro de informações de pagamento | Opcional | Não aplicado | Componentes afetados: <br>- amzn/amazon-pay-module |
| MC-1 | Corrige o problema 1 | Opcional | Aplicado | Componentes afetados: <br> - magento/module-cms |
| MC-2 | Corrige o problema 2 | Opcional | Não aplicado | Componentes afetados: <br> - magento/module-cms |
| MC-3 | Corrige o problema 3 | Opcional | Não aplicado | Patches necessários:<br> - MC-2 <br>Componentes afetados: <br>- magento/module-cms |
| MC-3-V2 | Correção atualizada para o problema 3, substitui o patch MC-3 | Opcional | N/D | Componentes afetados: <br>- magento/module-cms |

Adobe Commerce 2.3.5

Os patches disponíveis são determinados por:
- A versão do Adobe Commerce instalada.
- A versão instalada do QPT.
- Requisitos de compatibilidade de patch.

### Tipos de patch

| Tipo | Descrição |
|--- |--- |
| Opcional | Todos os patches do pacote [!DNL Quality Patches Tool] e do [Guia de Infraestrutura do Commerce on Cloud > Aplicar patches](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=pt-BR) são opcionais para instalações do Adobe Commerce. |
| Obsoleto | Um patch que não é mais recomendado para uso e que normalmente foi substituído por um patch alternativo. Se você tiver aplicado o patch, recomendamos que o reverta. Após a reversão do patch, ele é removido da tabela de status. |

### Status do patch

| Status | Descrição |
|--- |--- |
| Aplicado | O patch foi aplicado. |
| Não aplicado | O patch não foi aplicado. |
| N/D | O status do patch não pode ser determinado devido a conflitos. |

### Detalhes do patch

| Detalhe | Descrição |
|--- |--- |
| Componentes afetados | Os módulos do Adobe Commerce afetados pelo problema. |
| Patches necessários | Patches que devem ser aplicados para que o patch selecionado funcione corretamente. |
| Substituição recomendada | Um patch que é uma substituição recomendada de um patch obsoleto. |

## Aplicar patches individuais {#apply-individual-patches}

>[!WARNING]
>
>Teste patches em um ambiente de desenvolvimento ou de preparo antes de implantar na produção. Crie um backup antes de aplicar os patches. Consulte [Fazer backup e reverter sistema de arquivos, mídia e banco de dados](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=pt-BR).

Antes de aplicar um patch, analise a descrição do patch para determinar se o problema afeta seu ambiente.

Para aplicar um único patch, execute o seguinte comando, onde `ACP2E-XXXX` é a ID do patch especificada na tabela de status:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

Também é possível aplicar vários patches separando IDs de patch com espaços:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

Depois de aplicar um patch, limpe o cache antes de validar as alterações:

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>Depois de atualizar para uma nova versão do Adobe Commerce, reaplique os patches que não estão incluídos nessa versão. Consulte [Reaplicar patches após uma atualização](#re-apply-patches-after-an-upgrade). Antes de atualizar, a Adobe recomenda manter um registro dos patches aplicados ao projeto. Este registro pode ajudar a identificar quaisquer patches que precisem ser reaplicados após a atualização.

## Reverter patches individuais

>[!WARNING]
>
>Teste a reversão de patch em um ambiente de desenvolvimento ou de preparo antes de implantar na produção. Crie um backup antes de reverter os patches. Consulte [Fazer backup e reverter sistema de arquivos, mídia e banco de dados](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=pt-BR).

Para reverter um único patch, execute o seguinte comando, onde `ACP2E-XXXX` é a ID do patch especificada na tabela de status:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

Para reverter vários patches:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

Para reverter todos os patches aplicados:

```shell
./vendor/bin/magento-patches revert --all
```

Depois de reverter os patches, limpe o cache antes de validar as alterações:

```shell
./bin/magento cache:clean
```

## Atualizar QPT

A Adobe lança periodicamente novos patches individuais. Para acessar patches recém-lançados, atualize o [!DNL Quality Patches Tool] para a versão mais recente:

```shell
composer update magento/quality-patches
```

Para exibir patches recém-disponíveis, execute:

>[!TIP]
>
>Os patches adicionados na versão mais recente são exibidos na parte inferior da tabela.

```shell
./vendor/bin/magento-patches status
```

## Reaplicar patches após um upgrade {#re-apply-patches-after-an-upgrade}

Depois de atualizar o Adobe Commerce, reaplique os patches que não estão incluídos na versão atualizada.

1. Atualize o [!DNL Quality Patches Tool]:

   ```shell
   composer update magento/quality-patches
   ```

1. Revise o registro de patches aplicados anteriormente que você manteve antes da atualização. Consulte a recomendação em [Aplicar patches individuais](#apply-individual-patches).

1. Aplique os patches que ainda forem necessários:

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   Aplicar patches individualmente pode facilitar a validação e a solução de problemas.

1. Limpe o cache:

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >Quando você executa o comando `status`, os patches incluídos na nova versão não são mais exibidos na tabela de patches disponíveis.

## Logs

O [!DNL Quality Patches Tool] registra todas as operações no arquivo `<Commerce_root>/var/log/patch.log`.
