---
source-git-commit: 0fa8a885d45d7b1565461de3a74aa619f22fa988
workflow-type: tm+mt
source-wordcount: '482'
ht-degree: 0%
---
# Sobre as versões de patch de segurança do Adobe Commerce

**Correção de erros de segurança**: uma alteração no código do software que resolve um problema de segurança identificado e fornece os resultados esperados em uma área de produto afetada. Essas correções geralmente são compatíveis com versões anteriores.

**Aprimoramento de Segurança**: um aprimoramento de software ou uma alteração de configuração para melhorar a segurança de forma proativa no aplicativo. Esses aprimoramentos de segurança ajudam a lidar com riscos de segurança que afetam a postura de segurança do aplicativo do Adobe Commerce, mas que podem ser incompatíveis com versões anteriores.

Com as versões de patch de segurança, você pode manter seu site mais seguro sem aplicar correções de qualidade e aprimoramentos adicionais contidos em uma versão de patch completa. As versões de patch de segurança são anexadas com &quot;-pN&quot;, onde N é a versão de patch incremental que começa com 1 (por exemplo, 2.3.5-p1). As versões de patch de segurança também podem incluir hotfixes necessários para resolver problemas críticos que afetam o aplicativo Adobe Commerce.

As versões de patch de segurança também podem incluir alterações relacionadas à conformidade que são necessárias para garantir que o aplicativo Adobe Commerce possa atender aos requisitos de conformidade. Essas alterações podem introduzir alterações incompatíveis com versões anteriores e são necessárias para garantir que todas as linhas de versão compatíveis permaneçam compatíveis.

Cada versão de patch de segurança é baseada na versão anterior de patch completo. Ele contém correções de qualidade e segurança da versão anterior do patch e correções de segurança criadas entre a versão anterior do patch completo e a versão do patch de segurança.

{{$include /help/_includes/release-notes/extended-support-policy-note.md}}

## Correção de segurança crítica isolada

Uma correção de segurança crítica isolada é uma correção direcionada, não cumulativa, que contém uma única atualização de segurança para uma vulnerabilidade crítica com uma alta pontuação do CVSS (Common Vulnerability Scoring System). A partir de janeiro de 2027, a Adobe lançará essas correções mensalmente para as linhas de lançamento no suporte padrão ou estendido, mas somente quando essas vulnerabilidades existirem. Você pode usá-los quando não puder implantar imediatamente a versão completa do `-pN`. Uma correção aborda somente a vulnerabilidade especificada e não substitui a atualização para a versão cumulativa mais recente `-pN`. Aplica-se somente à versão `-p` imediatamente anterior da mesma linha de versão.

Durante o período de transição somente para segurança, o Adobe Commerce 2.4.4 e 2.4.5 recebem patches de segurança isolados. O Adobe Commerce 2.4.6 recebe versões `-pN` somente de segurança, sem novas correções de qualidade.

## Patch de segurança isolado

Os patches de segurança isolados são arquivos de patch autônomos e não cumulativos que incluem correções para apenas uma ou mais vulnerabilidades de segurança, sem atualizações de recursos adicionais ou alterações que não sejam de segurança.


A partir de janeiro de 2027, a Adobe lançará patches de segurança isolados apenas para o Adobe Commerce 2.4.4 e 2.4.5, depois que cada linha de lançamento entrar em seu [período de transição somente para segurança](/help/release/lifecycle-policy.md#security-only-transitional-period). As linhas de versão no suporte padrão ou estendido receberão versões de patch de segurança cumulativas mensais. Detalhes sobre as vulnerabilidades são fornecidos no boletim de segurança associado, que se vincula a um artigo da Base de conhecimento (KB) com instruções para aplicar o patch e informações adicionais.

Para aplicar um patch de segurança isolado, os clientes devem estar na versão mais recente do patch de segurança (a versão mais recente do `-p`) para sua linha de lançamento, já que os patches de segurança isolados são testados exclusivamente em relação a essa versão.

Consulte [Boletins e conselhos de segurança do Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html) para encontrar as atualizações de segurança mais recentes disponíveis para o Adobe Commerce.
