---
title: Política de Patches de Segurança
description: Saiba mais sobre patches de segurança mensais do Adobe Commerce, correções críticas de segurança isoladas e patches de segurança isolados, e como aplicar cada atualização.
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 0%
---
# Política de patch de segurança

A partir de janeiro de 2027, a Adobe Commerce fornecerá correções de segurança de acordo com os estágios do ciclo de vida de cada linha de versão:

- **Suporte padrão ou estendido:** versões mensais de patches de segurança cumulativos (`-pN`), entregues pelo Composer. Quando há uma vulnerabilidade crítica com uma alta pontuação do Common Vulnerability Scoring System (CVSS), a Adobe também lança correções críticas de segurança isoladas opcionais.
- **Período de transição somente segurança:** Patches de segurança limitados, não cumulativos e isolados para o Adobe Commerce 2.4.4 e 2.4.5, disponíveis apenas durante o [período de transição somente segurança](lifecycle-policy.md#security-only-transitional-period) de cada linha de versão, após o término do suporte estendido. O Adobe Commerce 2.4.6 recebe apenas versões de segurança `-pN` durante seu período de transição.

## Versões mensais de patch de segurança

A partir de janeiro de 2027, a Adobe lançará patches de segurança mensalmente para linhas de lançamento no suporte padrão ou estendido como pacotes do Composer com versão, identificados pelo sufixo `-pN`.

Essas versões cumulativas incluem todos os hotfixes de segurança, conformidade e qualidade lançados anteriormente para a linha de versão aplicável. Os clientes devem atualizar para a versão de patch de segurança mais recente para manter a linha de base de segurança atual.

Os patches de segurança de suporte estendido estão disponíveis apenas para clientes do Adobe Commerce, não para instalações do Magento Open Source.

O Adobe Commerce 2.4.6 continua a receber versões `-pN` somente de segurança de 1º de setembro de 2027 a 31 de maio de 2028, durante seu período de transição somente de segurança, em vez de patches de segurança isolados. A Adobe não fornece novas correções de qualidade para essa linha de versão durante esse período, incluindo correções para bugs funcionais escalonados pelo Suporte da Adobe Commerce.

## Correções críticas de segurança isoladas

A partir de janeiro de 2027, a Adobe lançará [correções críticas de segurança isoladas](versioning-policy.md#isolated-critical-security-fix) mensalmente para as linhas de lançamento no suporte padrão ou estendido quando uma vulnerabilidade tiver uma pontuação de CVSS de 9.0 ou superior. A aplicação deles é opcional, e a versão `-pN` correspondente inclui cada correção. Eles não substituem a atualização para a versão mais recente do `-pN`. Durante o período de transição somente segurança, o Adobe Commerce 2.4.4 e 2.4.5 recebem patches de segurança isolados, enquanto o 2.4.6 recebe versões `-pN` somente segurança.

## Patches de segurança isolados durante o período transitório de segurança apenas

A partir de janeiro de 2027, os patches de segurança isolados estarão disponíveis apenas para o Adobe Commerce 2.4.4 e 2.4.5 durante seus respectivos [períodos de transição somente de segurança](lifecycle-policy.md#security-only-transitional-period), após o fim do suporte estendido.

Um patch de segurança isolado contém apenas o código necessário para resolver uma ou mais vulnerabilidades de segurança específicas, fornecido como um arquivo de diferenciação de código específico em vez de um pacote completo do Composer.

Durante esse período, os patches de segurança isolados substituem versões mensais de `-pN` da linha de versão qualificada. Eles não são cumulativos: cada arquivo contém apenas as correções especificadas, e os clientes devem aplicar todos os arquivos aplicáveis na sequência necessária.

| Linha de versão do Adobe Commerce | Fim do período transitório de garantia apenas |
| --- | --- |
| 2.4.4 | 31 de maio de 2027 |
| 2.4.5 | 31 de maio de 2027 |

O período de transição somente para segurança é uma exceção única e limitada no tempo após o término do suporte estendido de cada linha de lançamento elegível. Ela fornece patches de segurança isolados para o Adobe Commerce 2.4.4 e 2.4.5 e versões `-pN` somente de segurança para o 2.4.6. Nenhum dos métodos de delivery inclui correções de qualidade durante esse período.

## Aplicar atualizações de segurança

Os procedimentos a seguir se aplicam a partir de janeiro de 2027, de acordo com o status de suporte da linha de versão.

### Linhas de versão no suporte padrão ou estendido

1. Revise o [cronograma de lançamento](schedule.md), o boletim de segurança e as notas de versão para sua linha de lançamento.

1. Atualize para a versão mensal mais recente do `-pN` por meio do Composer, seguindo as [instruções de atualização de patch de segurança](../upgrade/implementation/perform-upgrade.md#example---security-patch).

1. Valide a atualização em preparo antes de implantar na produção.

>[!NOTE]
>
>A partir de janeiro de 2027, se não for possível implantar imediatamente a versão cumulativa `-pN`, será possível aplicar a correção de segurança crítica isolada correspondente. A mesma correção está incluída nessa versão do `-pN`.

### Linhas de liberação no período transitório de apenas segurança

Para o Adobe Commerce 2.4.6, atualize para a versão `-pN` somente de segurança mais recente por meio do Composer, seguindo as [instruções de atualização de patch de segurança](../upgrade/implementation/perform-upgrade.md#example---security-patch). Valide a atualização em preparo antes de implantar na produção.

As seguintes instruções de patch de segurança isoladas se aplicam apenas ao Adobe Commerce 2.4.4 e 2.4.5:

1. **Confirmar qualificação.** Verifique se a linha de liberação está dentro do período de transição somente segurança.
1. **Revise o boletim de segurança e as instruções de instalação.** Identifique vulnerabilidades, componentes e pré-requisitos de patch afetados.
1. **Confirme sua versão da linha de base.** Os patches de segurança isolados são testados exclusivamente com a versão de patch de segurança mais recente (a versão mais recente de `-p`) para a linha de versão aplicável. Atualize para essa linha de base antes de aplicar patches isolados.
1. **Verificar correções instaladas.** Use a [Ferramenta de Versão do Commerce](../tools/commerce-version-tool/intro.md) para identificar patches instalados e ausentes. Os clientes da nuvem também devem revisar os [Patches da nuvem para a versão do Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest) instalados antes de aplicar manualmente uma correção que pode já estar incluída.
1. **Aplicar todos os patches ausentes aplicáveis em sequência.** Siga as instruções de instalação e use os arquivos correspondentes às versões dos componentes instalados. Aplicar apenas o patch isolado mais recente não inclui correções anteriores.
1. **Validar e implantar.** Teste no armazenamento temporário, implante por meio do processo normal de alteração e verifique o status do patch resultante.

## Perguntas frequentes

As respostas a seguir explicam como as versões mensais de patches de segurança, correções críticas de segurança isoladas e patches de segurança isolados diferem.

### As linhas de versão compatíveis recebem patches de segurança isolados em 2027?

Não. A partir de janeiro de 2027, as linhas de versão no suporte padrão ou estendido receberão versões de patch de segurança `-pN` cumulativas mensais, além de correções de segurança críticas isoladas opcionais. Até lá, a política de patch de segurança isolada existente permanecerá em vigor, com versões seguindo o [calendário de 2026](schedule.md).

### Como as correções críticas de segurança isoladas diferem dos patches de segurança isolados?

A partir de janeiro de 2027, correções críticas de segurança isoladas fornecerão correções opcionais de atualização única para linhas de versão no suporte padrão ou estendido, e a versão `-pN` correspondente as incluirá. Eles serão lançados somente para vulnerabilidades com uma pontuação de CVSS de 9.0 ou superior. De acordo com essa política, os patches de segurança isolados são apenas para o Adobe Commerce 2.4.4 e 2.4.5 durante seus períodos de transição somente de segurança. Estas duas linhas de versão não recebem nenhuma nova versão `-pN`. Em vez disso, o Adobe Commerce 2.4.6 recebe versões `-pN` somente de segurança durante seu período de transição.

### Cada linha de versão mais antiga recebe patches de segurança isolados?

Não. A partir de janeiro de 2027, a qualificação será limitada ao Adobe Commerce 2.4.4 e 2.4.5 durante seus períodos de transição somente para segurança publicados, após o término do suporte estendido de cada linha de versão.

### Posso esperar por uma versão cumulativa em vez de aplicar patches de segurança isolados?

Para o Adobe Commerce 2.4.4 e 2.4.5, as correções são entregues por meio de patches de segurança isolados, em vez de versões cumulativas mensais do `-pN` durante o período de transição somente para segurança. Não suponha que uma versão cumulativa posterior inclua essas correções para qualquer linha da versão. Aplique todos os patches de segurança isolados aplicáveis ou atualize para uma versão compatível. Em vez disso, o Adobe Commerce 2.4.6 recebe versões `-pN` somente de segurança durante seu período de transição.

### A aplicação de patches de segurança isolados estende o ciclo de vida da minha linha de lançamento?

Não. A aplicação de patches não altera a data final publicada. As versões isoladas de patches de segurança param no final do período de transição somente segurança.

### Essa alteração elimina hotfixes de emergência?

Não. Hotfixes de emergência são um tipo de patch separado regido pela [política de versão do Adobe Commerce](versioning-policy.md#hotfix). Essa alteração se refere ao delivery de atualizações de segurança programadas.

## Recursos relacionados

- [política de ciclo de vida do Adobe Commerce](lifecycle-policy.md)
- [Política de versão do Adobe Commerce](versioning-policy.md)
- [Programação de lançamento de patches](schedule.md)
- [Ferramenta de versão do Commerce](../tools/commerce-version-tool/intro.md)
- [Boletins e conselhos de segurança do Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
