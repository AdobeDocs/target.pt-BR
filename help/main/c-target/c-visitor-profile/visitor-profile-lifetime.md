---
keywords: Visão geral e referência
description: Saiba quando um perfil de visitante expira no Adobe Target e como estender o tempo de vida do perfil.
title: Duração do perfil do visitante
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '150'
ht-degree: 35%
---
# Duração do perfil do visitante {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**Nesta página:** saiba quando um perfil de visitante expira em [!DNL Adobe Target] e como estender a duração do perfil.

>[!ENDSHADEBOX]

Por padrão, um perfil de visitante no [!DNL Adobe Target] expira após 14 dias de inatividade para esse visitante. Essa duração do perfil pode ser estendida para até 90 dias sem custo adicional. Para estendê-lo, [contate o Atendimento ao Cliente ou o consultor da Adobe](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

A extensão do tempo de vida do perfil não requer o download de um novo arquivo [!DNL Platform Web SDK] ou arquivo at.js.

A data de expiração não é redefinida para perfis existentes:

* Se um visitante anterior não voltar por 15 dias, o perfil irá expirar.
* Se um visitante anterior voltar antes de o perfil original de duas semanas expirar, o perfil será redefinido para a duração estendida.
* Todos os perfis do novo visitante são definidos para a duração de perfil estendida.
