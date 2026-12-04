---
keywords: incluo na lista de permissões;oferta remota;administração;padrões de URL;validação;atividades;ofertas;curinga;regex
description: Saiba como visualizar, pesquisar, adicionar e excluir URLs resolvidos para ofertas remotas na seção Administração do Adobe Target, incluindo comportamento de validação e escopo de toda a conta.
title: ➡ URLs Incluídos na lista de permissões
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# ➡ URLs Incluídos na lista de permissões {#allowlisted-urls}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como exibir, pesquisar, adicionar e excluir os padrões de URL para ofertas remotas.

>[!ENDSHADEBOX]

As URLs resolvidas definem os padrões de URL confiáveis em que uma organização pode criar e executar experiências do [!DNL Adobe Target], inclusive quando ofertas remotas ou de redirecionamento são usadas. A lista funciona com o [gerenciamento de hosts](/help/main/administrating-target/hosts.md) e com os [ambientes](/help/main/administrating-target/environments.md), mas se aplica especificamente aos padrões de URL de oferta remota permitidos e validações relacionadas.

Para gerenciar URLs migrados, clique em **[!UICONTROL Administração]** > **[!UICONTROL URLs migrados]**.

![página URLs Incluídos na lista de permissões mostrando a lista de URLs, o campo de pesquisa e o controle Adicionar URL](../administrating-target/assets/allowlist-1.png)

## Gerenciar URLs ➡ {#add-url}

A tabela principal lista cada padrão classificado em uma única coluna. As entradas compatíveis podem incluir URLs exatos, caminhos curingas ou outros formatos de padrão aceitos pela organização para experiências remotas.

Para adicionar um URL:

1. Clique em **[!UICONTROL Adicionar URL]**.

   ![](../administrating-target/assets/allowlist-2.png)

1. Na caixa de diálogo, insira o URL ou padrão que a organização deve permitir.

   ![](../administrating-target/assets/allowlist-3.png)

1. Salve as alterações.

   Depois que o padrão for alterado, os usuários poderão criar ou executar atividades e ofertas que dependam dessa URL, sujeitas às outras regras de [!DNL Target].

Para pesquisar a lista, use o campo **[!UICONTROL Pesquisar URLs]** para filtrar a tabela.

Para excluir uma URL, encontre a linha para o padrão que não é mais necessária e clique no ícone ![Excluir](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg).

![](../administrating-target/assets/allowlist-4.png)
