---
title: Programação de lançamento de patches
description: Saiba quando a Adobe planeja lançar patches de segurança mensais, correções críticas de segurança isoladas e outros patches para cada linha de versão do Adobe Commerce compatível.
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 9fc4df3f46ed65affd2994085f784a795bd3b35d
workflow-type: tm+mt
source-wordcount: '1027'
ht-degree: 3%
---

# Programação de lançamento de patches

A Adobe se esforça continuamente para encontrar o equilíbrio certo entre tornar as atualizações de produtos simples e previsíveis e, ao mesmo tempo, fornecer melhorias aos participantes iniciais mais rapidamente (consulte [política de controle de versão](versioning-policy.md)).

O objetivo deste cronograma é fornecer datas para quando a Adobe planeja anunciar o lançamento de [patches](versioning-policy.md#patch-release) para cada linha de lançamento com suporte do aplicativo Adobe Commerce PHP principal. As versões de correção são oportunidades de atualizar a base de código principal para manter sua plataforma segura, confiável e eficiente.

>[!NOTE]
>
>Para saber mais sobre novos recursos, infraestrutura em nuvem e versões de extensibilidade, consulte a documentação da versão dos [Serviços da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/release-information/release-notes-all).

Além dos patches de qualidade, segurança e beta agendados listados nesta página, a Adobe fornece acesso a [patches individuais](versioning-policy.md#individual-patch) por meio da [Ferramenta de Patches de Qualidade](../tools/quality-patches-tool/usage.md). A ferramenta permite aplicar, reverter e exibir informações gerais sobre todos os patches individuais disponíveis para a versão instalada do Adobe Commerce.

As versões de patch do Adobe Commerce são lançadas com base nas seguintes diretrizes:

- **Correções críticas de segurança isoladas**— A partir de janeiro de 2027, a Adobe lançará [correções críticas de segurança isoladas](versioning-policy.md#isolated-critical-security-fix) mensalmente para linhas de lançamento no suporte padrão ou estendido. A Adobe emitirá essas correções **somente em meses quando vulnerabilidades críticas com alta pontuação do Sistema de Classificação de Vulnerabilidade Comum (CVSS) precisarem ser corrigidas**. Nenhuma correção crítica de segurança isolada será lançada em meses sem essas vulnerabilidades. Para ajudar a garantir que vulnerabilidades críticas possam ser corrigidas o mais rápido possível, a Adobe lança essas correções isoladas, além das versões &quot;-p&quot; cumulativas de segurança. Os clientes podem aplicá-las prontamente para proteção temporária enquanto se preparam para instalar a versão de segurança cumulativa completa.

- **Patch de segurança isolado**— A partir de janeiro de 2027, os [patches de segurança](versioning-policy.md#isolated-security-patch) individuais e não cumulativos foram lançados somente para o Adobe Commerce 2.4.4 e 2.4.5 durante seus [períodos de transição somente segurança](lifecycle-policy.md#security-only-transitional-period) respectivos, após o término do suporte estendido. Esses patches fornecem correções de segurança limitadas e não incluem correções de qualidade. Os clientes devem estar na versão mais recente do patch de segurança (a versão mais recente do `-p`) para sua linha de lançamento, pois os patches de segurança isolados são testados exclusivamente em relação a essa versão.

- **Patches de segurança**—A partir de janeiro de 2027, [patches de segurança](versioning-policy.md#security-patch-release) (`-p` versões) serão lançados mensalmente para todas as linhas de versão do Adobe Commerce no [suporte padrão ou estendido](lifecycle-policy.md). Esses patches cumulativos incluem todos os hotfixes de segurança, conformidade e qualidade lançados anteriormente para a linha de versão aplicável. Para ajudar a garantir que vulnerabilidades críticas possam ser corrigidas o mais rápido possível, a Adobe lança correções críticas de segurança isoladas, além dos patches de segurança cumulativos, se aplicável.

- **Patch** — Um [patch](versioning-policy.md#patch-release) completo para a linha de versão LTS 2.4.x do Adobe Commerce (período de suporte de 3 anos) é lançado anualmente.


- **Patches do Beta**—Um [patch beta](versioning-policy.md#beta-patch-release) para a linha de lançamento do Adobe Commerce 2.4.x LTS é lançado anualmente.

Consulte os calendários a seguir para obter detalhes. As versões de acordo com a política atual seguem o calendário de 2026. Nenhum patch de segurança isolado foi lançado em novembro ou dezembro de 2026. O calendário de 2027 mostra a cadência mensal de `-pN` que começa em janeiro de 2027.

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

Calendário da versão de 2026 do Adobe Commerce do ![&#x200B; mostrando patches de segurança e patches de segurança isolados por mês, sem patches de segurança isolados lançados em novembro ou dezembro. Segue uma tabela com as mesmas informações.](../assets/release/release-calendar.png)

+++Exibir o calendário de 2026 como uma tabela

| Data de lançamento | Versão | Patches de segurança | Patches de segurança isolados |
| --- | --- | --- | --- |
| Janeiro | Nenhum | Nenhum | Nenhum lançado |
| fevereiro | Nenhum | Nenhum | Nenhum lançado |
| 10 de março | 2.4.9-beta1 | 2.4.8-p4, 2.4.7-p9, 2.4.6-p14, 2.4.5-p16, 2.4.4-p17 | Nenhum |
| Abril de 14 | Nenhum | Nenhum | Nenhum lançado |
| Maio de 12 | 2.4.9 | 2.4.8-p5, 2.4.7-p10, 2.4.6-p15, 2.4.5-p17, 2.4.4-p18 | Nenhum |
| 9 de junho | Nenhum | Nenhum | Nenhum agendado |
| 14 de julho | Nenhum | Nenhum | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 11 de agosto | Nenhum | Nenhum | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 8 de setembro | Nenhum | Nenhum | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 13 de outubro | 2.4.10-alfa | Nenhum | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 10 de novembro | Nenhum | Nenhum | Nenhum patch de segurança isolado lançado. |
| 8 de dezembro | Nenhum | Nenhum | Nenhum patch de segurança isolado lançado. |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

O calendário de versão do ![2027 Adobe Commerce que mostra patches de segurança mensais, correções de segurança críticas isoladas opcionais e patches de segurança isolados para 2.4.4 e 2.4.5. Segue uma tabela com as mesmas informações.](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>O Adobe Commerce `2.4.6-p24` em setembro e `2.4.6-p25` em outubro são versões somente de segurança e não fornecem novas correções de qualidade. O período de transição somente para segurança do 2.4.6 vai de 1º de setembro de 2027 a 31 de maio de 2028.

+++Exibir o calendário de 2027 como uma tabela

Correções críticas de segurança isoladas podem ser liberadas quando aplicável para linhas de versão no suporte padrão ou estendido.

| Data de lançamento | Versão | Patches de segurança | Patches de segurança isolados | Correções críticas de segurança isoladas |
| --- | --- | --- | --- | --- |
| Janeiro de 12 | Nenhum | 2.4.9-p1, 2.4.8-p6, 2.4.7-p11, 2.4.6-p16 | 2.4.5, 2.4.4 | Se aplicável |
| 8 de fevereiro | Nenhum | 2.4.9-p2, 2.4.8-p7, 2.4.7-p12, 2.4.6-p17 | 2.4.5, 2.4.4 | Se aplicável |
| 9 de março | Nenhum | 2.4.9-p3, 2.4.8-p8, 2.4.7-p13, 2.4.6-p18 | 2.4.5, 2.4.4 | Se aplicável |
| 13 de abril | 2.4.10-beta1 | 2.4.9-p4, 2.4.8-p9, 2.4.7-p14, 2.4.6-p19 | 2.4.5, 2.4.4 | Se aplicável |
| Maio de 11 | Nenhum | 2.4.9-p5, 2.4.8-p10, 2.4.7-p15, 2.4.6-p20 | 2.4.5, 2.4.4 | Se aplicável |
| 8 de junho | 2.4.10 | 2.4.9-p6, 2.4.8-p11, 2.4.7-p16, 2.4.6-p21 | Nenhum | Se aplicável |
| 13 de julho | Nenhum | 2.4.10-p1, 2.4.9-p7, 2.4.8-p12, 2.4.7-p17, 2.4.6-p22 | Nenhum | Se aplicável |
| 10 de agosto | Nenhum | 2.4.10-p2, 2.4.9-p8, 2.4.8-p13, 2.4.7-p18, 2.4.6-p23 | Nenhum | Se aplicável |
| 14 de setembro | Nenhum | 2.4.10-p3, 2.4.9-p9, 2.4.8-p14, 2.4.7-p19, 2.4.6-p24 | Nenhum | Se aplicável |
| 12 de outubro | Nenhum | 2.4.10-p4, 2.4.9-p10, 2.4.8-p15, 2.4.7-p20, 2.4.6-p25 | Nenhum | Se aplicável |
| 9 de novembro | Nenhum | Nenhum | Nenhum | Se aplicável |
| 14 de dezembro | Nenhum | Nenhum | Nenhum | Se aplicável |

+++

>[!ENDTABS]

>[!NOTE]
>
>Os patches de suporte estendido estão disponíveis apenas para clientes do Adobe Commerce nas linhas de versão em suporte estendido. A partir de janeiro de 2027, os patches de segurança isolados estarão disponíveis somente para clientes do Adobe Commerce nas linhas de versão no [período de transição somente segurança](lifecycle-policy.md#security-only-transitional-period).

## Canais de notificação de versão

A Adobe notifica os clientes sobre novas versões de patches pelos seguintes canais:

- [Boletins e conselhos de segurança do Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- Email
- Alertas no produto

>[!NOTE]
>
> Para obter as datas de lançamento de cada versão secundária, patch e segurança, e as datas para o fim do suporte regular, consulte [Versões lançadas](/help/release/versions.md).
